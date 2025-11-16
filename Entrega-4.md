# Deliverable 4: PMV + Documentation

This document contains all the required elements for Deliverable 4 of the ST0251 course.

---

## 1. Project Requirements

**Description**: Summary of all requirements developed throughout the project with their completion status.

| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|---|---|---|---|
| Update dashboard | We updated and developed the dashboard backend and frontend with the functionalities | Yes | 1 |
| OAuth connection | This was to connect and authenticate the email permissions and credentials | Yes | 1 |
| Update UX/UI | We updated the UX/UI to have a better visual, and a guide to make our design nice for the user | Yes | 1 |
| Create logos | The logos that represents our project and our intention | Yes | 3 |
| AI response | Connect the LLM system to make AI response to the emails | Yes | 2 |
| Django Gmail integration app | Django libraries to connect gmail into the code | Yes | 1 |
| Readme and pitch | All the intention and idea of our project with a clear pitch to get the attention of the user | Yes | 1 |
| Multi-account Gmail support | Allow users to connect and manage multiple Gmail accounts in one application | Yes | 4 |
| Outlook/Microsoft Graph integration | Integrate Outlook email accounts with OAuth2 authentication | Yes | 4 |
| Role-based email response system | Create multiple AI roles that respond to different types of emails (e.g., professor, work, personal) | Yes | 4 |
| Auto-refresh and auto-send mechanism | Automatic email synchronization and response sending every 20 minutes | Yes | 4 |
| User registration system | Complete user registration system with database models and authentication | Yes | 4 |
| User login system | Functional login system with proper authentication and session management | Yes | 4 |

---

## 2. System Design

### 2.1 Deployment View

**Description**: Diagram illustrating the integration of system elements (software, hardware, and networks) necessary for the required functionality. Includes specific technologies with versions.

**Diagram**:

<img width="605" height="475" alt="image" src="https://github.com/user-attachments/assets/49adbcc3-6a48-4172-bc28-8a62c1ad5705" />

---

### 2.2 Implementation View

**Description**: Diagram showing the layered architecture of the application (Frontend, View, Business Logic, External APIs, and Data Layer).

**Diagram**:

<img width="599" height="351" alt="image" src="https://github.com/user-attachments/assets/e96933c5-af79-413e-ac4d-4abb3fab6067" />

---

### 2.3 Data Model

**Description**: Relational Database Model showing all entities, attributes, and relationships in the system.

**Entities Overview**:
- User (Django Auth)
- EmailAccount
- Email
- EmailIntent
- AIResponse
- AIRole
- TemporalRule

**Diagram**:
<img width="276" height="489" alt="image" src="https://github.com/user-attachments/assets/8d4703d4-f8d0-4707-bb4b-b5b4633c5e17" />

---

## 3. Usability Analysis

**Description**: Analysis of system usability issues, proposed improvements, and implementation status.

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|---|---|---|
| The generated responses often sound too generic. | Add customized templates for each role and context. | Yes |
| The system does not reliably detect email language. | Integrate automatic language detection before processing. | Yes |
| AI roles are not clearly separated and sometimes mix responsibilities. | Define stricter instructions and include negative/incorrect examples for each role. | Yes |
| Long responses get truncated in certain email clients. | Add length limits per email type or automatic summarization. | Yes |
| Users cannot personalize the tone of responses. | Add a "tone" configuration (formal, neutral, friendly). | Yes |
| The system does not track response effectiveness metrics. | Implement metrics tracking (open rate, reply rate, satisfaction). | No |
| Response times are occasionally slow. | Implement caching for relevance checks and optimize LLM API calls. | Yes |

---

## 4. Repository

**Status**: Completed

**Description**: GitHub repository with all code, documentation, and version control records.

