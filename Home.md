# EDUVERSE
### Integrated Learning Management System and Institutional Collaboration Platform

![Eduverse Banner](https://github.com/user-attachments/assets/247314db-505e-4712-8703-0ff9537ef873)

---

## Project Overview

Eduverse is a comprehensive online learning ecosystem designed to bridge the gap between students, course providers, universities, and administrators. The platform facilitates a seamless educational environment where universities can manage institutional subscriptions, course providers can monetize content, and learners can access diverse courses with verified certifications. Inspired by platforms such as Coursera and Udemy, Eduverse enables universities to purchase subscription plans and provide students with free course access, while course providers can create, manage, and monetize educational content.

### Core Objectives
* **Institutional Integration:** Enabling universities to provide curriculum-aligned course access to their student body via centralized subscription management.
* **Content Monetization:** Providing educators and course providers with a professional suite of tools for content creation and revenue generation.
* **Verified Achievement:** Bridging the gap between learning and employment through authenticated certifications.

---

## Technical Specifications

The system architecture is built on a modern full-stack framework to ensure scalability and high availability.

### Tech Stack
| Category | Stack |
| :--- | :--- |
| **Frontend** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) |
| **Backend** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white) ![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white) |
| **Database** |  ![MongoDB](https://img.shields.io/badge/MongoDB-4ea94b?style=for-the-badge&logo=mongodb&logoColor=white) |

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

* **Super Admin:** Manages all users and permissions, approves new providers/universities, and monitors platform-wide financial activities.
* **Course Provider:** Creates and manages courses, uploads multimedia materials (videos, PDFs, quizzes), and monitors student enrollment metrics.
* **University Admin:** Manages students enrolled from their institution, approves university-specific courses, and monitors student progress.
* **Student:** Enrolls in courses, accesses lessons and quizzes, and earns certificates upon successful completion.

---

## Team Members and Roles

| | | | |
| :---: | :---: | :---: | :---: |
| **Shreyansh Dhanani** | **Pratham Modi** | **Bhargav Kakadiya** | **Jay Kakadiya** |
| ![Shreyansh Dhanani](https://github.com/user-attachments/assets/e78be888-b8a5-4901-9648-d3b2d5e63f6b) | ![Pratham Modi](https://github.com/user-attachments/assets/2f9db643-8de2-484e-ae22-d7015f42df1a) | ![Bhargav Kakadiya](https://github.com/user-attachments/assets/9c28d246-ec7b-49bb-afe9-d8bce0d8c92e) | ![Jay Kakadiya](https://github.com/user-attachments/assets/a43d0265-77ba-40d9-bb63-0e178f356dc7) |
| Full Stack Developer / Tech Lead | Backend Developer | Frontend Developer | UI/UX Designer |
| Backend architecture design (NestJS, ExpressJS), Database schema design, Code review | API development, System deployment, Performance optimization | Frontend development (ReactJS), User experience testing, Documentation | UI/UX design, Component architecture |
| sd65267n@pace.edu | pm98920n@pace.edu | bk08720n@pace.edu | jk96561n@pace.edu |

---

## Minimum Viable Product (MVP)

The Minimum Viable Product (MVP) of Eduverse represents the first working version of the platform that includes the essential features required to deliver value to users:

- **User Authentication & Role Management:** Secure registration and login system with Role-Based Access Control (RBAC) managing different user roles (Student, Course Provider, University Admin, Super Admin)
- **Course Creation & Management:** Course providers can create and upload courses with details such as title, description, price, lessons, and learning materials (videos, PDFs)
- **Course Enrollment & Learning Access:** Students can browse available courses, enroll in them, and access learning materials
- **Quiz & Assessment System:** Students can complete quizzes and assessments within courses
- **Certificate Generation:** Students receive digital certificates upon successful course completion
- **Admin Dashboard & Platform Management:** Super Admin can manage users, courses, and universities while monitoring platform activity

---

## Diagrams

### Architecture Diagram
![Architecture Diagram](https://github.com/user-attachments/assets/ca501dbe-130d-48b0-a617-c3d3bcb6a5bb)

### Use Case Diagram
![Use Case Diagram](https://github.com/user-attachments/assets/4f0309e9-5c2d-4294-8217-ded26f8f7a43)

### ER Diagram
![ER Diagram](https://github.com/user-attachments/assets/6f7d76a6-6f5d-4ab0-8dae-861732f77850)

### Sequence Diagram - Course Enrollment
![Sequence Diagram](https://github.com/user-attachments/assets/8a3b2c1d-4e5f-6a7b-8c9d-0e1f2a3b4c5d)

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
- Her university classes feel stuck in the past—learning theory that won't help her land a job
- Overwhelmed by course options and unsure which ones are actually good
- Worries that self-learning won't be taken seriously by employers without proof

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

## CS691 - Spring 2026 Deliverables

### Presentations (Sprint Reviews)

#### Deliverable 1 (Sprint 0)
| Item | Link |
| :--- | :--- |
| **Presentation Video** | [Sprint 0 Presentation Video](link) |
| **Presentation Slides** | [Sprint 0 Technical Presentation](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE(Sprint%20-0)%20Presentation.pdf) |

#### Deliverable 2 (Sprint 1)
| Item | Link |
| :--- | :--- |
| **Presentation Video** | [Sprint 1 Presentation Video](link) |
| **Presentation Slides** | [Sprint 1 Technical Presentation](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE_Sprint1_Presentation.pdf) |
| **Prototype** | [Interactive Prototype](link) |
| **Live Demo** | [Application Demo](link) |

---

## Sprint Backlogs

### Product Backlog
| Module ID | Module | User Story | Story Points | Priority |
| :---: | :--- | :--- | :---: | :---: |
| PF-01 | Project Foundation | As a team, we need to define the project objective, scope, and core components. | 2 | High |
| PF-02 | Project Foundation | As a team, we need to learn and finalize the technology stack (ReactJS, NestJS, PostgreSQL). | 10 | High |
| PF-03 | Project Foundation | As a developer, I need to design and set up the database schema. | 2 | High |
| PF-04 | Project Foundation | As a developer, I need to define the core modules of the application. | 2 | High |
| MD-01 | Model Design | As a developer, I need to develop the core data models for the application. | 5 | High |
| MD-02 | Model Design | As a developer, I need to test the data models for integrity and performance. | 5 | Medium |
| UI-01 | User Interface | As a UI/UX designer, I need to design a user-friendly interface for all user roles. | 10 | High |
| AA-01 | Authentication | As a user, I want to register for an account with my role. | 5 | High |
| AA-02 | Authentication | As a registered user, I want to log in securely to the platform. | 5 | High |
| AA-03 | Authentication | As a user, I want to manage my profile and update details. | 5 | Medium |
| CM-01 | Course Management | As a course provider, I want to create courses and upload multimedia content. | 10 | High |
| CM-02 | Course Management | As a course provider, I want to set prices and manage course availability. | 8 | High |
| CM-03 | Course Management | As a course provider, I want to view student enrollments. | 3 | Medium |
| CD-01 | Course Discovery | As a student, I want to search for and browse available courses. | 3 | High |
| CD-02 | Course Discovery | As a student, I want to view detailed course information before enrolling. | 3 | High |
| LE-01 | Learning Experience | As a student, I want to enroll in courses and access all materials. | 5 | High |
| LE-02 | Learning Experience | As a student, I want to take quizzes and assessments. | 5 | High |
| LE-03 | Learning Experience | As a course provider, I want to auto-generate quizzes using AI. | 8 | Medium |
| LE-04 | Learning Experience | As a student, I want to receive certificates upon completion. | 2 | High |
| LE-05 | Learning Experience | As a student, I want to provide feedback and rate courses. | 5 | Low |
| UM-01 | University Management | As a university admin, I want to purchase course plans. | 5 | High |
| UM-02 | University Management | As a university admin, I want to assign courses to students. | 5 | High |
| AI-01 | AI Features | As a student, I want an AI chatbot for instant answers. | 8 | Medium |
| SA-01 | Super Admin | As a super admin, I want to manage all users. | 5 | High |
| SA-02 | Super Admin | As a super admin, I need to approve new providers/universities. | 5 | High |
| SA-03 | Super Admin | As a super admin, I want analytics on usage and revenue. | 5 | Medium |
| PAY-01 | Payments | As a user, I want to securely purchase courses. | 8 | High |
| PA-01 | Provider Analytics | As a course provider, I want to analyze engagement and sales. | 5 | Medium |
| SYS-01 | System & Compliance | As a developer, I need to ensure data protection compliance. | 5 | High |

### Sprint 1 Completed Tasks
| Task ID | Module | User Story | Story Points | Status |
| :---: | :--- | :--- | :---: | :---: |
| AA-01 | Authentication | As a user, I want to register for an account with my role (Student, University, Course Provider). | 5 | ✅ Completed |
| AA-02 | Authentication | As a registered user, I want to log in securely to the platform. | 5 | ✅ Completed |
| AA-03 | Authentication | As a user, I want to manage my profile, update my details, and change my password. | 5 | ✅ Completed |
| CM-01 | Course Management | As a course provider, I want to create new courses and upload multimedia content (videos, PDFs). | 10 | ✅ Completed |
| CM-02 | Course Management | As a course provider, I want to set prices and manage the availability of my courses. | 8 | ✅ Completed |
| CD-01 | Course Discovery | As a student, I want to search for and browse available courses. | 3 | ✅ Completed |
| CD-02 | Course Discovery | As a student, I want to view detailed information about a course before enrolling. | 3 | ✅ Completed |
| LE-01 | Learning Experience | As a student, I want to enroll in a course and access all its lessons and materials. | 5 | ✅ Completed |

### Sprint 2 Planned Stories
| Task ID | Module | User Story | Story Points | Priority |
| :---: | :--- | :--- | :---: | :---: |
| LE-02 | Learning Experience | As a student, I want to take quizzes and complete assessments within a course. | 5 | High |
| LE-04 | Learning Experience | As a student, I want to receive a certificate upon successfully completing a course. | 5 | High |
| LE-05 | Learning Experience | As a student, I want to provide feedback and rate the courses I have completed. | 5 | Medium |
| UM-01 | University Management | As a university admin, I want to browse and purchase course plans for my institution. | 10 | High |
| UM-02 | University Management | As a university admin, I want to assign purchased course plans to specific students. | 8 | High |
| CM-03 | Course Management | As a course provider, I want to view and manage student enrollments for my courses. | 3 | High |
| PAY-01 | Payments | As a user, I want to securely purchase courses or university plans using a payment gateway. | 3 | High |

---

## Sprint Burndown Charts and Metrics

### Sprint 1 Burndown Chart
![Sprint 1 Burndown Chart](https://github.com/user-attachments/assets/9b8a7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d)

### Sprint 1 Velocity Chart
![Sprint 1 Velocity](https://github.com/user-attachments/assets/1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d)

### Sprint 1 Completed/Committed Ratio
![Sprint 1 Completion Ratio](https://github.com/user-attachments/assets/2b3c4d5e-6f7a-8b9c-0d1e-2f3a4b5c6d7e)

**Sprint 1 Metrics Summary:**
- **Total Committed Story Points:** 44
- **Total Completed Story Points:** 44
- **Sprint Completion Rate:** 100%
- **Team Velocity:** 44 story points per sprint

---

## Sprint 1 Retrospective

Based on professor feedback from Sprint 0, we focused on making our retrospective more specific to actual sprint work with measurable goals tied to the backlog.

**What Went Well:**
- Successful implementation of authentication system with role-based registration
- Course creation and management features fully functional
- Team collaboration and communication were strong
- All committed stories were completed on time

**Challenges Faced:**
- Initial learning curve with NestJS framework
- Integration of multimedia content upload required additional testing
- Database schema optimization needed refinement

**Improvements for Next Sprint:**
- More detailed task breakdown for complex stories
- Earlier start on payment gateway integration research
- Enhanced testing strategy for quiz and assessment features

---

## Application Screenshots (Sprint 1 Demo)

### User Homepage
![User Homepage](https://github.com/user-attachments/assets/3c4d5e6f-7a8b-9c0d-1e2f-3a4b5c6d7e8f)

### User Registration
![User Registration](https://github.com/user-attachments/assets/4d5e6f7a-8b9c-0d1e-2f3a-4b5c6d7e8f9a)

### User Login
![User Login](https://github.com/user-attachments/assets/5e6f7a8b-9c0d-1e2f-3a4b-5c6d7e8f9a0b)

### University Registration
![University Registration](https://github.com/user-attachments/assets/6f7a8b9c-0d1e-2f3a-4b5c-6d7e8f9a0b1c)

### University Login
![University Login](https://github.com/user-attachments/assets/7a8b9c0d-1e2f-3a4b-5c6d-7e8f9a0b1c2d)

### Course Provider Registration
![Course Provider Registration](https://github.com/user-attachments/assets/8b9c0d1e-2f3a-4b5c-6d7e-8f9a0b1c2d3e)

### Course Provider Dashboard
![Course Provider Dashboard](https://github.com/user-attachments/assets/9c0d1e2f-3a4b-5c6d-7e8f-9a0b1c2d3e4f)

### Course Provider - Upload Course
![Upload Course](https://github.com/user-attachments/assets/0d1e2f3a-4b5c-6d7e-8f9a-0b1c2d3e4f5a)

### User Course Dynamic View
![Course Dynamic View](https://github.com/user-attachments/assets/1e2f3a4b-5c6d-7e8f-9a0b-1c2d3e4f5a6b)

---

## User Stories and Acceptance Criteria

### Sample User Stories with Acceptance Criteria

#### AA-01: User Registration
**As a** user,  
**I want to** register for an account with my role (Student, University, Course Provider),  
**So that** I can access role-specific features of the platform.

**Acceptance Criteria:**
- [ ] Registration form includes fields: name, email, password, confirm password, role selection
- [ ] Email validation ensures proper format
- [ ] Password must be at least 8 characters with one uppercase, one number, and one special character
- [ ] Role selection displays role-appropriate additional fields
- [ ] Upon submission, verification email is sent to user
- [ ] Duplicate email addresses are rejected with appropriate message
- [ ] Success message displayed upon completion

#### CM-01: Course Creation
**As a** course provider,  
**I want to** create new courses and upload multimedia content,  
**So that** I can offer educational materials to students.

**Acceptance Criteria:**
- [ ] Course creation form includes: title, description, category, price, thumbnail image
- [ ] Support for multiple lesson addition within a course
- [ ] Each lesson supports video upload (MP4, MOV) and PDF attachments
- [ ] Preview mode available before publishing
- [ ] Draft save functionality allows partial completion
- [ ] Validation ensures required fields are completed before publishing
- [ ] Success notification upon course publication

---

## Application Test Cases

### Authentication Module Test Cases
| Test Case ID | Test Case Description | Expected Result | Status |
| :---: | :--- | :--- | :---: |
| TC-AUTH-01 | Verify user registration with valid data for Student role | User created successfully, verification email sent | ✅ Pass |
| TC-AUTH-02 | Verify user registration with valid data for Provider role | User created successfully, pending approval | ✅ Pass |
| TC-AUTH-03 | Verify registration with existing email | Error message displayed: "Email already registered" | ✅ Pass |
| TC-AUTH-04 | Verify login with correct credentials | User redirected to role-specific dashboard | ✅ Pass |
| TC-AUTH-05 | Verify login with incorrect password | Error message displayed: "Invalid credentials" | ✅ Pass |
| TC-AUTH-06 | Verify profile update functionality | Changes saved and displayed correctly | ✅ Pass |

### Course Management Test Cases
| Test Case ID | Test Case Description | Expected Result | Status |
| :---: | :--- | :--- | :---: |
| TC-COURSE-01 | Verify course creation with all required fields | Course created successfully | ✅ Pass |
| TC-COURSE-02 | Verify video upload within course lesson | Video uploads and plays correctly | ✅ Pass |
| TC-COURSE-03 | Verify PDF attachment upload | PDF uploads and downloads correctly | ✅ Pass |
| TC-COURSE-04 | Verify course price update | Price updates across platform | ✅ Pass |
| TC-COURSE-05 | Verify course draft save | Draft saved, not visible to students | ✅ Pass |

### Course Discovery Test Cases
| Test Case ID | Test Case Description | Expected Result | Status |
| :---: | :--- | :--- | :---: |
| TC-DISC-01 | Verify course search by keyword | Relevant courses displayed | ✅ Pass |
| TC-DISC-02 | Verify course filtering by category | Only courses from selected category shown | ✅ Pass |
| TC-DISC-03 | Verify course detail view | Complete course information displayed | ✅ Pass |
| TC-DISC-04 | Verify course enrollment | Student enrolled, course appears in "My Courses" | ✅ Pass |

---

## Team Working Agreement

| Document Description | Link |
| :--- | :--- |
| **Team Working Agreement** | [View Team Agreement Document](https://github.com/shreyanshdhanani/eduverse/blob/main/Team_Working_Agreement.pdf) |

### Meeting Schedule
- **Daily Stand-up:** 30 minutes via video/voice call (10:00 AM, Monday-Friday)
- **Sprint Planning:** Every Monday, 45 minutes to 1 hour
- **Sprint Review/Retrospective:** Every Friday, 45 minutes
- **Ad-hoc Meetings:** Scheduled as needed via mutual agreement

### Task Commitment & Deadlines
- All tasks assigned during sprint planning must be updated on the project board within 24 hours
- Tasks should be updated with status (To Do, In Progress, Blocked, Done) daily
- If a deadline cannot be met, communicate at least 24 hours in advance

### Work Distribution
- Work is distributed based on role responsibilities and individual capacity
- All members commit to equal contribution and shared ownership
- Code reviews are mandatory before merging to main branch
- Documentation is part of "done" for every task

### Communication Protocols
- **Primary Channel:** WhatsApp group (urgent matters)
- **Secondary Channel:** GitHub Issues (task-specific discussions)
- **Response Time:** Within 4 hours during working hours (10:00 AM - 7:00 PM)
- **File Sharing:** Google Drive for documents, GitHub for code
- All major decisions must be documented in writing

---

## Additional Project Artifacts

### Product Personas
- [Maya Chen - Student Persona](#1-the-student--maya-chen)
- [Dr. Anya Sharma - University Administrator](#2-the-university-administrator--dr-anya-sharma)
- [Alex Rivera - Course Provider](#3-the-course-provider--alex-rivera)

### User Stories
- [Complete Product Backlog](#product-backlog)
- [Sprint 1 Completed Stories](#sprint-1-completed-tasks)
- [Sprint 2 Planned Stories](#sprint-2-planned-stories)

### Acceptance Criteria
- [AA-01: User Registration](#aa-01-user-registration)
- [CM-01: Course Creation](#cm-01-course-creation)

### Application Test Cases
- [Authentication Module Test Cases](#authentication-module-test-cases)
- [Course Management Test Cases](#course-management-test-cases)
- [Course Discovery Test Cases](#course-discovery-test-cases)

---

## Quick Links

| Resource | Link |
| :--- | :--- |
| **GitHub Repository** | [https://github.com/shreyanshdhanani/eduverse](https://github.com/shreyanshdhanani/eduverse) |
| **Wiki Home** | [https://github.com/shreyanshdhanani/eduverse/wiki](https://github.com/shreyanshdhanani/eduverse/wiki) |
| **Live Application** | [Coming Soon] |
| **Sprint 0 Presentation** | [View PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE(Sprint%20-0)%20Presentation.pdf) |
| **Sprint 1 Presentation** | [View PDF](https://github.com/shreyanshdhanani/eduverse/blob/main/EDUVERSE_Sprint1_Presentation.pdf) |

---

## Contact Information

**Project Team:**  
- Shreyansh Dhanani: sd65267n@pace.edu  
- Pratham Modi: pm98920n@pace.edu  
- Bhargav Kakadiya: bk08720n@pace.edu  
- Jay Kakadiya: jk96561n@pace.edu  

**Course Instructor:**  
Professor Kshitij Sharma: kshitij.sharma@pace.edu  

---

**Academic Information:**  
🎓 Course: CS691 - Capstone Project  
🏫 Institution: Pace University, Seidenberg School of Computer Science  
📅 Semester: Spring 2026  

---

*Last Updated: March 2026 | Sprint 1 Completion*  
*Page maintained by: Eduverse Development Team*