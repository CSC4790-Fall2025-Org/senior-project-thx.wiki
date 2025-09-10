# *Thx!* - Requirements Engineering

This page outlines the key users, user stories, and system requirements (both functional and non-functional) that define the foundation of the *Thx!* mobile platform. It also includes a link to our high-fidelity wireframes in Figma.

---

## Users & Stakeholders

### 1. End User
Students who interact with the app to either **offer services** or **book services** on campus.

- **a. Service Seekers (Student Clients):**  
  Students looking for affordable, convenient services like haircuts, tutoring, or art commissions. They want to easily filter listings, read bios, and book peers.

- **b. Student Providers (Freelancers / Side Hustlers):**  
  Students offering services such as nails, haircuts, or music lessons. They want visibility, secure payment options, and scheduling tools to monetize their skills.

### 2. Campus Stakeholder
University affiliates who care about maintaining a safe student-only environment, aligning listings with campus policies, and potentially supporting promotion of the app.

### 3. System Administrator
Responsible for app **security**, **scalability**, and **availability**. They manage uptime, enforce `.edu` access control, and ensure data privacy during peak usage.

---

## User Stories

| ID | User Story | Type |
|----|------------|------|
| 1 | As a budget-conscious student, I want to browse peer-offered services on campus, so that I can find affordable options for things like haircuts, tutoring, nails, and other everyday needs. *Shallow Trench*  | FR |
| 2 | As a student looking to refine my skills, I want to offer my services through a platform, so that I can gain real-world experience and confidence working with actual clients. | FR |
| 3 | As an on-campus student without transportation, I want to find services within walking distance, so that I can save time and still access what I need. | FR |
| 4 | As a student with limited funds but useful skills, I want to quickly monetize small tasks so that I can trade my time and effort for income. | FR |
| 5 | As a student looking for only haircuts, I want to filter providers by service category, so that I don’t have to scroll through irrelevant listings. | FR |
| 6 | As a student provider who struggles to find clients, I want to be able to customize my listing appearance, so that my service stands out. | FR |
| 7 | As a provider with multiple clients, I want to be able to message others within the app, so that I can manage communications about bookings more efficiently. | FR |
| 8 | As a student who needs services done by certain deadlines, I want the app to have 99.99% uptime, so that I can always book and manage services whenever I need them. | NFR – Reliability |
| 9 | As a [University] student, I want the platform to verify that only enrolled students can access it, so that I feel safe offering and booking services within my campus community. | NFR – Authentication/Security |
| 10 | As a student using the app, I want my appointment details and booking history to remain private and protected, so that I can trust the platform with my personal information. | NFR – Data Privacy/Security |
| 11 | As a system administrator, I want the app to support thousands of concurrent users, so that the experience remains smooth as the student community expands. | NFR – Scalability |

---

## Design Artifact: Figma Wireframes

🔗 [High-Fidelity Wireframes on Figma](https://www.figma.com/design/vI1r1CKI9yk2Wzai3x4J3e/thx-?node-id=0-1&t=3KVuk2wjWkIHsEwZ-1)

---

*FR = Functional Requirement*  
*NFR = Non-Functional Requirement*