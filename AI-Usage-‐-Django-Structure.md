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

class Message(models.Model):
    thread = models.ForeignKey(MessageThread, on_delete=models.CASCADE, related_name="messages")
    sender = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)
    text = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    is_read = models.BooleanField(default=False)

```
