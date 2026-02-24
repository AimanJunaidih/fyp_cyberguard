# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## CyberGuard: Mobile Cybersecurity Awareness Training System

---

### Document Information
**Project Title:** CyberGuard  
**Document Type:** Software Requirements Specification  
**Version:** 1.0  
**Date:** February 2026  
**Prepared By:** Aiman Jun  

---

## 1. INTRODUCTION

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the functional and non-functional requirements of the CyberGuard system. It serves as a comprehensive reference for system development, validation, and evaluation throughout the project lifecycle. This document is intended for:

- **Developers** – to understand system requirements and guide implementation
- **Project Supervisors** – to oversee project progress and ensure alignment with objectives
- **Examiners** – to evaluate the completeness and quality of the system design

The SRS establishes a clear understanding of what the CyberGuard system shall accomplish and provides measurable criteria for assessing system completeness and correctness.

### 1.2 Scope of System

CyberGuard is a web-based cybersecurity awareness training system designed to improve cybersecurity knowledge among university students and general users. The system provides an interactive learning environment that combines educational content, simulated cybersecurity scenarios, and assessment tools to enhance user awareness of cybersecurity threats and best practices.

**What CyberGuard Does:**
- Provides structured cybersecurity awareness training through learning modules on mobile devices
- Presents simulated cybersecurity scenarios to demonstrate real-world threats
- Delivers interactive quizzes to assess user understanding
- Evaluates user performance using rule-based logic algorithms
- Provides immediate feedback and performance analytics to support learning
- Enables administrators to manage learning content and monitor user progress via mobile interface

**What CyberGuard Does NOT Do:**
- Perform real-time intrusion detection or network monitoring
- Conduct advanced AI-based threat prediction or machine learning analysis
- Provide penetration testing or vulnerability assessment tools
- Offer live cyber attack defense mechanisms
- Replace comprehensive cybersecurity certification programs

The system focuses exclusively on education and awareness training, not on active security infrastructure or threat detection.

### 1.3 Intended Users

The CyberGuard system is designed to serve two distinct user categories:

**1. General Users (Trainees)**
- Primary target audience: university students and individuals seeking cybersecurity awareness training
- Purpose: to acquire fundamental cybersecurity knowledge and skills
- Expected activities: accessing learning materials on mobile devices, participating in simulated scenarios, completing quizzes, and reviewing performance feedback

**2. System Administrators (Trainers/Lecturers)**
- Target audience: educators, trainers, and system managers
- Purpose: to manage educational content and monitor trainee progress
- Expected activities: creating and updating learning modules, managing quiz questions, viewing user performance analytics, and administering the system through mobile interface

---

## 2. OVERALL DESCRIPTION

### 2.1 User Characteristics

**General Users (Trainees):**
- **Technical Skills:** Basic smartphone/tablet operation skills
- **Prior Knowledge:** No prior cybersecurity knowledge required
- **Learning Objectives:** Gain awareness of common cybersecurity threats such as phishing, password security, social engineering, and safe internet practices
- **Expected Behaviour:** Self-paced learning, completion of assigned modules and quizzes
- **Motivation:** Academic requirements, personal interest in cybersecurity, or professional development

**System Administrators (Trainers):**
- **Technical Skills:** Fundamental understanding of cybersecurity concepts and system management
- **Prior Knowledge:** Intermediate knowledge of cybersecurity awareness topics
- **Responsibilities:** Content creation, curriculum management, performance monitoring
- **Expected Behaviour:** Regular content updates, monitoring of user progress, and system maintenance
- **Technical Proficiency:** Comfortable with mobile applications and content management interfaces

### 2.2 Operating Environment

**Platform Requirements:**
- **System Type:** Mobile application for Android and iOS platforms
- **Supported Platforms:** Android 6.0 (API level 23) and above, iOS 12.0 and above
- **Device Compatibility:** Smartphones and tablets
- **Internet Connection:** Stable internet connection required for all system functions
- **Screen Resolution:** Adaptive to various mobile screen sizes (minimum 4.5 inches recommended)
- **Storage:** Minimum 100 MB free storage space for app installation

**Backend Environment:**
- **Hosting:** Cloud-based backend (Supabase)
- **Database:** Backend database system for storing user data, learning content, and quiz results
- **Authentication:** Secure user authentication and session management
- **Network Requirements:** HTTPS support for secure data transmission

### 2.3 Constraints

The following table outlines the constraint requirements for the CyberGuard mobile application:

