# SOFTWARE DESIGN DOCUMENT (SDD)

## CyberGuard: Mobile Cybersecurity Awareness Training System

---

### Document Information
**Project Title:** CyberGuard  
**Document Type:** Software Design Document  
**Version:** 1.0  
**Date:** February 2026  
**Prepared By:** Aiman Jun  

---

## 1. SYSTEM OVERVIEW

### 1.1 Introduction

This Software Design Document (SDD) translates the functional and non-functional requirements specified in the Software Requirements Specification (SRS) into a comprehensive technical design for the CyberGuard system. The document describes the system architecture, module design, database structure, and interface specifications necessary to implement the cybersecurity awareness training platform.

The design presented in this document provides:
- A clear architectural framework for system implementation
- Detailed module specifications aligned with functional requirements
- Database schema design to support data persistence and retrieval
- Interface design guidelines to ensure usability and consistency
- Traceability from requirements to design components

### 1.2 Design Objectives

The CyberGuard system design aims to achieve the following objectives:

1. **Modularity:** Create well-defined, independent modules that can be developed, tested, and maintained separately
2. **Scalability:** Design a system capable of accommodating growing numbers of users and content
3. **Usability:** Provide an intuitive and accessible user interface for users with varying technical skills
4. **Security:** Implement secure authentication, authorization, and data protection mechanisms
5. **Maintainability:** Follow design principles that facilitate future enhancements and bug fixes
6. **Performance:** Ensure responsive system behavior under typical usage conditions

---

## 2. SYSTEM ARCHITECTURE

### 2.1 Architectural Overview

CyberGuard adopts a **three-tier architecture** consisting of the presentation layer, application logic layer, and data layer. This architectural pattern promotes separation of concerns, enhances maintainability, and supports scalability.

```
┌─────────────────────────────────────────┐
│   PRESENTATION LAYER (Mobile UI)        │
│  - User Interface (Flutter Mobile)      │
│  - User Screens                         │
│  - Admin Screens                        │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│    APPLICATION LOGIC LAYER              │
│  - Authentication Service               │
│  - User Management Module               │
│  - Learning Content Module              │
│  - Quiz & Assessment Module             │
│  - Performance Analytics Module         │
└─────────────┬───────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────┐
│         DATA LAYER                      │
│  - Database (Supabase/PostgreSQL)       │
│  - User Data                            │
│  - Learning Content                     │
│  - Quiz Data                            │
│  - Performance Records                  │
└─────────────────────────────────────────┘
```

### 2.2 Layer Descriptions

#### 2.2.1 Presentation Layer

The presentation layer provides the mobile user interface through which users and administrators interact with the system. Implemented using Flutter for mobile platforms (Android/iOS), this layer is responsible for:
- Rendering visual components and navigation optimized for mobile devices
- Capturing user input through touch interactions
- Displaying data retrieved from the application layer
- Providing responsive design for various mobile screen sizes and orientations

**Key Components:**
- Login and registration screens
- User dashboard and navigation
- Learning module viewer
- Simulation interface
- Quiz interface optimized for mobile interaction
- Admin dashboard and management screens

#### 2.2.2 Application Logic Layer

The application logic layer contains the business logic and processing components that implement the system's functional requirements. This layer:
- Processes user requests and validates input
- Implements authentication and authorization logic
- Manages learning content delivery
- Evaluates quiz responses using rule-based algorithms
- Generates performance analytics and reports
- Orchestrates data flow between presentation and data layers

**Key Modules:**
- Authentication Service
- User Management Module
- Learning Content Module
- Quiz and Assessment Module
- Performance Analytics Module
- Simulation Module

#### 2.2.3 Data Layer

The data layer manages data persistence and retrieval. Implemented using Supabase (PostgreSQL database), this layer:
- Stores user account information and authentication credentials
- Maintains learning content, modules, and materials
- Persists quiz questions, answers, and results
- Records user progress and performance metrics
- Ensures data integrity and consistency

### 2.3 Component Interaction Flow

**User Learning Flow:**
1. User authenticates through Presentation Layer
2. Authentication Service validates credentials against Data Layer
3. User dashboard retrieves available modules from Learning Content Module
4. User selects module, content is fetched from Data Layer and displayed
5. User completes quiz, responses sent to Quiz Module for evaluation
6. Results are calculated, stored in Data Layer, and displayed to user