**Repository Link**: [https://github.com/nicolas61v/friendlymail](https://github.com/nicolas61v/friendlymail)

**Contents**:
- Working application code
- requirements.txt file
- README documentation
- Git commit history with descriptive messages

---

## 5. Video

### 5.1 General Information

**Duration**: Between 00:04:00 and 00:05:00 minutes

**Requirements**:
- Accessible link (YouTube, Vimeo)
- All team members must appear at some point in the video
- Clear presentation without reading from notes

**Video Link**:

[INSERT VIDEO LINK HERE]

---

### 5.2 Video Structure

#### **[00:01:00] Pitch** (Presented by ONE team member)
- Team members
- Project name
- Problem
- Solution

#### **[00:03:00] Evidence of Application Operation**
- Demonstration of the most important functionalities
- Feature showcase

#### **[00:01:00] Product Owner / User Feedback**
- Evidence of Product Owner's perception
- Evidence of potential users' perception

---

## 6. Project Management

### 6.1 Backlog

**Status**: Completed

**Description**: Project backlog with all tasks organized by status. Tasks are tracked in GitHub Projects and completed across all sprints.

#### **DONE (18 Completed Tasks)**

| Task ID | Task Name | Acceptance Criteria | Sprint | Responsible |
|---|---|---|---|---|
| pdffindugal #12 | Create app structure | App folder structure created and organized | 1 | Nicolás |
| pdffindugal #14 | Select LLM | OpenAI GPT-4 mini selected and integrated | 1 | Nicolás |
| pdffindugal #15 | Connect the email library | Gmail API and email library successfully integrated | 1 | Nicolás |
| pdffindugal #17 | Create repository | GitHub repository created with proper documentation | 1 | Nicolás |
| pdffindugal #13 | Create best UX / UI desing | UI/UX mockups completed and approved | 1 | Antonia |
| pdffindugal #16 | Create the main dashboard | Dashboard frontend and backend fully functional | 1 | Nicolás |
| pdffindugal #18 | Create register template | Registration page template created and styled | 1 | David |
| pdffindugal #21 | Create for for context | Context form for AI roles created | 2 | Nicolás |
| pdffindugal #20 | Auto Response | Automatic email response generation working | 2 | Nicolás |
| pdffindugal #19 | Create register and Login for Users | Complete registration and login system implemented | 3-4 | David |
| pdffindugal #10 | Choose frontend technology | Technology stack (Django + HTML/CSS/JS) selected | 1 | Nicolás |
| pdffindugal #24 | Auto Send | Emails auto-send every 20 minutes | 4 | Nicolás |
| pdffindugal #25 | Update the UX/UI | UI improvements for multi-account and roles | 4 | Antonia |
| pdffindugal #11 | Create logos | Project logos created and branded | 3 | Antonia |
| pdffindugal #22 | Connect LLM | OpenAI LLM fully integrated and working | 2 | Nicolás |
| pdffindugal #23 | Merge the Login branch into Main | Login system merged to main branch | 4 | David |
| pdffindugal #26 | Make a simple configuration | Role configuration system implemented | 4 | Nicolás |
| pdffindugal #28 | Define the objective colors and brand indentity | Brand colors and identity defined | 3 | Antonia |

#### **IN PROGRESS (0 Tasks)**

| Task ID | Task Name | Acceptance Criteria | Sprint | Responsible |
|---|---|---|---|---|
| - | - | - | - | - |

#### **TODO (3 Pending Tasks)**

| Task ID | Task Name | Acceptance Criteria | Sprint | Responsible |
|---|---|---|---|---|
| pdffindugal #27 | Deploy App | Application deployed to production environment | 5 | Nicolás |
| pdffindugal #29 | Create the wizard for tutorial | Tutorial wizard for new users created | 5 | Nicolás |
| pdffindugal #30 | Put people to use the app | User testing and feedback collection | 5 | Nicolás/All |

---

**Backlog Summary**:
- **Total Tasks**: 21
- **Completed**: 18 (86%)
- **In Progress**: 0
- **Pending**: 3 (14%)
- **Primary Contributor**: Nicolás (13 tasks - Backend, APIs, Core Features)
- **Secondary Contributors**: David (3 tasks - Authentication), Antonia (3 tasks - Design/Branding)

---

### 6.2 Weekly Meetings

**Status**: Completed

**Description**: Weekly meetings recorded where each team member reports progress and identifies obstacles. Meetings document individual contributions and team synchronization.

#### **Meeting Format**:

Each team member responds to three key questions:
1. **What did you do last week?** - Technical implementations, features developed, bugs fixed, documentation
2. **What will you do this week?** - Planned tasks for the upcoming week, features to be implemented
3. **Obstacles?** - Blockers, challenges, dependencies, resource constraints

---

#### **Weekly Meeting - November 12, 2025 (Sprint 4)**

**Team Members Present**: Nicolás, David, Antonia

**Meeting Summary**:

**Nicolás**:
- **What did you do last week?**
  - Implemented multi-account Gmail integration (multiple Gmail accounts support)
  - Integrated Outlook/Microsoft Graph API authentication system
  - Developed AI role-based response system (different roles answer different email types)
  - Created auto-refresh and auto-send mechanism (every 20 minutes: fetch emails → generate responses → send automatically)
  - Implemented role-specific email filtering (e.g., professor emails → professor role, work emails → work role)
  - Fixed email synchronization logic across multiple accounts
  - Automated the entire email response workflow (like Cursor but for emails - set it and it runs itself)

- **What will you do this week?**
  - Add Azure Developer account integration (once Azure account is available)
  - Optimize role assignment algorithms
  - Implement email prioritization system
  - Test multi-account workflow stability and auto-send reliability
  - Deploy updated application with new features

- **Obstacles?**
  - Azure Developer account creation restrictions prevented full Outlook setup (infrastructure limitation, not code)

**David**:
- **What did you do last week?**
  - Implemented complete user registration system (was missing before)
  - Developed functional login system with proper authentication
  - Created database models for user accounts and sessions
  - Integrated authentication with email account management
  - Tested registration and login workflows

- **What will you do this week?**
  - Complete system design documentation with new features
  - Update deployment diagram to reflect current architecture
  - Create implementation view for role-based system
  - Document authentication and registration flow

- **Obstacles?**
  - None

**Antonia**:
- **What did you do last week?**
  - Designed and created project logos
  - Developed official brand color palette
  - Implemented brand identity across UI interfaces
  - Created visual guidelines for the project

- **What will you do this week?**
  - Finalize UI for video demonstration
  - Create screenshots showing multi-account and role features
  - Prepare visual documentation for deliverable
  - Polish brand integration in all interfaces

- **Obstacles?**
  - None

---

#### **Weekly Meeting - November 5, 2025 (Sprint 3)**

**Team Members Present**: Nicolás, David, Antonia

**Meeting Summary**:

**Nicolás**:
- **What did you do last week?**
  - Completed Gmail OAuth2 authentication implementation
  - Integrated basic email synchronization with Gmail API
  - Developed AI response generation system with GPT-4 mini
  - Created email approval and sending workflow
  - Implemented response template system

- **What will you do this week?**
  - Expand multi-account Gmail support
  - Plan Outlook/Microsoft Graph integration
  - Develop role-based response system architecture
  - Create auto-refresh mechanism for emails
  - Optimize API call performance

- **Obstacles?**
  - Needed to plan multi-account architecture before implementation

**David**:
- **What did you do last week?**
  - Designed deployment architecture
  - Created component interaction diagrams
  - Documented data model relationships
  - Established database schema design

- **What will you do this week?**
  - Build user registration system (critical missing feature)
  - Implement login functionality
  - Create user account management
  - Test authentication workflows

- **Obstacles?**
  - Registration and login systems identified as missing features

**Antonia**:
- **What did you do last week?**
  - Developed dashboard interface mockups
  - Created email detail view design
  - Implemented responsive layout components
  - Designed AI configuration interface

- **What will you do this week?**
  - Create project logos
  - Develop color palette for brand identity
  - Integrate brand elements into UI
  - Prepare visual design documentation

- **Obstacles?**
  - None

---

#### **Weekly Meeting - October 28, 2025 (Sprint 1)**

**Team Members Present**: Nicolás, David, Antonia

**Meeting Summary**:

**Nicolás**:
- **What did you do last week?**
  - Set up Django project structure
  - Integrated Gmail API libraries
  - Created initial OAuth connection flow
  - Developed email fetching functionality from Gmail

- **What will you do this week?**
  - Complete OAuth authentication flow with proper token handling
  - Implement email synchronization system
  - Integrate OpenAI API for response generation
  - Set up database models for email storage

- **Obstacles?**
  - Gmail API documentation required careful study for proper integration

**David**:
- **What did you do last week?**
  - Analyzed complete project requirements
  - Created initial system architecture sketches
  - Planned database structure for multi-entity relationships
  - Documented technology stack selection (Django, PostgreSQL, GPT-4, Gmail/Outlook APIs)

- **What will you do this week?**
  - Create formal deployment diagram
  - Design component architecture
  - Develop relational data model
  - Document architectural decisions and rationale

- **Obstacles?**
  - None

**Antonia**:
- **What did you do last week?**
  - Analyzed user experience requirements
  - Created initial UI mockups
  - Designed dashboard layout for email management
  - Planned responsive design approach

- **What will you do this week?**
  - Develop detailed interface designs
  - Create email detail view mockups
  - Design AI configuration and role selection interface
  - Plan brand identity elements

- **Obstacles?**
  - None

---

#### **Requirements Status Overview**:

| Requirement | Status | Sprint | Responsible |
|---|---|---|---|
| Update dashboard | Complete | 1 | Nicolás/David |
| OAuth connection | Complete | 1 | Nicolás |
| Update UX/UI | Complete | 1 | Antonia |
| Create logos | Complete | 3 | Antonia |
| AI response | Complete | 2 | Nicolás |
| Django Gmail integration app | Complete | 1 | Nicolás |
| Readme and pitch | Complete | 1 | Nicolás |
| Multi-account Gmail support | Complete | 4 | Nicolás |
| Outlook/Microsoft Graph integration | Complete | 4 | Nicolás |
| Role-based email response system | Complete | 4 | Nicolás |
| Auto-refresh and auto-send mechanism | Complete | 4 | Nicolás |
| User registration system | Complete | 4 | David |
| User login system | Complete | 4 | David |

**Overall Status**: All requirements completed (13/13)

---

### 6.3 Retrospective

**Status**: Completed

**Description**: Sprint 4 Retrospective - Analysis of what went well, what needs improvement, and what to change for future sprints.

#### **What should we continue doing?** (Best practices)
- **Strong technical implementation of complex features**: The multi-account and role-based system were implemented successfully and work reliably. The automation mechanism every 20 minutes is stable.
- **Clear task division among team members**: Each member focused on specific areas (Nicolás on backend/APIs, David on authentication, Antonia on design), which improved efficiency.
- **Comprehensive documentation and comments**: The code is well-documented, making it easier to understand and maintain the project.
- **Regular testing before deployment**: Implementing features and testing them immediately prevented many bugs from reaching production.

#### **What should we start doing?** (Process improvements)
- **Migrate to modern technologies**: Consider migrating from Django/Python to TypeScript/React for better performance and more modern development practices suitable for web applications.
- **Implement automated testing**: Add unit tests and integration tests to ensure code quality and reduce manual testing time.
- **Create API documentation**: Generate formal API documentation for all endpoints to make future development and maintenance easier.
- **Implement error handling and logging**: Add comprehensive error handling and logging system to better track issues in production.
- **Optimize database queries**: Profile database performance and optimize queries for better scalability.

#### **What should we stop doing?** (Problems and bottlenecks)
- **Delaying critical features until later sprints**: Features like user registration were necessary from the beginning but were built late, causing rushed implementation.
- **Postponing infrastructure setup**: The Azure Developer account restrictions could have been addressed earlier to avoid last-minute Azure Outlook integration issues.
- **Manual email testing**: The repetitive manual testing of email synchronization is time-consuming and error-prone; automation would help.
- **Working with outdated technology stack in mind**: While Django works well, considering a migration to TypeScript/React earlier would have saved refactoring time later.

---

**Sprint 4 Summary**:
- **Total Requirements Completed**: 13/13 (100%)
- **Key Achievements**: Multi-account support, Outlook integration, role-based system, automated email processing, complete authentication system
- **Team Velocity**: High - implemented complex features with good code quality
- **Next Steps**: Technology migration to TypeScript/React, automated testing, optimization

---

## Summary

**Deliverable 4 Completion Status**: ✅ Complete

This deliverable documents the complete state of the FriendlyMail application including all requirements, system design, usability analysis, and project management records for the final Minimum Viable Product (MVP).

**Responsible Team**: FriendlyMail Team (Nicolás, David, Antonia)