| **CR_ID** | **Constraint Requirement** |
|-----------|---------------------------|
| CR001 | The application must be installed on devices running Android 6.0 (API level 23) or higher for Android devices, or iOS 12.0 or higher for Apple devices. Older versions are not supported due to security and compatibility requirements. |
| CR002 | A stable internet connection (WiFi or mobile data) is required for all core functionalities including authentication, accessing learning modules, participating in simulations, taking quizzes, and syncing progress data to the backend server. |
| CR003 | The mobile device must have a minimum of 100 MB free storage space available for application installation and local data caching. Additional storage may be required for offline content caching. |
| CR004 | Users must grant necessary device permissions including internet access and local storage access for the application to function properly. Denial of critical permissions may limit application functionality. |
| CR005 | The backend system must be hosted on a secure cloud infrastructure (Supabase) with HTTPS protocol enforced for all API communications to ensure data security and prevent unauthorized access. |
| CR006 | The application requires a minimum screen size of 4.5 inches (measured diagonally) for optimal user experience. Smaller screens may result in compromised usability and readability. |
| CR007 | Development and deployment are constrained by the academic semester timeline with final submission deadline aligned with FYP requirements. All features must be completed within the allocated timeframe. |
| CR008 | The system is limited to Flutter framework and available Dart packages for cross-platform mobile development. Technology choices are constrained by framework capabilities and compatibility. |
| CR009 | The AI assistant feature requires integration with external AI service providers (e.g., Google Gemini API) and is dependent on API availability, quota limits, and response times. Service disruptions may affect AI assistant functionality. |
| CR010 | Quiz evaluation and performance analytics are based on rule-based algorithms and predefined logic. The system does not employ advanced machine learning or adaptive testing mechanisms. |
| CR011 | Content management and updates are constrained to administrator-created materials. The system does not support automated content generation or crowd-sourced contributions. |
| CR012 | The application must comply with data protection regulations (e.g., GDPR, PDPA) regarding user personal information, requiring secure storage, encrypted transmission, and appropriate data retention policies. |
| CR013 | Development is conducted by a single developer (FYP student), limiting the scope of features, testing coverage, and deployment complexity. Complex enterprise features may be excluded due to resource constraints. |
| CR014 | The certificate generation feature is limited to predefined templates and completion criteria. Custom certificate designs or external certification authority integration are not supported. |
| CR015 | Emergency support functionality provides informational guidance only and does not replace professional cybersecurity incident response services or real-time technical support. |

### 2.4 Dependencies

The functionality and effectiveness of the CyberGuard mobile application depend on the following factors:

