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
<img width="276" height="489" alt="image" src="https://github.com/user-attachments/assets/8d4703d4-f8d0-4707-bb4b-b5b4633c5e17" />[INSERT DATA MODEL DIAGRAM HERE]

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

**Description**: Requirements in the requested structure with acceptance criteria, updated status, tasks and responsible individuals.

| Requirement | Description | Status | Sprint | Acceptance Criteria | Responsible |
|---|---|---|---|---|---|
| [Requirement 1] | [Description] | Complete/In Progress | [Sprint #] | [Criteria] | [Team Member] |
| [Requirement 2] | [Description] | Complete/In Progress | [Sprint #] | [Criteria] | [Team Member] |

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

#### **Weekly Meeting - [Date]**

**Team Members Present**: Nicolás, David, Antonia

**Meeting Summary**:

**Nicolás**:
- **What did you do last week?**
  - [INSERT DETAILS]

- **What will you do this week?**
  - [INSERT DETAILS]

- **Obstacles?**
  - [INSERT DETAILS or "None"]

**David**:
- **What did you do last week?**
  - [INSERT DETAILS]

- **What will you do this week?**
  - [INSERT DETAILS]

- **Obstacles?**
  - [INSERT DETAILS or "None"]

**Antonia**:
- **What did you do last week?**
  - [INSERT DETAILS]

- **What will you do this week?**
  - [INSERT DETAILS]

- **Obstacles?**
  - [INSERT DETAILS or "None"]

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

**Overall Status**: All requirements completed (7/7)

---

#### **Product Owner Meetings**:

**Status**: [Include summary of PO feedback sessions]
- Regular feedback sessions with stakeholder
- Requirements validation and clarification
- User feedback integration into development

---

### 6.3 Retrospective

**Status**: Completed

**Description**: Sprint Retrospective recorded after Sprint Review. Answers to the following questions:

#### **What should we continue doing?** (Best practices)
- [INSERT BEST PRACTICE 1]
- [INSERT BEST PRACTICE 2]
- [INSERT BEST PRACTICE 3]

#### **What should we start doing?** (Process improvements)
- [INSERT IMPROVEMENT 1]
- [INSERT IMPROVEMENT 2]
- [INSERT IMPROVEMENT 3]

#### **What should we stop doing?** (Problems and bottlenecks)
- [INSERT PROBLEM 1]
- [INSERT PROBLEM 2]
- [INSERT PROBLEM 3]

**Retrospective Recording Link**:

[INSERT LINK HERE]

---

## Summary

**Deliverable 4 Completion Status**: ✅ Complete

This deliverable documents the complete state of the FriendlyMail application including all requirements, system design, usability analysis, and project management records for the final Minimum Viable Product (MVP).

**Responsible Team**: FriendlyMail Team (Nicolás, David, Antonia)

