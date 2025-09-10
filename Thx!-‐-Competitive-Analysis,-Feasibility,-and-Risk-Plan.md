This document outlines our competitor research, technology feasibility, risk planning, tech stack, and the scope boundaries for *Thx!*, our student-to-student service platform.

---

## Competitive Analysis

### Competitor Highlights:

| Platform | Strengths | Limitations |
|----------|-----------|-------------|
| **Facebook Marketplace (Campus groups)** | Large audience, trusted network | Cluttered, hard to search, no formal booking system |
| **TaskRabbit** | Broad service coverage, payment built-in | Not campus-specific, higher costs, age-restricted |
| **Fiverr** | Portfolio & reviews system | Mostly remote/digital services, not local/student-based |
| **HandShake (Student Jobs)** | University-verified network | Focused on internships/jobs, not casual peer services |
| **Craigslist** | Laid out UI (Simple to use), large audience | Untrusted network (no ID verification, usual scams, phishing occur), no in-app messaging |

### Our Differentiators:
- Student-only platform with .edu verification  
- Peer-to-peer booking with trusted campus proximity  
- Mobile-first, intuitive UI  
- Chat + scheduling + service pages all in one experience  

---

## Feasibility Evaluation

Feasibility was evaluated based on available technologies, documentation support, and team familiarity with tools.

---

## Risk Identification & Mitigation Plan

| Risk | Potential Impact | Mitigation Strategy |
|------|------------------|---------------------|
| Feature scope creep | Overwhelm team and delay MVP | Set firm MVP goals early; log extras for v2 |
| No-shows or unreliable users | Degrades trust in platform | Add reminders, cancellation policy, and optional ratings |
| Data security issues | Loss of trust or data breach | Use Firebase rules, HTTPS, auth-based access |
| Unfamiliar APIs | Time-consuming bugs | Assign APIs early and prototype during Release 1 |
| Low initial adoption | Hard to validate | Soft launch via word of mouth |
| Unable to handle high volume of users | Slow app response/crashes | Optimize database that is scalable/auto-scales |

---

## Scope

**Within Scope**
- Creating listings  
- Displaying and filtering listings  
- Scheduling and managing bookings  
- In-app messaging  

**Out of Scope**
- Using Villanova’s SSO for authentication  
- Sending and receiving payments within the app  