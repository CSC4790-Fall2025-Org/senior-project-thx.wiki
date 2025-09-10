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

We’ve found that Thx! will be a feasible project based on the following: 

* Existing Products: Mobile apps such as Fiverr and TaskRabbit that are similar in functionality prove that the project idea is technically feasible and has demand. 

* Tech Stack: All of our team members have experience with React Native, and some have worked with Firebase previously, which makes the implementation practical according to our skills. We would be able to allocate more time learning Django, which is an unfamiliar framework to the team.  

* Third-party Dependencies: Our app will not rely on any third-party APIs for payment or data-sourcing, so we do not have to be concerned about following regulations or handling data.  

---

## Risk Identification & Mitigation Plan

| Risk | Potential Impact | Mitigation Strategy |
|------|------------------|---------------------|
| Feature scope creep | Overwhelm team and delay MVP | Set firm MVP goals early; log extras for v2 |
| No-shows or unreliable users | Degrades trust in platform | Add reminders, cancellation policy, and optional ratings |
| Data security issues | Loss of trust or data breach | Use Firebase rules, HTTPS, auth-based access |
| Low initial adoption | Hard to validate | Soft launch via word of mouth |
| Unable to handle high volume of users | Slow app response/crashes | Optimize database that is scalable/auto-scales |

---

## Scope

**Within Scope**
- Creating, displaying, and filtering listings  
- Scheduling and managing bookings 
- Service categories & tags 
- Favorites or saved services 
- Search bar with keywords 
- In-app messaging 
- Basic profile management 

**Out of Scope**
- Villanova SSO integration 
- Payment processing 
- Rating/review system 
- Third-party integrations for external tools like Zoom or Venmo 
- Complex calendar integrations with Google/Outlook real-time sync 