**Admin Management Flow:**
1. Administrator authenticates with elevated privileges
2. Admin dashboard loads system statistics from Data Layer
3. Administrator creates/updates content through Content Management Module
4. Changes are validated and persisted to Data Layer
5. Administrator views analytics retrieved from Performance Analytics Module

---

## 3. MODULE DESIGN

### 3.1 Authentication Module

**Purpose:** Manages user authentication, registration, and session management.

**Functional Requirements Addressed:** FR-01 (User Registration), FR-02 (User Login)

**Components:**
- **Registration Handler:** Validates registration data, checks email uniqueness, creates user account
- **Login Handler:** Verifies credentials, establishes user session, manages logout
- **Password Manager:** Enforces password strength requirements, handles password hashing
- **Session Manager:** Maintains user session state, implements session timeout

**Input:**
- Registration: username, email, password, user role
- Login: email, password

**Output:**
- Success/failure status
- User session token
- Error messages for validation failures

**Processing Logic:**
1. Receive user credentials
2. Validate input format and completeness
3. For registration: check email uniqueness, hash password, create user record
4. For login: verify credentials against stored data, generate session token
5. Return authentication status and session information

### 3.2 User Management Module

**Purpose:** Manages user accounts, profiles, and access control.

**Functional Requirements Addressed:** FR-11 (User Management), FR-07 (View Personal Progress)

**Components:**
- **User Profile Manager:** Handles user profile information and updates
- **Role Manager:** Manages user roles (general user vs. administrator)
- **Account Manager:** Provides account administration capabilities for administrators

**Input:**
- User profile data
- Role assignment information
- User query parameters

**Output:**
- User profile information
- List of registered users (for administrators)
- User activity data

### 3.3 Learning Content Module

**Purpose:** Delivers cybersecurity awareness learning materials to users.

**Functional Requirements Addressed:** FR-03 (Access Learning Modules), FR-08 (Manage Learning Content)

**Components:**
- **Content Repository:** Stores and organizes learning materials
- **Module Viewer:** Presents learning content to users
- **Content Manager:** Enables administrators to create, update, and delete content
- **Progress Tracker:** Records user progress through learning modules

**Input:**
- Module selection by user
- Content creation/update requests from administrators
- Progress tracking data

**Output:**
- Structured learning content for display
- Module completion status
- List of available modules

**Processing Logic:**
1. User selects a learning module from dashboard
2. System retrieves module content from database
3. Content is formatted and displayed in the module viewer
4. User interactions (e.g., page navigation) are tracked
5. Module completion status is updated in the database

**Administrator Functions:**
1. Administrator accesses content management interface
2. Creates new module or selects existing module to edit
3. Updates module title, description, and content
4. Saves changes to database
5. Updated content becomes available to users

### 3.4 Simulation Module

**Purpose:** Provides interactive simulated cybersecurity scenarios.

**Functional Requirements Addressed:** FR-04 (Simulated Cybersecurity Scenarios)

**Components:**
- **Scenario Engine:** Manages scenario presentation and user interaction
- **Response Evaluator:** Evaluates user responses using rule-based logic
- **Feedback Generator:** Provides immediate feedback on user decisions

**Input:**
- User selections and responses during scenario interaction

**Output:**
- Interactive scenario interface
- Evaluation results
- Educational feedback

**Scenario Examples:**
- Phishing email identification
- Password security decision-making
- Social engineering awareness
- Safe browsing practices

### 3.5 Quiz and Assessment Module

**Purpose:** Delivers quizzes and evaluates user understanding.

**Functional Requirements Addressed:** FR-05 (Quiz Participation), FR-06 (Performance Feedback), FR-09 (Manage Quiz Questions)

**Components:**
- **Quiz Engine:** Presents quiz questions to users
- **Answer Evaluator:** Compares user answers against correct answers using rule-based matching
- **Score Calculator:** Computes quiz scores based on correct responses
- **Feedback Generator:** Provides detailed feedback with explanations
- **Question Manager:** Allows administrators to create and manage quiz questions

**Input:**
- User quiz responses
- Quiz question data from administrators

