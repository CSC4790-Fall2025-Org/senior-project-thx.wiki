# 1. Final Artifact links  

## 1.1 Final Abstract with Project Title and Team Member Names

Mya Dang, Abigail Loyson, Allyssa Panganiban, Rachel Phan

 
Thx! is a mobile app where students can list, discover, and book services offered by their peers on campus, from haircuts, nail appointments, tailoring, and more. 

Many students on campus offer unique skills as side hustles, but we’ve found that there’s no central place for students to find them or reach a wider audience. Thus, Thx! aims to support student entrepreneurship by making the most of their time and skills: providers can list, edit, and delete services as well as receive notifications of new bookings. 
Alternatively, clients can readily schedule and cancel bookings. By also including features such as filtering by service type and favoriting services, Thx! makes it easy for clients to find and save services most suited to their needs. 

No matter the service provided, Thx! helps handle everything up to that final exchange of thanks. 

## 1.2 Final Poster
[Final Poster](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/poster/Thx!%20Poster.jpg)

## 1.3 Lightning Talk
[Lightning Talk](https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/lightning-talk/Project%20Thx!%20Lightning%20Talk.pptx) 

## 1.4 Project Management
[Kanban Board](https://github.com/orgs/CSC4790-Fall2025-Org/projects/16)

## 1.5 Final Demo Video – Link to OneDrive folder that contains your video 
[Final Demo Video](https://villanova-my.sharepoint.com/:v:/g/personal/rphan01_villanova_edu/IQDXlSYaXEX1Q4RMZSpu1fHLAX9PhVvckzkcG0usp3jL7Lw?e=vgPkrf&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

# 2. Requirements  

## 2.1 Key User Stories
| User Story | Status |
|------------|--------|
| As a budget-conscious student, I want to browse peer-offered services on campus, so that I can find affordable options for things like haircuts, tutoring, nails, and other everyday needs. **(Shallow Trench)** | Completed |
| As a student looking to refine their skills, I want to offer my services through a platform, so that I can gain real-world experience and confidence working with actual clients. | Completed |
| As an on-campus student who doesn’t have any way to commute, I want to find services within walking distance, so that I can save time and still access what I need. | Completed |
| As a student with limited funds but useful skills, I want to quickly monetize small tasks so that I can trade my time and effort for income. | Completed |
| As a student looking for only haircuts, I want to filter providers by service category, so that I don’t have to search through irrelevant listings. | Completed |
| As a student who struggles to find clients, I want to be able to customize the appearance of my listings, so that my service stands out. | Completed |
| As a student provider who has many clients, I want to be able to message others within the app, so that I can manage communications about bookings directly. | Removed |
| As a student who needs services done by certain deadlines, I want the app to have 99.99% uptime, so that I can always book and manage services whenever I need them. | Deferred |
| As a [University] student, I want the platform to verify that only enrolled students can access it, so that I feel safe offering and booking services within my campus community. | Completed |
| As a student using the app, I want my appointment details and booking history to remain private and protected, so that I can trust the platform with my personal information. | Completed |
| As a system administrator, I want the app to support thousands of concurrent users, so that the experience remains smooth as the student community expands. | Deferred |

## 2.2 Requirements Analysis Artifact
[Figma Wireframe](https://www.figma.com/design/vI1r1CKI9yk2Wzai3x4J3e/thx-?node-id=0-1&t=uzYo4CsnG6yV5gJX-1)

# 3. Scope Adjustments

In the first release, we shifted from using Firebase to a Django-based local database, which reshaped how we handled data storage and backend logic. In the second release, we narrowed the feature set by removing price-based filtering and built-in messaging, limiting user authentication to Villanova emails, and moving the review rating system logic out of scope. By the third release, our focus shifted toward enhancing functionality and clarity for users, leading to the addition of navigation to provider using Maps, a provider/client contact information module, and a redesigned design that split My Bookings screen into separate tabs for user bookings and client bookings. In the final release, we introduced a notifications system to improve communication and keep users updated on booking activity.  

# 4. Risks  

[Risk Analysis](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-Competitive-Analysis,-Feasibility,-and-Risk-Plan) 

# 5. Design

## 5.1 Design Narrative 

We have updated the project’s marketecture to feature the PostgreSQL logo, as we switched from Django’s local SQL database to a global PostgreSQL database. The center “star” includes icons to represent the app’s core functions, with the addition of the heart to signify saving services after its implementation in Release 3. For the sake of the poster and lightning talk, we also created another design diagram to show the relationships between app elements more explicitly. It shows how the user's interactions with the React Native mobile interface make requests to Django through API endpoints. Django then processes those requests and retrieves or stores the relevant data in the PostgreSQL database.

## 5.2 Design Diagram(s)  

[Design Diagrams](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-Design-Diagrams)

# 6. Implementation 

## 6.1 Development Environment  

[Tech Stack](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-Tech-Stacks)


## 6.2 Implementation Challenges  

Ensuring the UI displayed consistently across different screen sizes was a major challenge in the React Native front end development process. We learned various techniques for responsive design and layout synchronization to ensure a uniform user experience on all devices. Additionally, connecting our Django backend to the screens in React Native was entirely new to our team. We had to understand what configuration changes were needed in both backend and frontend environments. This included learning how to correctly use and update IP addresses in local settings to ensure successful communication between two environments. 

We then realized that relying on local data made the app impractical for multi-device usage. After researching global database solutions, we selected Neon's free PostgreSQL hosting. Implementing this required updating environment variables via .env files and modifying various settings. This transition also introduced new dependencies, such as the need to handle images without relying on local storage and reconsidering how notifications were managed, which required additional updates across the application. 

## 6.3 Code Samples  

### Frontend Refinement:
[Issue #117](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/pull/117])

### Implementation of PostgreSQL database PR: 
[Issue #113](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/pull/113/commits/407a9fe994ba12879373ca0e6f1be3c664f1037e)

### Implementation of Notifications PR: 
[Issue #126](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/pull/126)

 
## 6.4 User Interface  
[User Interface](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-User-Interface)

# 7. Testing

## 7.1 Test Scenarios  

[Test Scenarios](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-Testing)

## 7.2 Alpha Test Results  

[Alpha Test Results](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/wiki/Thx!-%E2%80%90-Alpha-Testing-Results) 

## 7.3 Known Issues  

### Non-local images will not be displayed (must run app on the same local machine for the image to show) 

[Issue #128](https://github.com/CSC4790-Fall2025-Org/senior-project-thx/issues/128)

# 8. Future Plans for the Project

While we don’t have immediate plans to continue Thx! after this course, we’re open to potentially evolving it into a hobby project and, if feasible, deploying it to the market in the future. Continuing development would give us the opportunity to learn more about containerization and how to use CI/CD tools in practice. 

We give full permission for future Senior Projects students to build upon Thx! as long as they request and receive permission from the current team. We’re excited about the possibility of seeing this platform grow and evolve beyond our original scope. 

# 9. Project Retrospective

## 9.1 Reflection 

Across all sprints this semester, our project went well as we divided the workload effectively and ensured that each person had clear responsibilities. This made it much easier for everything to come together smoothly when merging individual contributions. Strong communication was another major success for us. We made sure to consistently share updates, ask questions, and offer feedback, which kept the team aligned and prevented misunderstandings. Overall, our collaboration and organization allowed the project to progress very efficiently. 

For a future project, we could improve by spending more time researching and selecting our tech stake early on to avoid uncertainty and rework later. We would also benefit from using our Kanban board more consistently and effectively to stay organized and better visualize our progress. We would also want to strengthen our Git skills, especially around resolving conflicts, to help prevent stressful moments and ensure smoother collaboration throughout development process. 

One key lesson we will carry forward is the importance of early planning, whether it's choosing technologies, outlining tasks, or understanding project expectations. We also learned how essential clear and frequent communication is for keeping a team aligned and motivated. Finally, this experience reinforced the value of adaptability as we want to be open to feedback, adjust approaches when needed, and support each other through challenges. 

## 9.2 Curriculum 

CSC 4700 was especially helpful for our project, as topics such as requirements gathering, user stories, UI/UX design tools, and the overall software development life cycle directly supported our workflow. CSC 5930 (Full Stack Dev) was also valuable, particularly in strengthening our understanding of JSX and CSS. For future senior projects, it would be beneficial if we got to practice more with unit testing, backend-frontend integration, and deployment processes, as these areas are very important in real-world development but can be challenging without structured guidance. 

## 9.3 Advice 

For future seniors, our biggest advice is to prepare yourself mentally for a long-term project and choose a topic that you are genuinely passionate about. When you truly care about what you're building, it becomes much easier to stay engaged and motivated to do research, resolve problems, and keep pushing forward. Combine that with the right mindset and a supportive team, and your project can become an experience that is not only successful but also enjoyable and fulfilling. 

 

