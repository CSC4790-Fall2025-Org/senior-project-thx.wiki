# Data Model
## Users & Profiles

User (extend AbstractUser, login via email/username)

Profile (OneToOne to User): display_name, email (redundant copy), location, avatar

## Services

Service: belongs to a provider (ForeignKey(User)), fields: name, description, price (Decimal), tag (Char), image (ImageField), is_active

AvailabilitySlot: (ForeignKey(Service)), start (DateTime), end (DateTime), is_booked (bool)

## Bookings

Booking: service → Service, customer → User, slot → AvailabilitySlot (unique), name, email, suggested_location, status (PENDING/CONFIRMED/CANCELLED), timestamps

```
# api/models.py
from django.conf import settings
from django.contrib.auth.models import AbstractUser
from django.core.validators import MinValueValidator
from django.db import models

class User(AbstractUser):
    email = models.EmailField(unique=True)
    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["username"]  # keep username optional for display

class Profile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="profile")
    display_name = models.CharField(max_length=120, blank=True)
    location = models.CharField(max_length=200, blank=True)
    avatar = models.ImageField(upload_to="avatars/", blank=True, null=True)

    def __str__(self): return self.display_name or self.user.email

class Service(models.Model):
    provider = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="services")
    name = models.CharField(max_length=120)
    description = models.TextField()
    price = models.DecimalField(max_digits=8, decimal_places=2, validators=[MinValueValidator(0)])
    tag = models.CharField(max_length=50)
    image = models.ImageField(upload_to="services/", blank=True, null=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self): return f"{self.name} ({self.provider.email})"

class AvailabilitySlot(models.Model):
    service = models.ForeignKey(Service, on_delete=models.CASCADE, related_name="slots")
    start = models.DateTimeField()
    end = models.DateTimeField()
    is_booked = models.BooleanField(default=False)

    class Meta:
        unique_together = ("service", "start", "end")
        ordering = ["start"]

class Booking(models.Model):
    STATUS_CHOICES = [("PENDING","Pending"),("CONFIRMED","Confirmed"),("CANCELLED","Cancelled")]
    service = models.ForeignKey(Service, on_delete=models.PROTECT, related_name="bookings")
    customer = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name="bookings")
    slot = models.OneToOneField(AvailabilitySlot, on_delete=models.PROTECT, related_name="booking")
    name = models.CharField(max_length=120)
    email = models.EmailField()
    suggested_location = models.CharField(max_length=200, blank=True)
    status = models.CharField(max_length=10, choices=STATUS_CHOICES, default="PENDING")
    created_at = models.DateTimeField(auto_now_add=True)

class MessageThread(models.Model):
    service = models.ForeignKey(Service, on_delete=models.CASCADE, related_name="threads")
    customer = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="customer_threads")
    provider = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="provider_threads")
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ("service","customer","provider")

```

# Serializers: JSON Serialization
```
# api/serializers.py
from rest_framework import serializers
from .models import User, Profile, Service, AvailabilitySlot, Booking, MessageThread, Message

class ProfileSerializer(serializers.ModelSerializer):
    class Meta:
        model = Profile
        fields = ("display_name","location","avatar")

class UserSerializer(serializers.ModelSerializer):
    profile = ProfileSerializer(read_only=True)
    class Meta:
        model = User
        fields = ("id","email","username","profile")

class AvailabilitySlotSerializer(serializers.ModelSerializer):
    class Meta:
        model = AvailabilitySlot
        fields = ("id","start","end","is_booked")

class ServiceListSerializer(serializers.ModelSerializer):
    provider = UserSerializer(read_only=True)
    class Meta:
        model = Service
        fields = ("id","name","price","tag","image","provider","created_at")

class ServiceDetailSerializer(serializers.ModelSerializer):
    provider = UserSerializer(read_only=True)
    next_slots = serializers.SerializerMethodField()
    class Meta:
        model = Service
        fields = ("id","name","description","price","tag","image","provider","created_at","next_slots")
    def get_next_slots(self, obj):
        qs = obj.slots.filter(is_booked=False).order_by("start")[:10]
        return AvailabilitySlotSerializer(qs, many=True).data

class ServiceWriteSerializer(serializers.ModelSerializer):
    class Meta:
        model = Service
        fields = ("id","name","description","price","tag","image","is_active")

class BookingSerializer(serializers.ModelSerializer):
    service = ServiceListSerializer(read_only=True)
    service_id = serializers.PrimaryKeyRelatedField(queryset=Service.objects.all(), source="service", write_only=True)
    slot_id = serializers.PrimaryKeyRelatedField(queryset=AvailabilitySlot.objects.filter(is_booked=False), source="slot", write_only=True)
    class Meta:
        model = Booking
        fields = ("id","service","service_id","slot_id","customer","name","email","suggested_location","status","created_at")
        read_only_fields = ("customer","status","created_at")

    def validate(self, attrs):
        slot = attrs["slot"]
        service = attrs["service"]
        if slot.service_id != service.id:
            raise serializers.ValidationError("Slot does not belong to the service.")
        return attrs

    def create(self, validated):
        user = self.context["request"].user
        validated["customer"] = user
        booking = super().create(validated)
        slot = booking.slot
        slot.is_booked = True
        slot.save(update_fields=["is_booked"])
        return booking
```


# Auth (JWT) quick endpoints
```
# api/auth_views.py
from rest_framework.decorators import api_view, permission_classes
from rest_framework import status, permissions
from rest_framework.response import Response
from django.contrib.auth import authenticate
from .models import User
from .serializers import UserSerializer
from rest_framework_simplejwt.tokens import RefreshToken

def jwt_payload(user):
    refresh = RefreshToken.for_user(user)
    return {"refresh": str(refresh), "access": str(refresh.access_token)}

@api_view(["POST"])
@permission_classes([permissions.AllowAny])
def signup_view(request):
    email = request.data.get("email")
    password = request.data.get("password")
    username = request.data.get("username") or email.split("@")[0]
    if not (email and password):
        return Response({"detail":"email & password required"}, status=400)
    if User.objects.filter(email=email).exists():
        return Response({"detail":"email already registered"}, status=400)
    user = User.objects.create_user(email=email, username=username, password=password)
    # optional: set profile fields
    prof = user.profile
    prof.display_name = request.data.get("display_name", username)
    prof.location = request.data.get("location","")
    prof.save()
    return Response({"tokens": jwt_payload(user), "user": UserSerializer(user).data}, status=201)

@api_view(["POST"])
@permission_classes([permissions.AllowAny])
def login_view(request):
    email_or_username = request.data.get("email") or request.data.get("username")
    password = request.data.get("password")
    # allow email login
    try:
        user = User.objects.get(email=email_or_username)
        username = user.username
    except User.DoesNotExist:
        username = email_or_username
    user = authenticate(username=username, password=password)
    if not user:
        return Response({"detail":"Invalid credentials"}, status=400)
    return Response({"tokens": jwt_payload(user), "user": UserSerializer(user).data})

@api_view(["POST"])
@permission_classes([permissions.AllowAny])
def refresh_view(request):
    try:
        refresh = RefreshToken(request.data["refresh"])
        data = {"access": str(refresh.access_token)}
        return Response(data)
    except Exception:
        return Response({"detail":"Invalid refresh"}, status=400)
```