**Output:**
- Quiz questions and answer options
- Quiz scores and results
- Detailed feedback with correct answers and explanations

**Processing Logic:**
1. System retrieves quiz questions associated with completed module
2. Questions are presented to user one at a time or collectively
3. User submits answers
4. System compares submitted answers with stored correct answers
5. Score is calculated as (correct answers / total questions) × 100
6. Results and feedback are displayed to user and stored in database

**Rule-Based Evaluation:**
- Multiple choice: Exact match comparison
- True/false: Boolean comparison
- Scoring: Simple arithmetic calculation based on correct responses

### 3.6 Performance Analytics Module

**Purpose:** Tracks and reports user performance metrics.

**Functional Requirements Addressed:** FR-07 (View Personal Progress), FR-10 (View User Performance Analytics)

**Components:**
- **Progress Tracker:** Monitors user learning progress and module completion
- **Analytics Engine:** Aggregates and analyzes performance data
- **Report Generator:** Creates performance reports for users and administrators
- **Visualization Component:** Presents data through charts and graphs

**Input:**
- User progress data
- Quiz results
- Module completion records

**Output:**
- Individual user progress dashboard
- Administrator analytics dashboard displaying:
  - Overall user engagement statistics
  - Average quiz scores
  - Module completion rates
  - Individual user performance summaries

**Metrics Tracked:**
- Total modules completed
- Total quizzes attempted
- Average quiz scores
- Time spent on learning activities
- Weakest and strongest topic areas

---

## 4. DATABASE DESIGN

### 4.1 Database Overview

The CyberGuard system utilizes a relational database (PostgreSQL via Supabase) to store user data, learning content, quiz information, and performance records. The database schema is designed to ensure data integrity, support efficient queries, and facilitate system scalability.

### 4.2 Entity Relationship Description

The database consists of the following primary entities:

1. **Users** – Stores user account information
2. **Modules** – Contains learning module metadata
3. **Content** – Stores learning content associated with modules
4. **Quizzes** – Stores quiz metadata linked to modules
5. **Questions** – Contains individual quiz questions
6. **Answers** – Stores answer options for each question
7. **UserProgress** – Tracks user progress through modules
8. **QuizResults** – Records user quiz attempts and scores
9. **Simulations** – Stores simulation scenario data

### 4.3 Table Specifications

#### 4.3.1 Users Table

**Purpose:** Stores user authentication and profile information.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| user_id | UUID | PRIMARY KEY | Unique user identifier |
| email | VARCHAR(255) | UNIQUE, NOT NULL | User email address |
| password_hash | VARCHAR(255) | NOT NULL | Hashed password |
| username | VARCHAR(100) | NOT NULL | User display name |
| role | ENUM | NOT NULL | User role (user, admin) |
| created_at | TIMESTAMP | DEFAULT NOW() | Account creation date |
| last_login | TIMESTAMP | | Last login timestamp |

#### 4.3.2 Modules Table

**Purpose:** Stores learning module metadata.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| module_id | UUID | PRIMARY KEY | Unique module identifier |
| title | VARCHAR(255) | NOT NULL | Module title |
| description | TEXT | | Module description |
| content | TEXT | | Learning content |
| order_index | INTEGER | | Display order |
| created_by | UUID | FOREIGN KEY → Users | Creator (admin) |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation date |
| updated_at | TIMESTAMP | | Last update date |

#### 4.3.3 Quizzes Table

**Purpose:** Stores quiz metadata associated with modules.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| quiz_id | UUID | PRIMARY KEY | Unique quiz identifier |
| module_id | UUID | FOREIGN KEY → Modules | Associated module |
| title | VARCHAR(255) | NOT NULL | Quiz title |
| description | TEXT | | Quiz description |
| passing_score | INTEGER | DEFAULT 70 | Minimum passing score |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation date |

#### 4.3.4 Questions Table

**Purpose:** Stores individual quiz questions.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| question_id | UUID | PRIMARY KEY | Unique question identifier |
| quiz_id | UUID | FOREIGN KEY → Quizzes | Associated quiz |
| question_text | TEXT | NOT NULL | Question content |
| question_type | ENUM | NOT NULL | Type (multiple_choice, true_false) |
| correct_answer | TEXT | NOT NULL | Correct answer |
| explanation | TEXT | | Answer explanation |
| order_index | INTEGER | | Question order |