| **DP_ID** | **Dependency Requirements** |
|-----------|---------------------------|
| DP001 | Availability of cloud backend infrastructure (Supabase) to ensure the mobile application is accessible to users at all times. The platform's deployment, authentication services, database operations, and real-time data synchronization are dependent on Supabase cloud service reliability and uptime. |
| DP002 | Access to stable and reliable internet connectivity (WiFi or mobile data) for all users. The application's core functionalities including user authentication, content delivery, quiz participation, AI assistant interaction, and progress synchronization require continuous network access. |
| DP003 | Availability of external AI service provider (Google Gemini API) for the AI assistant feature. The chatbot functionality relies on third-party API availability, response times, and quota allocations. API service disruptions or quota exhaustion may impact the AI assistant's ability to provide security recommendations. |
| DP004 | A stable database service (PostgreSQL via Supabase) to store and retrieve user data, learning content, quiz questions, performance analytics, certificates, and news articles. The app's functionality relies heavily on the database backend for managing all content and tracking user progress. |
| DP005 | Continuous engagement from system administrators (lecturers/trainers) in creating, updating, and maintaining learning modules, quiz questions, simulation scenarios, news articles, and cybersecurity resources. The quality and relevance of training content depends on regular administrative contributions and updates. |
| DP006 | Participation and active engagement from university students and general users in utilizing the platform's features including training modules, simulations, games, and assessments. The success and validation of the application depend on consistent user interaction and feedback for continuous improvement. |
| DP007 | Availability of mobile platform services including Google Play Store for Android distribution and Apple App Store for iOS distribution. Application deployment, updates, and user acquisition are dependent on compliance with platform policies and approval processes. |
| DP008 | Access to current cybersecurity threat intelligence and educational standards to ensure that training content, simulations, and resources remain relevant and up-to-date with evolving cyber threats and industry best practices. |
| DP009 | Compatibility with Flutter framework updates and Dart package ecosystem. Application maintenance and feature enhancements depend on framework stability, package availability, and community support for cross-platform mobile development. |
| DP010 | User devices meeting minimum technical specifications (Android 6.0+/iOS 12.0+, 100MB storage, 4.5" screen) to ensure proper application installation and optimal user experience across target platforms. |

**Table 2.4.1 General Dependencies Requirements of CyberGuard Mobile Application**

### 2.5 User Access Function

The following table defines the access permissions for each user type within the CyberGuard mobile application:

| **Function** | **Feature/Module** | **General User (Trainee)** | **Admin User (Trainer)** |
|--------------|-------------------|:-------------------------:|:------------------------:|
| **Authentication** | Register Account | ✓ | ✗ |
| | Login Account | ✓ | ✓ |
| | Logout | ✓ | ✓ |
| **Training Hub** | Access Learning Modules | ✓ | ✓ |
| | Track Learning Progress | ✓ | ✗ |
| | Complete Training Courses | ✓ | ✗ |
| | Earn Badges/Achievements | ✓ | ✗ |
| **Training Simulations** | Phishing Email Simulation | ✓ | ✓ |
| | Scam Simulator | ✓ | ✓ |
| | Dark Web Simulation | ✓ | ✓ |
| | Adware Simulation | ✓ | ✓ |
| | Infection Simulator | ✓ | ✓ |
| | Cyber Attack Scenarios | ✓ | ✓ |
| | Device Shield Training | ✓ | ✓ |
| **Games & Challenges** | Hack Simulator Game | ✓ | ✗ |
| | Access Games Section | ✓ | ✗ |
| | Participate in Daily Challenges | ✓ | ✗ |
| | Complete Password Dojo | ✓ | ✗ |
| | Earn Game Points/Scores | ✓ | ✗ |
| **Assessment** | Take Quizzes | ✓ | ✗ |
| | View Quiz Results | ✓ | ✗ |
| | View Performance Feedback | ✓ | ✗ |
| | Retake Failed Quizzes | ✓ | ✗ |
| **Performance & Analytics** | View Personal Progress Dashboard | ✓ | ✗ |
| | View Personal Statistics | ✓ | ✗ |
| | Track Achievements | ✓ | ✗ |
| | View Performance History | ✓ | ✗ |
| | View User Performance Analytics | ✗ | ✓ |
| | Access System-wide Statistics | ✗ | ✓ |
| | Generate Performance Reports | ✗ | ✓ |
| | View User Activity Logs | ✗ | ✓ |
| **Resources** | Access Cybersecurity Resources | ✓ | ✓ |
| | View Resource Details | ✓ | ✓ |
| | Search Resources | ✓ | ✓ |
| | Create/Edit Resources | ✗ | ✓ |
| | Delete Resources | ✗ | ✓ |
| **News & Updates** | View News Feed | ✓ | ✓ |
| | Read News Articles | ✓ | ✓ |
| | View News Details | ✓ | ✓ |
| | Create/Publish News | ✗ | ✓ |
| | Edit/Delete News | ✗ | ✓ |
| **AI Assistant** | Chat with AI Security Assistant | ✓ | ✓ |
| | Ask Security Questions | ✓ | ✓ |
| | Get Security Recommendations | ✓ | ✓ |
| **Security Tools** | Use Breach Checker Tool | ✓ | ✓ |
| | Check Email/Password Breaches | ✓ | ✓ |
| | Access Security Tools | ✓ | ✓ |
| **Emergency Support** | Access Emergency Support | ✓ | ✓ |
| | View Emergency Contacts | ✓ | ✓ |
| | Report Security Incidents | ✓ | ✓ |
| **Certificates** | View Earned Certificates | ✓ | ✗ |
| | Download Certificates | ✓ | ✗ |
| | Generate Completion Certificates | ✓ | ✗ |
| **Profile Management** | View Personal Profile | ✓ | ✓ |
| | Edit Profile Information | ✓ | ✓ |
| | Change Password | ✓ | ✓ |
| | View About/Help Information | ✓ | ✓ |
| | App Settings & Preferences | ✓ | ✓ |
| **Search** | Global Search Functionality | ✓ | ✓ |
| | Search Modules & Resources | ✓ | ✓ |
| **Content Management** | Create Learning Modules | ✗ | ✓ |
| | Edit Learning Modules | ✗ | ✓ |
| | Delete Learning Modules | ✗ | ✓ |
| | Create Quiz Questions | ✗ | ✓ |
| | Edit Quiz Questions | ✗ | ✓ |
| | Delete Quiz Questions | ✗ | ✓ |
| | Manage Simulation Scenarios | ✗ | ✓ |
| | Manage Password Dojo Challenges | ✗ | ✓ |
| **Admin-Specific** | Access Admin Dashboard | ✗ | ✓ |
| | View All Users | ✗ | ✓ |
| | Manage User Accounts | ✗ | ✓ |
| | Delete User Accounts | ✗ | ✓ |
| | Manage Daily Challenges | ✗ | ✓ |
| | View Admin Statistics | ✗ | ✓ |
| | System Configuration | ✗ | ✓ |

**Legend:**
- ✓ = Access Granted
- ✗ = Access Denied

**Notes:**
1. Admin users are typically created by system administrators or through a separate admin registration process
2. Admin users can access learning modules, simulations, and games for preview and testing purposes
3. General users can only view their own progress, performance, and earned certificates
4. Admin users have comprehensive oversight of all user activities and system content management
5. Emergency support and AI assistant features are available to all users for enhanced security awareness
6. Security tools like Breach Checker are educational tools available to all users

---

## 3. FUNCTIONAL REQUIREMENTS

This section defines the functional requirements of the CyberGuard system based on user roles and system capabilities.

### 3.1 Table of Functional Requirements

**Table 3.1.1 Table of Functional Requirements of CyberGuard Mobile Application**

| **User Role** | **Functional Requirement** |
|---------------|---------------------------|
| **User (Trainee)** | Register Account |
| | Login Account |
| | Access Learning Modules |
| | Start Cybersecurity Simulation |
| | Take Quiz |
| | View Quiz Results |
| | Track Learning Progress |
| | View Achievements and Badges |
| | Generate Completion Certificate |
| | Play Cybersecurity Games |
| | Complete Daily Challenges |
| | Scan URL for Safety |
| | Detect Smishing Messages |
| | View Cybersecurity News |
| | Search Modules and Resources |
| | Access Emergency Support |
| | View and Edit Profile |
| | Logout Account |
| **Admin (Trainer)** | Login Account |
| | View User Accounts |
| | Delete User Accounts |
| | View User Statistics |
| | Manage Quiz Questions (Add and Delete) |
| | Manage Daily Questions (Add and Delete) |
| | Logout Account |

---

## 4. NON-FUNCTIONAL REQUIREMENTS

### 4.1 Usability

**NFR-01:** The system shall be user-friendly and intuitive, enabling users with minimal technical background to navigate and utilize all features without extensive training. The mobile interface shall follow established mobile UI/UX principles and provide clear instructions and guidance.

**NFR-02:** The system shall provide consistent navigation and interface design across all modules and features to minimize learning curve and user confusion.

**NFR-03:** The system shall provide helpful error messages and validation feedback to guide users in correcting input errors.

### 4.2 Security

**NFR-04:** The system shall protect user data through secure authentication mechanisms, including password hashing and encrypted storage of sensitive information.

**NFR-05:** The system shall implement role-based access control to ensure that only authorized administrators can access administrative functions.

**NFR-06:** The system shall use HTTPS protocol for all data transmission to protect against eavesdropping and man-in-the-middle attacks.

**NFR-07:** The system shall enforce password complexity requirements to enhance account security.

### 4.3 Performance

**NFR-08:** The system shall respond to user actions and requests within an acceptable timeframe (typically within 2-3 seconds under normal load conditions).

**NFR-09:** The system shall support concurrent access by multiple users without significant degradation in performance.

**NFR-10:** Learning module content and quiz questions shall load efficiently to maintain a smooth user experience.

### 4.4 Reliability

**NFR-11:** The system shall ensure data consistency and integrity, preventing data loss or corruption during normal operations.

**NFR-12:** The system shall implement appropriate error handling mechanisms to gracefully manage exceptions and prevent system crashes.

**NFR-13:** The system shall maintain high availability with minimal downtime, subject to hosting infrastructure capabilities.

### 4.5 Maintainability

**NFR-14:** The system shall be developed using modular design principles to facilitate future enhancements and maintenance.

**NFR-15:** The codebase shall follow coding standards and best practices to ensure readability and maintainability.

### 4.6 Portability

**NFR-16:** The system shall be accessible across both Android and iOS mobile platforms.

**NFR-17:** The system shall employ responsive design principles to adapt to various mobile screen sizes and orientations.

---

## 5. USE CASE SUMMARY

This section provides a mapping of system actors to their respective use cases and associated functional requirements.

### 5.1 User (Trainee) Use Cases

| Use Case ID | Use Case Name | Description | Related FR |
|-------------|---------------|-------------|------------|
| UC-01 | Register Account | User creates a new account in the system | Register Account |
| UC-02 | Login to System | User authenticates and accesses the platform | Login Account |
| UC-03 | Access Learning Module | User views and studies cybersecurity training content | Access Learning Modules |
| UC-04 | Participate in Simulation | User interacts with simulated cybersecurity scenarios | Start Cybersecurity Simulation |
| UC-05 | Take Quiz | User completes assessment quiz for a module | Take Quiz |
| UC-06 | View Quiz Results | User reviews quiz performance and feedback | View Quiz Results |
| UC-07 | Track Progress | User monitors learning progress and achievements | Track Learning Progress |
| UC-08 | View Achievements | User views earned badges and achievements | View Achievements and Badges |
| UC-09 | Get Certificate | User generates completion certificate after finishing a module | Generate Completion Certificate |
| UC-10 | Play Games | User participates in cybersecurity-themed games | Play Cybersecurity Games |
| UC-11 | Daily Challenge | User completes daily cybersecurity challenge | Complete Daily Challenges |
| UC-12 | Scan URL | User scans a suspicious URL for safety | Scan URL for Safety |
| UC-13 | Detect Smishing | User submits a message or screenshot to detect smishing | Detect Smishing Messages |
| UC-14 | View News | User reads cybersecurity news and updates | View Cybersecurity News |
| UC-15 | Search Content | User searches for modules and resources | Search Modules and Resources |
| UC-16 | Emergency Support | User accesses emergency cybersecurity support information | Access Emergency Support |
| UC-17 | Manage Profile | User views and updates personal profile information | View and Edit Profile |
| UC-18 | Logout | User logs out of the system | Logout Account |

### 5.2 Administrator (Trainer) Use Cases

| Use Case ID | Use Case Name | Description | Related FR |
|-------------|---------------|-------------|------------|
| UC-19 | Admin Login | Administrator authenticates and accesses admin panel | Login Account |
| UC-20 | View Users | Administrator views list of all registered users | View User Accounts |
| UC-21 | Delete User | Administrator removes a user account from the system | Delete User Accounts |
| UC-22 | View Statistics | Administrator views overall user performance statistics | View User Statistics |
| UC-23 | Manage Quiz Questions | Administrator adds or deletes quiz questions per training module | Manage Quiz Questions (Add and Delete) |
| UC-24 | Manage Daily Questions | Administrator adds or deletes daily challenge questions | Manage Daily Questions (Add and Delete) |
| UC-25 | Admin Logout | Administrator logs out of the system | Logout Account |


---

## 6. EXTERNAL INTERFACE REQUIREMENTS

### 6.1 User Interfaces

The system shall provide the following mobile screen interfaces:
- **Login/Registration Screen:** For user authentication and account creation
- **User Dashboard Screen:** Overview of learning progress and available modules
- **Learning Module Screen:** Display of educational content and materials optimized for mobile viewing
- **Simulation Screen:** Interactive cybersecurity scenario interface
- **Quiz Screen:** Question presentation and answer submission interface optimized for mobile interaction
- **Results Screen:** Display of quiz scores and feedback
- **Admin Dashboard Screen:** Overview of system statistics and management tools
- **Content Management Screen:** Tools for creating and editing learning materials

### 6.2 Hardware Interfaces

The system operates as a mobile application and does not require specific hardware interfaces beyond standard mobile device capabilities. The app may utilize device features such as:
- **Touchscreen:** For user interaction and navigation
- **Network Interface:** For internet connectivity (WiFi/Mobile Data)
- **Storage:** For local app data caching

### 6.3 Software Interfaces

- **Database System:** Interface with backend database (Supabase/PostgreSQL) for data persistence
- **Authentication Service:** Integration with Supabase authentication for user management
- **Backend API:** RESTful API communication using HTTP/HTTPS protocols
- **Mobile Operating System:** Android and iOS platform APIs

---

## 7. APPENDICES

### 7.1 Glossary

- **SRS:** Software Requirements Specification
- **FR:** Functional Requirement
- **NFR:** Non-Functional Requirement
- **FYP:** Final Year Project
- **HTTPS:** Hypertext Transfer Protocol Secure
- **UI:** User Interface

### 7.2 References

This document follows software engineering best practices and academic standards for requirements specification as outlined in IEEE Standard 830-1998 for Software Requirements Specifications.

---

**End of Software Requirements Specification Document**
