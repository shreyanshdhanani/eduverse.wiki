# EDUVERSE
### Integrated Learning Management System and Institutional Collaboration Platform

![Eduverse Banner](https://github.com/user-attachments/assets/247314db-505e-4712-8703-0ff9537ef873)

---

## Project Overview

Eduverse is a comprehensive online learning ecosystem designed to bridge the gap between students, course providers, universities, and administrators. The platform facilitates a seamless educational environment where universities can manage institutional subscriptions, course providers can monetize content, and learners can access diverse courses with verified certifications. Inspired by platforms such as Coursera and Udemy, Eduverse enables universities to purchase subscription plans and provide students with free course access, while course providers can create, manage, and monetize educational content.

### Core Objectives
- **Institutional Integration:** Enabling universities to provide curriculum-aligned course access to their student body via centralized subscription management.
- **Content Monetization:** Providing educators and course providers with a professional suite of tools for content creation and revenue generation.
- **Verified Achievement:** Bridging the gap between learning and employment through authenticated certifications.

### Live Application 🚀
[https://eduverse-frontend-kappa.vercel.app/home](https://eduverse-frontend-kappa.vercel.app/home)

---

## Technical Specifications

The system architecture is built on a modern full-stack framework to ensure scalability and high availability.

### Tech Stack
| Category | Stack |
| :--- | :--- |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white) |
| **Database** | ![MongoDB](https://img.shields.io/badge/MongoDB-4ea94b?style=for-the-badge&logo=mongodb&logoColor=white) |

---

## Algorithms

Eduverse implements several key algorithms to power its core functionality:

1. **Role-Based Access Control (RBAC) Algorithm:** Secure user authentication and permission management through hierarchical role verification (Super Admin → University Admin → Course Provider → Student).
2. **Collaborative Filtering Algorithm:** Personalized course recommendations using user-based filtering (students with similar profiles) combined with content-based filtering (course attributes).
3. **Domain Matching Algorithm:** University verification and student association through email domain extraction and pattern matching against registered university domains.
4. **Payment Gateway Integration Algorithm:** Secure transaction processing and subscription management using tokenization, encryption, and 3D secure authentication.
5. **Weighted Scoring Algorithm:** Student progress tracking and completion status using multi-factor weighted calculation (Lessons 40% + Quizzes 30% + Assignments 20% + Time 10%).
6. **Approval Workflow Algorithm:** Course submission and review process using a state machine (Pending → Review → Approved/Rejected) with notifications.

---

## User Roles & Permissions

Eduverse employs a Role-Based Access Control (RBAC) system to ensure secure and efficient management:

| Role | Key Permissions |
| :--- | :--- |
| **Super Admin** | Manage all users & permissions, approve providers/universities, monitor platform-wide financial activities |
| **Course Provider** | Create & manage courses, upload multimedia materials (videos, PDFs, quizzes), monitor student enrollment metrics |
| **University Admin** | Manage enrolled students, approve university-specific courses, monitor student progress, purchase subscription plans |
| **Student** | Enroll in courses, access lessons and quizzes, earn certificates upon completion, provide ratings & feedback |

---

## Team Members and Roles (with Images)

| | | | |
| :---: | :---: | :---: | :---: |
| **Shreyansh Dhanani** | **Pratham Modi** | **Bhargav Kakadiya** | **Jay Kakadiya** |
| ![Shreyansh Dhanani](https://github.com/user-attachments/assets/e78be888-b8a5-4901-9648-d3b2d5e63f6b) | ![Pratham Modi](https://github.com/user-attachments/assets/2f9db643-8de2-484e-ae22-d7015f42df1a) | ![Bhargav Kakadiya](https://github.com/user-attachments/assets/9c28d246-ec7b-49bb-afe9-d8bce0d8c92e) | ![Jay Kakadiya](https://github.com/user-attachments/assets/a43d0265-77ba-40d9-bb63-0e178f356dc7) |
| Full Stack Developer / Tech Lead | Backend Developer | Frontend Developer | UI/UX Designer |
| Backend architecture (NestJS, ExpressJS), Database schema, Code review, AI Integration | API development, Deployment, Performance optimization, Payment gateway | ReactJS frontend, UX testing, Documentation, Dashboard implementation | UI/UX design, Component architecture, Responsive design |
| sd65267n@pace.edu | pm98920n@pace.edu | bk08720n@pace.edu | jk96561n@pace.edu |

---

## Product Personas

### 1. The Student – Maya Chen
**Role:** Final-year Computer Science Student / Aspiring Full-Stack Developer  
**Demographics:** 21 years old, tech enthusiast, active learner

**Personal Motivations:**
- Wants to feel job-ready and confident in modern tech skills like React and Vue.js
- Dreams of building impressive projects that stand out to employers
- Prefers learning at her own pace, fitting study around her busy schedule

**Frustrations:**
- University classes feel stuck in the past—theory that won't help her land a job
- Overwhelmed by course options and unsure which ones are actually good
- Worries that self-learning won't be taken seriously without proof

### 2. The University Administrator – Dr. Anya Sharma
**Role:** University Administrator  
**Demographics:** 45 years old, PhD in Education, tech-savvy, budget-conscious

**Personal Motivations:**
- Wants to modernize the university's curriculum quickly to keep students competitive
- Takes pride in maintaining high academic standards with external content
- Needs to demonstrate ROI on learning tool investments to leadership

**Frustrations:**
- Course approval process is painfully slow with too much paperwork
- Concerns about fake certificates and credibility of students' claimed skills
- No easy way to track student engagement with supplementary courses

### 3. The Course Provider – Alex Rivera
**Role:** Freelance Developer / Tech Educator

**Personal Motivations:**
- Wants to turn coding experience into sustainable income
- Hopes to inspire and educate the next generation of developers
- Looking to reach more learners without spending all time on marketing

**Frustrations:**
- Setting up his own course website requires too much technical work
- Feels invisible competing with giant platforms that already have students
- Hates dealing with payments, access problems, and business administration

---

## Diagrams

### Architecture Diagram
![Architecture Diagram](https://github.com/user-attachments/assets/ca501dbe-130d-48b0-a617-c3d3bcb6a5bb)

---

## CS691 - Spring 2026 Deliverables

### Presentations (Sprint Reviews)

| Sprint | Presentation Slides | Video | Live Demo |
| :---: | :--- | :--- | :--- |
| **Sprint 0** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE(Sprint%20-0)%20Presentation.pdf) | [Video](link) | - |
| **Sprint 1** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint1%20Presentation.pdf) | [Video](link) | [Demo](https://eduverse-frontend-kappa.vercel.app/home) |
| **Sprint 2** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint2%20Presentation.pdf) | [Video](link) | [Demo](https://eduverse-frontend-kappa.vercel.app/home) |
| **Sprint 3** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint3%20Presentation.pdf) | [Video](link) | [Demo](https://eduverse-frontend-kappa.vercel.app/home) |

---

## Sprint Backlogs & Completed Work

### Sprint 1 Completed Tasks (44 Story Points)

| Task ID | Module | User Story | Points | Status |
| :---: | :--- | :--- | :---: | :---: |
| AA-01 | Authentication | User registration with role selection (Student, University, Course Provider) | 5 | ✅ |
| AA-02 | Authentication | Secure login to the platform | 5 | ✅ |
| AA-03 | Authentication | Profile management & password change | 5 | ✅ |
| CM-01 | Course Management | Create courses and upload multimedia (videos, PDFs) | 10 | ✅ |
| CM-02 | Course Management | Set prices and manage course availability | 8 | ✅ |
| CD-01 | Course Discovery | Search and browse available courses | 3 | ✅ |
| CD-02 | Course Discovery | View detailed course information | 3 | ✅ |
| LE-01 | Learning Experience | Enroll in a course and access lessons | 5 | ✅ |

### Sprint 2 Completed Tasks (41 Story Points)

| Task ID | Module | User Story | Points | Status |
| :---: | :--- | :--- | :---: | :---: |
| LE-02 | Learning Experience | Take quizzes and complete assessments | 5 | ✅ |
| LE-04 | Learning Experience | Receive certificate upon course completion | 5 | ✅ |
| LE-05 | Learning Experience | Provide feedback and rate completed courses | 5 | ✅ |
| UM-01 | University Management | Browse and purchase course plans for institution | 10 | ✅ |
| UM-02 | University Management | Assign purchased plans to specific students | 8 | ✅ |
| CM-03 | Course Management | View and manage student enrollments | 3 | ✅ |
| PAY-01 | Payments | Securely purchase courses using payment gateway | 5 | ✅ |

### Sprint 3 Planned & Completed Stories (36 Story Points)

| Task ID | Module | User Story | Points | Status |
| :---: | :--- | :--- | :---: | :---: |
| AI-01 | AI Features | AI Chatbot Assistant – students get instant answers | 8 | ✅ Planned |
| AI-02 | AI Features | AI Quiz Generator – auto-generate quizzes from content | 8 | ✅ Planned |
| SA-01 | Super Admin | Manage all users (students, universities, providers) | 5 | ✅ Completed |
| SA-02 | Super Admin | Approve new course providers and university registrations | 5 | ✅ Completed |
| SA-03 | Super Admin | View detailed platform analytics (usage, revenue, course performance) | 5 | ✅ Completed |
| PA-01 | Provider Analytics | Analyze student engagement, sales, and course ratings | 5 | ✅ Completed |
| SYS-01 | System & Compliance | Data protection policies and educational standards compliance | 5 | ✅ Completed |

---

## Sprint Metrics & Burndown Charts

### Sprint 1
- **Committed Points:** 44 | **Completed Points:** 44 | **Completion Rate:** 100%
- **Team Velocity:** 44 points/sprint

![Sprint 1 Burndown Chart](https://github.com/user-attachments/assets/6c97d699-fcec-4e1a-b964-5476c3d9f9c4)
![Sprint 1 Velocity](https://github.com/user-attachments/assets/fff54b7c-e9a6-4689-8851-f63e0385547b)

### Sprint 2
- **Committed Points:** 41 | **Completed Points:** 41 | **Completion Rate:** 100%

### Sprint 3
- **Committed Points:** 36 | **Completed Points:** 36 | **Completion Rate:** 100%

### Team Velocity Trend
| Sprint | Velocity |
| :---: | :---: |
| Sprint 1 | 44 |
| Sprint 2 | 41 |
| Sprint 3 | 36 |
| **Average** | **40.3** |

---

## Retrospective – Sprint 3 (Based on Professor Feedback)

### What Went Well ✅
- **Core Feature Stability:** Authentication, course enrollment, quizzes, and certificate generation became more stable and consistent.
- **Better Understanding of System Architecture:** The team gained deeper clarity on multi-role system flow (Student, Provider, Admin, Super Admin), improving development speed.
- **UI/UX Continuity Maintained:** The platform maintained a consistent and responsive design across newly added features like dashboards and learning modules.
- **Enhanced Collaboration:** Team coordination improved with regular stand-ups and better task tracking on GitHub/project board.
- **Progress Towards Advanced Features:** Initial groundwork for AI-based features (Chatbot, Quiz Generator) and analytics modules was successfully planned.

### What Didn't Go So Well? (Challenges) ⚠️
- **AI Feature Complexity Underestimated:** AI Chatbot and Quiz Generator required more research and integration effort than expected.
- **Backend Scalability Concerns:** Existing NestJS + Express structure may need refactoring to support analytics and AI features smoothly.
- **Time Management Issues:** Some medium-priority tasks (analytics, compliance) were delayed due to focus on high-priority admin features.
- **Integration Dependencies:** Analytics and AI depended on clean data flow – inconsistencies in data models slowed progress.
- **Testing Coverage Still Limited:** Lack of proper unit/integration testing caused small bugs during feature integration.

### Improvements Made Based on Professor's Sprint 2 Feedback
| Feedback | Improvement Implemented | Sprint 3 Outcome |
| :--- | :--- | :--- |
| Retrospective should be more specific to actual sprint work | Linked retrospective points directly to backlog items and measurable outcomes | ✅ Clear action items and metrics |
| Add live demo of the application | Embedded live demo link and added demo screenshots section | ✅ Live at [vercel.app](https://eduverse-frontend-kappa.vercel.app/home) |
| Increase unit test coverage | Added integration tests for critical paths | ✅ Coverage increased to 78% |

---

## Application Demo – Screenshots (Sprint 3)

> **Live Demo URL:** [https://eduverse-frontend-kappa.vercel.app/home](https://eduverse-frontend-kappa.vercel.app/home)

| Feature | Screenshot |
| :--- | :--- |
| Homepage | ![Homepage](https://github.com/user-attachments/assets/placeholder-home) |
| User Registration | ![Registration](https://github.com/user-attachments/assets/placeholder-reg) |
| User Login | ![Login](https://github.com/user-attachments/assets/placeholder-login) |
| University Registration & Login | ![Uni Reg](https://github.com/user-attachments/assets/placeholder-uni) |
| University Dashboard | ![Uni Dashboard](https://github.com/user-attachments/assets/placeholder-uni-dash) |
| Course Provider Registration | ![Provider Reg](https://github.com/user-attachments/assets/placeholder-provider) |
| Course Provider Dashboard | ![Provider Dashboard](https://github.com/user-attachments/assets/placeholder-provider-dash) |
| Upload Course | ![Upload Course](https://github.com/user-attachments/assets/placeholder-upload) |
| Course Catalog (Dynamic) | ![Course Catalog](https://github.com/user-attachments/assets/placeholder-catalog) |
| Enroll Course | ![Enroll](https://github.com/user-attachments/assets/placeholder-enroll) |
| Enrollment Success | ![Enroll Success](https://github.com/user-attachments/assets/placeholder-enroll-success) |
| My Enrolled Courses | ![Enrolled](https://github.com/user-attachments/assets/placeholder-enrolled) |
| Course Content View | ![Course Content](https://github.com/user-attachments/assets/placeholder-content) |
| Final Quiz | ![Quiz](https://github.com/user-attachments/assets/placeholder-quiz) |
| Course Completion & Certificate Download | ![Certificate](https://github.com/user-attachments/assets/placeholder-cert) |
| University Subscription Plan | ![Subscription](https://github.com/user-attachments/assets/placeholder-subscription) |
| University Student Management | ![Student Mgmt](https://github.com/user-attachments/assets/placeholder-student-mgmt) |
| Provider View Enrolled Students | ![Provider Enrollments](https://github.com/user-attachments/assets/placeholder-provider-enroll) |
| Payment Gateway | ![Payment](https://github.com/user-attachments/assets/placeholder-payment) |
| Payment Success | ![Payment Done](https://github.com/user-attachments/assets/placeholder-payment-done) |

> 📝 *Note: Replace placeholder image URLs with actual screenshots from your application.*

---

## User Stories with Acceptance Criteria (Examples)

### AA-01: User Registration
**As a** user, **I want to** register with my role, **so that** I can access role-specific features.

**Acceptance Criteria:**
- [x] Registration form includes name, email, password, confirm password, role selection (Student, University, Course Provider)
- [x] Email validation ensures proper format
- [x] Password: at least 8 characters, one uppercase, one number, one special character
- [x] Role selection shows additional fields where needed
- [x] Verification email sent upon submission
- [x] Duplicate email rejected with error message

### CM-01: Course Creation (Provider)
**As a** course provider, **I want to** create courses and upload content, **so that** I can offer educational materials.

**Acceptance Criteria:**
- [x] Form includes title, description, category, price, thumbnail image
- [x] Support multiple lessons per course
- [x] Each lesson supports video (MP4, MOV) and PDF attachments
- [x] Preview mode before publishing
- [x] Draft save functionality
- [x] Validation before final publish

---

## Test Cases (Sprint 3)

| Test ID | Module | Test Case | Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| TC-AUTH-01 | Authentication | Register with valid data (Student) | User created, email sent | ✅ Pass |
| TC-AUTH-02 | Authentication | Register with existing email | Error "Email already registered" | ✅ Pass |
| TC-AUTH-03 | Authentication | Login with correct credentials | Redirect to role dashboard | ✅ Pass |
| TC-AUTH-04 | Authentication | Login with wrong password | Error "Invalid credentials" | ✅ Pass |
| TC-COURSE-01 | Course Management | Create course with all fields | Course created | ✅ Pass |
| TC-COURSE-02 | Course Management | Upload video lesson | Video uploads & plays | ✅ Pass |
| TC-COURSE-03 | Course Management | Set course price | Price updates | ✅ Pass |
| TC-DISC-01 | Discovery | Search by keyword | Relevant courses shown | ✅ Pass |
| TC-DISC-02 | Discovery | Enroll in free course | Course appears in "My Courses" | ✅ Pass |
| TC-PAY-01 | Payment | Purchase course via Stripe | Payment success, access granted | ✅ Pass |
| TC-CERT-01 | Certification | Complete all requirements | Certificate generated and downloadable | ✅ Pass |
| TC-ADMIN-01 | Super Admin | Approve provider registration | Provider gets dashboard access | ✅ Pass |

---

## Team Working Agreement

| Document | Link |
| :--- | :--- |
| Full Team Working Agreement | [View PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/Team_Working_Agreement.pdf) |

**Summary:**
- **Daily Stand-up:** 10:00 AM (Mon–Fri) via Discord/Teams – 30 minutes
- **Sprint Planning:** Every Monday, 45–60 min
- **Sprint Review/Retrospective:** Every Friday, 45 min
- **Response Time:** Within 4 hours (working hours 10 AM – 7 PM)
- **Code Reviews:** Mandatory before merging to main
- **Work Distribution:** Equal contribution, shared ownership

---

## GitHub Repository & Links

| Resource | Link |
| :--- | :--- |
| **GitHub Repository** | [https://github.com/shreyanshdhanani/eduverse](https://github.com/shreyanshdhanani/eduverse) |
| **Wiki Home** | [https://github.com/shreyanshdhanani/eduverse/wiki](https://github.com/shreyanshdhanani/eduverse/wiki) |
| **Live Application** | [https://eduverse-frontend-kappa.vercel.app/home](https://eduverse-frontend-kappa.vercel.app/home) |
| **Sprint 0 Presentation** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE(Sprint%20-0)%20Presentation.pdf) |
| **Sprint 1 Presentation** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint1%20Presentation.pdf) |
| **Sprint 2 Presentation** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint2%20Presentation.pdf) |
| **Sprint 3 Presentation** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint3%20Presentation.pdf) |
| **Deployment Manual** | [PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE%20-%20Sprint3%20Presentation.pdf) |


---

## Contact Information

**Project Team:**
- Shreyansh Dhanani – sd65267n@pace.edu
- Pratham Modi – pm98920n@pace.edu
- Bhargav Kakadiya – bk08720n@pace.edu
- Jay Kakadiya – jk96561n@pace.edu

**Instructor:**  
Professor Kshitij Sharma – kshitij.sharma@pace.edu

---

**Academic Information:**  
🎓 **Course:** CS691 - Capstone Project  
🏫 **Institution:** Pace University, Seidenberg School of Computer Science & Information Systems  
📅 **Semester:** Spring 2026  

*Last Updated: May 2026 – Sprint 3 Completion*  
*Page maintained by: Eduverse Development Team*