#### 4.3.5 UserProgress Table

**Purpose:** Tracks user progress through learning modules.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| progress_id | UUID | PRIMARY KEY | Unique progress record |
| user_id | UUID | FOREIGN KEY → Users | User identifier |
| module_id | UUID | FOREIGN KEY → Modules | Module identifier |
| status | ENUM | NOT NULL | Status (not_started, in_progress, completed) |
| started_at | TIMESTAMP | | Start timestamp |
| completed_at | TIMESTAMP | | Completion timestamp |

#### 4.3.6 QuizResults Table

**Purpose:** Records user quiz attempts and scores.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| result_id | UUID | PRIMARY KEY | Unique result identifier |
| user_id | UUID | FOREIGN KEY → Users | User identifier |
| quiz_id | UUID | FOREIGN KEY → Quizzes | Quiz identifier |
| score | INTEGER | NOT NULL | Score achieved (0-100) |
| total_questions | INTEGER | NOT NULL | Total questions |
| correct_answers | INTEGER | NOT NULL | Number correct |
| attempt_date | TIMESTAMP | DEFAULT NOW() | Attempt timestamp |

#### 4.3.7 Simulations Table

**Purpose:** Stores simulation scenario data.

| Column Name | Data Type | Constraints | Description |
|-------------|-----------|-------------|-------------|
| simulation_id | UUID | PRIMARY KEY | Unique simulation identifier |
| title | VARCHAR(255) | NOT NULL | Simulation title |
| description | TEXT | | Simulation description |
| scenario_data | JSON | | Simulation configuration |
| category | VARCHAR(100) | | Simulation category |
| created_at | TIMESTAMP | DEFAULT NOW() | Creation date |

### 4.4 Database Relationships

- **Users → UserProgress:** One-to-Many (a user can have progress in multiple modules)
- **Modules → UserProgress:** One-to-Many (a module can be accessed by multiple users)
- **Users → QuizResults:** One-to-Many (a user can have multiple quiz attempts)
- **Quizzes → QuizResults:** One-to-Many (a quiz can be attempted by multiple users)
- **Modules → Quizzes:** One-to-One or One-to-Many (a module can have one or more quizzes)
- **Quizzes → Questions:** One-to-Many (a quiz contains multiple questions)
- **Users (Admin) → Modules:** One-to-Many (an admin can create multiple modules)

---

## 5. INTERFACE DESIGN

### 5.1 User Interface Design Principles

The CyberGuard user interface follows these design principles:

1. **Simplicity:** Clean, uncluttered layouts with clear visual hierarchy
2. **Consistency:** Uniform design patterns across all screens
3. **Responsiveness:** Adaptive layouts for desktop and mobile devices
4. **Accessibility:** Readable fonts, sufficient color contrast, intuitive navigation
5. **Feedback:** Clear indication of system state and user actions

### 5.2 User Interface Screens

#### 5.2.1 Login and Registration Pages

**Purpose:** Authenticate existing users and enable new user registration.

**Components:**
- **Login Form:**
  - Email input field
  - Password input field
  - "Login" button
  - "Forgot Password" link
  - "Create Account" link
  
- **Registration Form:**
  - Username input field
  - Email input field
  - Password input field (with strength indicator)
  - Confirm password field
  - "Register" button
  - "Back to Login" link

**Layout:** Centered card design with branding elements and background image.

#### 5.2.2 User Dashboard

**Purpose:** Provide overview of learning progress and access to modules.

**Components:**
- Top navigation bar with user profile and settings
- Welcome message with username
- Progress summary cards (modules completed, quizzes taken, average score)
- Scrollable list/grid of available learning modules with:
  - Module title
  - Brief description
  - Completion status icon
  - "Start" or "Continue" button
- Quick access to recent activities

**Layout:** Mobile-optimized scrollable screen with card-based design for modules.

#### 5.2.3 Learning Module Page

**Purpose:** Display learning content and materials to users.

**Components:**
- Module title and description at the top
- Scrollable content area displaying text, images, and multimedia
- Bottom navigation controls (previous/next page or section)
- Progress indicator showing position within module
- "Mark as Complete" button
- "Take Quiz" button (appears after module completion)

