### 3.1 Response Sequences
User can see available courses on the home feed as well as search for their desired course
User clicks a course and opens a detailed view. Then they can click enroll into the course
After enrolling, a user can start the course which will follow a progression based system with lectures and quizzes with deadlines.
If a deadline is missed, user can be notified via email or notification

### 3.2 External Interface Requirements
**1. User Interfaces**
The interfaces that users will interact with:
Login Interface: The login page must have fields for username, password, and login button. There should also be a button for registration. Additionally, there will be buttons for Oauth implementation.
Dashboard Interface: Detailed dashboard showing enrolled courses, course search, course details, grades, etc. There will be a button on the upper right corner for a drop down menu containing Settings, Edit Profile and Logout.
Course Management Interface: Enrolled courses should be listed down in a page. When a course is opened, a slideshow-like interface should come up. Each slide may be a video with transcript or a text or a quiz segment.
Enrollment Interface: Enrollment page should contain course title with instructor name and a short brief on what the course is about. There shall be an enroll button with price listed upon clicking which will take the user to the payment gateway.
**2. Hardware Interfaces**
Hardware components necessary for the system to function:
Server Hardware: The application shall be hosted on a Debian server.
Client Devices: The application can be accessed without issue from any device with modern browser support. 
**3. Software Interfaces**
Detailed interactions with other software/systems:
Database Management System (DBMS): (MongoDB) Specify the DBMS used, database schema, and interaction methods. (here ER diagram)
Authentication Services: Describe how the system integrates with authentication services (LDAP, OAuth, etc.).
Third-party APIs: Specify any external APIs used for data retrieval or integrations (payment gateways, LMS, etc.).
**4. Communication Interfaces**
The communication protocols utilized:
HTTP/HTTPS: The application aims to use HTTPS/2
API Communication: The application will use RESTful API endpoints or SOAP protocols used for data exchange.
Email Services: The system shall communicate email via SMTP and IMAP.
**5. Accessibility Requirements**
To ensure the system is accessible:
User-Friendly Design: Intuitive and easy to use interfaces must be ensured.
Support for Different Devices: Compatibility with various browsers and device types must be ensured.
Accessibility Standards: The system must comply with accessibility standards (WCAG) for differently-abled users.
**6. Internationalization and Localization**
Requirements for supporting multiple languages or regions:
Multilingual Support: The system will primarily be based in English. Later localization support for different languages can be added.
Localization: The system adapts to regional settings (date formats, currency, etc.) according to the country the localization settings set in.
**7. Security Interfaces**
Interfaces related to system security:
Authentication Mechanisms: Default user authentication method - passwords, MFA - verification via email or phone, authenticator app.
Authorization Controls: There are three user roles according to their access permissions: admin, instructor, student.
Encryption Standards: TLS for the web pages, password encryption - to be filled

### 3.3 Functional requirements
**1. User Management**
User Registration: System must allow users (students, instructors, admins) to register by providing necessary information.
User Login: Authenticate users with username/email and password.
User Roles: Define roles (admin, instructor, student) with associated permissions.
**2. Course Management**
Course Creation: Enable admins or instructors to create new courses with details (name, description, credits, etc.).
Course Modification: Allow authorized users to edit course information.
Course Enrollment: Enable students to enroll in available courses.
Course Search: Provide a search feature for users to find courses based on criteria.
**3. User Dashboard**
Student Dashboard: Show enrolled courses, grades, schedule, and options to manage enrolled courses.
Instructor Dashboard: Display courses taught, student lists, grading options, etc.
Admin Dashboard: Provide administrative features to manage courses, users, and system settings.
**4. Enrollment Management**
Enrollment Process: Allow students to add/drop courses within defined deadlines.
Waitlist Management: Manage waitlisted students and enrollment limits for courses.
**5. Grading System**
Grading Entry: Enable instructors to enter and update grades for enrolled students.
Grade Calculation: Calculate and display overall course grades for students.
**6. Communication**
Announcements: Allow instructors/admins to send announcements to enrolled students.
Messaging System: Provide a messaging feature for communication between students and instructors.
**7. Reporting and Analytics**
Attendance Tracking: Track and report student attendance in courses.
Performance Reports: Generate reports on student performance, course popularity, etc.
**8. Accessibility Features**
Responsive Design: Ensure the system is accessible and usable on different devices (desktop, mobile).
Accessibility Options: Implement features adhering to accessibility standards for differently-abled users.
**9. System Administration**
System Settings: Provide administrative controls to configure system settings.
User Management: Allow admins to manage users, reset passwords, deactivate accounts, etc.
**10. Data Management**
Data Import/Export: Support data import/export functionalities for courses, users, grades, etc.
Backup and Recovery: Implement mechanisms for regular backups and data recovery.

### 3.4 NONFUNCTIONAL REQUIREMENTS
Non-functional requirements are an essential part of any software project, including a Course Management System. These requirements focus on the system's characteristics, constraints, and qualities rather than specific functionalities. Here are some non-functional requirements that you might consider for a Course Management System:
**1. Performance:**
The system should support a minimum of X concurrent users without a significant degradation in performance.
Response time for critical operations (e.g., logging in, accessing course materials) should be less than X seconds
**2. Reliability:**
The system should have a minimum uptime of X% during normal operating hours.
Backup and recovery procedures should be in place to ensure data integrity and availability.
**3. Security:**
User authentication and authorization should follow industry-standard practices.
Data transmission should be encrypted using SSL/TLS.
The system should have mechanisms in place to protect against common security threats, such as SQL injection and cross-site scripting.
**4. Usability:**
The user interface should follow accessibility standards to ensure usability for people with disabilities.
The system should provide adequate feedback to users during their interactions
**5. Availability**
The system should be available 24/7, with scheduled maintenance communicated to users in advance.
Emergency response and support should be available during non-standard hours.
**6. Data Integrity:**
The system should implement mechanisms to ensure the integrity of user data, preventing data corruption or loss.
**7. Cost:**
The system should operate within defined budget constraints, considering hosting costs, maintenance, and support.
These non-functional requirements help ensure that the Course Management System not only meets its functional objectives but also delivers a reliable, secure, and efficient user experience.