**Layout:** Full-screen scrollable content with fixed bottom navigation bar.

#### 5.2.4 Simulation Interface

**Purpose:** Present interactive cybersecurity scenarios.

**Components:**
- Scenario description and context
- Interactive elements (e.g., mobile email interface for phishing simulation)
- Decision options or actions presented as buttons or selectable items
- Immediate feedback display
- Explanation and educational content
- "Continue" or "Next Scenario" button

**Layout:** Immersive full-screen interface mimicking real-world mobile contexts (e.g., mobile email client interface).

#### 5.2.5 Quiz Page

**Purpose:** Present quiz questions and capture user responses.

**Components:**
- Quiz title and instructions
- Question display area
- Answer options with touch-friendly buttons (radio buttons for multiple choice, toggle for true/false)
- "Previous" and "Next" buttons for navigation
- "Submit Quiz" button
- Progress indicator (e.g., "Question 3 of 10")

**Layout:** Single-question view optimized for mobile screens with bottom navigation controls.

#### 5.2.6 Quiz Results Page

**Purpose:** Display quiz performance and feedback.

**Components:**
- Overall score display (percentage and grade) at the top
- Summary statistics (correct/incorrect answers)
- Scrollable detailed feedback section showing:
  - Each question
  - User's answer
  - Correct answer (if different)
  - Explanation
- "Retake Quiz" button (if allowed)
- "Return to Dashboard" button

**Layout:** Vertical scrollable mobile layout with expandable accordion sections for each question.

#### 5.2.7 Admin Dashboard

**Purpose:** Provide administrators with system overview and management tools.

**Components:**
- Bottom or drawer navigation menu with management sections:
  - Content Management
  - Quiz Management
  - User Management
  - Analytics
- Statistics overview cards:
  - Total registered users
  - Total modules
  - Total quizzes
  - Average user performance
- Quick action buttons
- Recent activity feed

**Layout:** Mobile dashboard with scrollable cards in vertical layout and drawer/tab navigation.

#### 5.2.8 Content Management Interface

**Purpose:** Enable administrators to create and edit learning modules.

**Components:**
- Searchable module list
- "Create New Module" floating action button
- Module editor screen with:
  - Title input field
  - Description textarea
  - Rich text editor for content optimized for mobile
  - Image/media upload capability
  - Order/sequence settings
- "Save" and "Publish" buttons
- "Delete Module" button with confirmation dialog

**Layout:** Full-screen editor with scrollable content and fixed action buttons at bottom.

#### 5.2.9 Quiz Management Interface

**Purpose:** Enable administrators to create and edit quiz questions.

**Components:**
- Quiz selector dropdown at the top
- "Create New Quiz" floating action button
- Scrollable question list for selected quiz
- Question editor screen with:
  - Question text input
  - Question type selector
  - Answer options editor
  - Correct answer indicator
  - Explanation textarea
- "Add Question" button
- "Save" and "Delete" buttons

**Layout:** Mobile-optimized form with accordion-style collapsible question entries.

#### 5.2.10 Analytics Dashboard

**Purpose:** Display user performance analytics to administrators.

**Components:**
- Overall statistics summary at the top
- Scrollable charts and graphs:
  - User engagement over time
  - Module completion rates
  - Average quiz scores by module
- User performance table with horizontal scrolling:
  - Username
  - Modules completed
  - Average score
  - Last activity date
- Filter options and export functionality

**Layout:** Vertical scrollable layout with charts and horizontally scrollable data tables optimized for mobile viewing.

---

## 6. REQUIREMENT-TO-DESIGN MAPPING

This section provides traceability from functional requirements to design components.

### 6.1 User Module Requirements Mapping

| Requirement ID | Requirement Name | Design Module | Interface Component |
|----------------|------------------|---------------|---------------------|
| FR-01 | User Registration | Authentication Module | Registration Page |
| FR-02 | User Login | Authentication Module | Login Page |
| FR-03 | Access Learning Modules | Learning Content Module | User Dashboard, Learning Module Page |
| FR-04 | Simulated Scenarios | Simulation Module | Simulation Interface |
| FR-05 | Quiz Participation | Quiz and Assessment Module | Quiz Page |
| FR-06 | Performance Feedback | Quiz and Assessment Module, Performance Analytics Module | Quiz Results Page |
| FR-07 | View Personal Progress | Performance Analytics Module | User Dashboard |

### 6.2 Administrator Module Requirements Mapping

| Requirement ID | Requirement Name | Design Module | Interface Component |
|----------------|------------------|---------------|---------------------|
| FR-08 | Manage Learning Content | Learning Content Module | Content Management Interface |
| FR-09 | Manage Quiz Questions | Quiz and Assessment Module | Quiz Management Interface |
| FR-10 | View User Performance Analytics | Performance Analytics Module | Analytics Dashboard |
| FR-11 | User Management | User Management Module | Admin Dashboard |

### 6.3 Database Mapping

| Requirement Category | Database Tables |
|---------------------|-----------------|
| User Authentication & Management | Users, UserProgress |
| Learning Content | Modules, Content |
| Quizzes & Assessment | Quizzes, Questions, Answers, QuizResults |
| Simulations | Simulations |

---

## 7. IMPLEMENTATION CONSIDERATIONS

### 7.1 Technology Stack

**Frontend:**
- **Framework:** Flutter for Mobile (Android/iOS)
- **State Management:** Provider or Riverpod
- **UI Components:** Material Design 3 or custom mobile components
- **Navigation:** Flutter Navigator 2.0 or go_router

**Backend:**
- **Database:** PostgreSQL (via Supabase)
- **Authentication:** Supabase Auth
- **API:** RESTful API using Supabase client libraries

**Deployment:**
- **Mobile Distribution:** Google Play Store (Android), Apple App Store (iOS)
- **Backend Hosting:** Supabase cloud platform

### 7.2 Security Considerations

1. **Authentication:**
   - Implement secure password hashing (bcrypt or similar)
   - Use secure session tokens
   - Implement token expiration and refresh mechanisms

2. **Authorization:**
   - Enforce role-based access control
   - Validate permissions on server side for all administrative actions

3. **Data Protection:**
   - Use HTTPS for all communications
   - Sanitize user input to prevent SQL injection
   - Implement CORS policies appropriately

4. **Privacy:**
   - Store minimal personal information
   - Comply with data protection regulations
   - Provide user data deletion capabilities

### 7.3 Performance Optimization

1. **Database Queries:**
   - Use indexing on frequently queried columns (e.g., user_id, module_id)
   - Optimize queries to minimize database round trips

2. **Content Delivery:**
   - Implement local caching for static content on mobile devices
   - Use pagination for large data sets (e.g., analytics tables)
   - Optimize image assets for mobile screens

3. **Mobile App Optimization:**
   - Minimize app size and asset sizes
   - Implement lazy loading for modules and content
   - Use efficient state management to reduce unnecessary rebuilds
   - Optimize for battery consumption and network efficiency

---

## 8. TESTING STRATEGY

### 8.1 Unit Testing

Test individual modules and components in isolation:
- Authentication functions (registration, login, password validation)
- Quiz evaluation logic
- Score calculation algorithms
- Data validation functions

### 8.2 Integration Testing

Test interactions between modules:
- User registration and database storage
- Module completion and progress tracking
- Quiz submission and result storage
- Admin content creation and user access

### 8.3 System Testing

Test complete user workflows:
- End-to-end user registration, learning, and quiz process
- Admin content management and publication workflow
- Multi-user access and concurrent operations

### 8.4 User Acceptance Testing

Conduct testing with target users:
- Usability evaluation with students
- Administrator feedback on management interfaces
- Assessment of learning effectiveness

---

## 9. APPENDICES

### 9.1 Glossary

- **SDD:** Software Design Document
- **UUID:** Universally Unique Identifier
- **ENUM:** Enumeration data type
- **JSON:** JavaScript Object Notation
- **REST:** Representational State Transfer
- **CORS:** Cross-Origin Resource Sharing

### 9.2 References

1. Software Requirements Specification (SRS) for CyberGuard
2. Flutter Documentation: https://flutter.dev/docs
3. Supabase Documentation: https://supabase.com/docs
4. IEEE Standard 1016-2009 for Software Design Descriptions

---

**End of Software Design Document**
