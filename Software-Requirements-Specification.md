# FriendlyMail - Software Requirements Specification

**Version:** 1.0  
**Date:** August 2025  
**Team:** FriendlyMail Development Team

---

## 1. Introduction

### 1.1. Product Perspective

**FriendlyMail** is an intelligent email assistant system that connects with existing email services like Gmail and Outlook using their APIs (Application Programming Interfaces). The system doesn't replace normal email programs, but works as an extra layer that helps automate responses in an intelligent way.

The system works with the following constraints:

**a) System interfaces:**
- RESTful API for frontend and backend communication
- WebSocket (real-time connections) for instant updates
- OAuth2 (secure authentication protocol) for connecting with email providers

**b) User interfaces:**
- Web dashboard that adapts to mobile phones made with React
- Interface for configuring AI context
- Panel for viewing statistics and monitoring
- Interface for managing emails

**c) Hardware interfaces:**
- Web application that works in normal browsers
- Doesn't need special hardware, just internet connection
- Deployed in the cloud using AWS (Amazon Web Services)

**d) Software interfaces:**
- Gmail API v1 with OAuth2 authentication
- Google Cloud Platform (Google's cloud services platform)
- OpenAI API for AI processing
- Anthropic Claude API for advanced language processing
- Django REST Framework for backend services
- PostgreSQL (database) for storing information
- Redis for cache (temporary storage) and session management

**e) Communications interfaces:**
- HTTPS for secure communications
- OAuth2 for secure authentication with email providers
- WebSocket for real-time notifications
- Email protocols (IMAP/SMTP) through provider APIs

**f) Memory:**
- Cloud storage that scales automatically
- Session data saved in Redis cache
- Database queries optimized for good performance

**g) Operations:**
- 24/7 availability through cloud deployment
- Automatic background task processing
- Real-time email monitoring and response generation

**h) Site adaptation requirements:**
- Multi-language support capability
- Time zone handling
- Customizable working hours per user

### 1.2. Product Functions

FriendlyMail provides the following main functionalities:

- **Multi-account email integration:** Secure connection with multiple email accounts (Gmail, Outlook) using OAuth2 authentication
- **Intelligent email analysis:** Content analysis using AI to understand email intent and classify message types
- **Automated response generation:** Context-aware response generation using advanced language models
- **Smart email filtering:** Automatic classification between routine and important emails that need human attention
- **Customizable AI context:** User-defined context and response parameters for personalized automation
- **Real-time monitoring:** Dashboard for tracking email processing, response rates, and system performance
- **Schedule management:** Configurable working hours and response timing controls
- **Analytics and insights:** Detailed reports on email patterns, response effectiveness, and time saved

### 1.3. User Characteristics

**Primary User Groups:**

**University Professors and Educators:**
- Education level: Advanced degrees
- Technical expertise: Moderate to advanced computer skills
- Email volume: High (50-200 emails/day)
- Common needs: Responding to repetitive student questions about schedules, assignments, and course information
- Pain points: Time-consuming repetitive responses, need to maintain professional tone

**Business Executives and Managers:**
- Education level: College degree or equivalent business experience
- Technical expertise: Intermediate computer skills
- Email volume: Very high (100-500 emails/day)
- Common needs: Quick responses to team inquiries, client communications, and administrative requests
- Pain points: Email overload, delayed responses affecting productivity

**Customer Support Professionals:**
- Education level: High school to college level
- Technical expertise: Intermediate computer skills with customer service experience
- Email volume: Very high (200-1000 emails/day)
- Common needs: Consistent, accurate responses to common customer inquiries
- Pain points: Repetitive questions, maintaining response quality and speed

### 1.4. Limitations

**a) Regulatory policies:**
- Must comply with GDPR (General Data Protection Regulation from Europe) for European users
- Email data privacy regulations
- Educational data protection requirements like FERPA (Family Educational Rights and Privacy Act from US) for US educational institutions

**b) Hardware limitations:**
- No specific hardware limitations due to cloud-based deployment
- Dependent on internet connectivity for all operations
- Browser compatibility requirements for web interface

**c) Interfaces to other applications:**
- Limited to email providers with public APIs
- Dependency on third-party AI service availability
- Integration complexity with enterprise email systems

**d) Parallel operation:**
- Must support multiple user sessions concurrently
- Background email processing must not interfere with real-time user interactions

**e) Audit functions:**
- All automated responses must be logged for review
- User actions and system decisions must be traceable
- Compliance reporting capabilities required

**f) Control functions:**
- Users must maintain ultimate control over automated responses
- Emergency stop functionality for automated processing
- Manual override capabilities for all AI-generated content

**g) Quality requirements:**
- System reliability: 99.5% uptime target
- Response accuracy: Minimum 85% user satisfaction with AI responses
- Performance: Email processing within 2 hours during business hours

**h) Criticality of the application:**
- Non-critical application - system failure should not impact core email functionality
- Graceful degradation when AI services are unavailable

**i) Safety and security considerations:**
- End-to-end encryption for email content in transit
- Secure storage of authentication tokens
- No permanent storage of email content beyond processing needs
- Regular security audits and updates

**j) Budget constraints:**
- Educational/free tools preferred
- Maximum budget of $20 USD per month for paid services
- Cost-effective scaling model required

---

## 2. References

**Supporting Information:**

**a) Problem Description:**
FriendlyMail addresses the growing challenge of email overload faced by professionals who receive high volumes of repetitive emails. The main problem is the time-consuming nature of responding to similar questions repeatedly, which reduces productivity and delays important communications.

**b) Technology References:**
- Gmail API Documentation: https://developers.google.com/gmail/api
- Google Cloud Platform Services
- OAuth2 Authentication Standards
- OpenAI API Documentation
- Django Framework Documentation

**c) Background Information:**
Email continues to be a primary communication channel in professional and educational settings. Studies indicate that knowledge workers spend 21% of their workday managing email, with a significant portion involving repetitive responses that could be automated while maintaining quality and personalization.

---

## 3. Specific Requirements

### 3.1. Functions

**FR01** - Email Account Connection  
**Actor:** User  
**Trigger:** User initiates Gmail account connection  
**Precondition:** User has valid Gmail account  
**Main Flow:** The system shall provide secure OAuth2 authentication to connect Gmail accounts  
**Postcondition:** Gmail account successfully linked and accessible  

**FR02** - Email Synchronization  
**Actor:** System  
**Trigger:** Scheduled sync or manual trigger  
**Precondition:** Email account connected  
**Main Flow:** The system shall retrieve and sync emails from connected accounts every 15 minutes  
**Postcondition:** Local database updated with latest emails  

**FR03** - AI Context Configuration  
**Actor:** User  
**Trigger:** User accesses context settings  
**Precondition:** User authenticated  
**Main Flow:** The system shall allow users to define custom AI response context including role, knowledge base, and response style  
**Postcondition:** AI context saved and applied to future responses  

**FR04** - Email Classification  
**Actor:** System  
**Trigger:** New email received  
**Precondition:** Email synchronized  
**Main Flow:** The system shall automatically classify emails as routine, important, or requiring human attention using AI analysis  
**Postcondition:** Email tagged with appropriate classification  

**FR05** - Automated Response Generation  
**Actor:** System  
**Trigger:** Routine email classified  
**Precondition:** Email classified as routine and within working hours  
**Main Flow:** The system shall generate contextually appropriate response using AI based on user-defined context  
**Postcondition:** Draft response created for review or automatic sending  

**FR06** - Response Review and Approval  
**Actor:** User  
**Trigger:** Draft response generated  
**Precondition:** AI response created  
**Main Flow:** The system shall allow users to review, edit, and approve AI-generated responses before sending  
**Postcondition:** Response approved for sending or edited by user  

**FR07** - Automatic Response Sending  
**Actor:** System  
**Trigger:** Response approved or auto-send enabled  
**Precondition:** Response approved and within sending schedule  
**Main Flow:** The system shall send approved responses through connected email account  
**Postcondition:** Response sent and logged  

**FR08** - Working Hours Configuration  
**Actor:** User  
**Trigger:** User configures schedule settings  
**Precondition:** User authenticated  
**Main Flow:** The system shall allow users to set working hours during which automated responses are sent  
**Postcondition:** Working schedule saved and enforced  

**FR09** - Response Templates Management  
**Actor:** User  
**Trigger:** User creates or edits templates  
**Precondition:** User authenticated  
**Main Flow:** The system shall provide template creation and management functionality for common response types  
**Postcondition:** Templates saved and available for use  

**FR10** - Email Thread Management  
**Actor:** System  
**Trigger:** Email belongs to existing thread  
**Precondition:** Email is part of conversation thread  
**Main Flow:** The system shall maintain conversation context when generating responses to threaded emails  
**Postcondition:** Response maintains conversation flow and context  

**FR11** - User Authentication  
**Actor:** User  
**Trigger:** User accesses system  
**Precondition:** User has account credentials  
**Main Flow:** The system shall authenticate users using secure login mechanisms  
**Postcondition:** User session established  

**FR12** - Dashboard Overview  
**Actor:** User  
**Trigger:** User accesses dashboard  
**Precondition:** User authenticated  
**Main Flow:** The system shall display real-time overview of email processing status, pending actions, and recent activity  
**Postcondition:** Current system status visible to user  

**FR13** - Email Search and Filtering  
**Actor:** User  
**Trigger:** User searches for emails  
**Precondition:** Emails synchronized  
**Main Flow:** The system shall provide search and filtering capabilities for processed emails  
**Postcondition:** Relevant emails displayed based on search criteria  

**FR14** - Response History Tracking  
**Actor:** System  
**Trigger:** Response sent  
**Precondition:** Automated response sent  
**Main Flow:** The system shall maintain complete history of all automated responses with timestamps and user actions  
**Postcondition:** Response logged in history  

**FR15** - Multiple Account Support  
**Actor:** User  
**Trigger:** User adds additional email account  
**Precondition:** User authenticated  
**Main Flow:** The system shall support connection and management of multiple email accounts per user  
**Postcondition:** Multiple accounts accessible from single interface  

**FR16** - AI Response Quality Learning  
**Actor:** System  
**Trigger:** User feedback on response quality  
**Precondition:** Response sent and feedback provided  
**Main Flow:** The system shall improve AI response quality based on user feedback and corrections  
**Postcondition:** AI model updated with feedback data  

**FR17** - Emergency Stop Functionality  
**Actor:** User  
**Trigger:** User activates emergency stop  
**Precondition:** Automated responses active  
**Main Flow:** The system shall immediately stop all automated response processing when emergency stop is activated  
**Postcondition:** All automated responses paused  

**FR18** - Email Priority Detection  
**Actor:** System  
**Trigger:** Email received  
**Precondition:** Email synchronized  
**Main Flow:** The system shall detect high-priority emails and flag them for immediate human attention  
**Postcondition:** Priority emails highlighted in dashboard  

**FR19** - Response Scheduling  
**Actor:** System  
**Trigger:** Response generated outside working hours  
**Precondition:** Response ready to send  
**Main Flow:** The system shall schedule responses to be sent during user-defined working hours  
**Postcondition:** Response queued for scheduled delivery  

**FR20** - System Health Monitoring  
**Actor:** System  
**Trigger:** Continuous system operation  
**Precondition:** System running  
**Main Flow:** The system shall monitor its own health including API connectivity, processing delays, and error rates  
**Postcondition:** System status available in admin dashboard  

**FR21** - Data Export Functionality  
**Actor:** User  
**Trigger:** User requests data export  
**Precondition:** User authenticated and has data to export  
**Main Flow:** The system shall allow users to export their email processing data and analytics in standard formats  
**Postcondition:** Data exported in requested format  

**FR22** - Configuration Backup and Restore  
**Actor:** User  
**Trigger:** User initiates backup or restore  
**Precondition:** User authenticated  
**Main Flow:** The system shall provide functionality to backup and restore user configurations and AI context settings  
**Postcondition:** Configuration backed up or restored successfully  

### 3.2. Usability Requirements

**UR01** - Intuitive Interface Design  
**Actor:** User  
**Trigger:** User accesses any system interface  
**Precondition:** User has basic computer skills  
**Main Flow:** The system shall provide an intuitive interface that requires no training for users with basic computer skills  
**Postcondition:** User can navigate primary functions within 5 minutes  

**UR02** - Response Time  
**Actor:** System  
**Trigger:** User performs any action  
**Precondition:** System operational  
**Main Flow:** The system shall respond to user actions within 2 seconds for 95% of interactions  
**Postcondition:** User receives immediate feedback  

**UR03** - Mobile Responsiveness  
**Actor:** User  
**Trigger:** User accesses system on mobile device  
**Precondition:** User has mobile device with internet  
**Main Flow:** The system shall provide fully functional interface on mobile devices with screen sizes 375px and larger  
**Postcondition:** All features accessible on mobile device  

**UR04** - Error Message Clarity  
**Actor:** System  
**Trigger:** Error occurs during user interaction  
**Precondition:** System error encountered  
**Main Flow:** The system shall display clear, actionable error messages that help users resolve issues  
**Postcondition:** User understands error and knows how to resolve it  

**UR05** - Context-Sensitive Help  
**Actor:** User  
**Trigger:** User requests help or guidance  
**Precondition:** User in specific system section  
**Main Flow:** The system shall provide context-sensitive help documentation and tooltips for all major features  
**Postcondition:** User receives relevant help information  

### 3.3. Logical Database Requirements

**DR01** - User Account Data  
**Type:** User profile information  
**Frequency:** Low (created once, updated occasionally)  
**Access:** Read/Write by user, Read by system  
**Entities:** User (id, username, email, preferences, created_date)  
**Relationships:** One-to-many with EmailAccounts  
**Integrity:** Unique username and email, required fields validation  
**Retention:** Indefinite until account deletion  

**DR02** - Email Account Credentials  
**Type:** OAuth tokens and email account information  
**Frequency:** Medium (refreshed periodically)  
**Access:** Read/Write by system for authentication  
**Entities:** EmailAccount (id, user_id, provider, access_token, refresh_token, expires_at)  
**Relationships:** Many-to-one with User  
**Integrity:** Encrypted token storage, foreign key constraints  
**Retention:** Until user disconnects account  

**DR03** - Email Message Data  
**Type:** Email content and metadata  
**Frequency:** High (constant synchronization)  
**Access:** Read/Write by system, Read by user  
**Entities:** Email (id, account_id, subject, sender, content, received_date, classification)  
**Relationships:** Many-to-one with EmailAccount  
**Integrity:** Referential integrity, indexed for search performance  
**Retention:** 90 days for content, indefinite for metadata  

**DR04** - AI Context Configuration  
**Type:** User-defined AI behavior settings  
**Frequency:** Low (set once, updated occasionally)  
**Access:** Read/Write by user, Read by AI system  
**Entities:** AIContext (id, user_id, role_description, knowledge_base, response_style, constraints)  
**Relationships:** Many-to-one with User  
**Integrity:** JSON validation for structured data  
**Retention:** Indefinite until user modification  

**DR05** - Response History  
**Type:** Generated responses and user actions  
**Frequency:** Medium (each automated response)  
**Access:** Write by system, Read by user and analytics  
**Entities:** ResponseLog (id, email_id, generated_response, user_action, timestamp, quality_rating)  
**Relationships:** One-to-one with Email  
**Integrity:** Audit trail completeness, timestamp accuracy  
**Retention:** 1 year for compliance and learning  

### 3.4. Constraints

**C01** - Budget Constraint  
The system development and operation must utilize educational or free tools where possible, with total monthly operational costs not exceeding $20 USD.

**C02** - API Rate Limits  
The system must operate within Gmail API rate limits of 1 billion quota units per day and implement appropriate throttling mechanisms.

**C03** - Data Privacy Compliance  
The system must comply with GDPR requirements for data processing and provide users with data export and deletion capabilities.

**C04** - Authentication Security  
All email account connections must use OAuth2 authentication with no storage of user passwords.

**C05** - Response Time Constraint  
Automated responses must be generated and sent within 2 hours during user-defined working hours.

**C06** - Browser Compatibility  
The web interface must support modern browsers (Chrome, Firefox, Safari, Edge) released within the last 2 years.

**C07** - Scalability Constraint  
The system architecture must support horizontal scaling to accommodate growing user base without major redesign.

---

## 4. Video

**Video Link:** [To be added]

**Video Content:**
- Project name: FriendlyMail - Intelligent Email Assistant
- Problem: Email overload and repetitive responses consuming professional time
- Team members: Nicolás Vasquez, David Osorio, Antonia Muñoz
- Solution: AI-powered email automation with contextual understanding
- Top 12 prioritized functional requirements: FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR09, FR18, FR17, FR20

---

## 5. Project Management

**GitHub Project:** https://github.com/nicolas61v/friendlymail

**Top 10 Requirements Recorded:**
1. FR01 - Email Account Connection (linked to: connect the email library)
2. FR02 - Email Synchronization (linked to: connect the email library)  
3. FR03 - AI Context Configuration
4. FR04 - Email Classification
5. FR05 - Automated Response Generation (linked to: select LLM)
6. FR06 - Response Review and Approval
7. FR07 - Automatic Response Sending
8. FR08 - Working Hours Configuration
9. FR12 - Dashboard Overview (linked to: create the main dashboard)
10. FR17 - Emergency Stop Functionality

**Current Sprint Status:**
- **Completed:** Repository creation
- **In Progress:** LLM selection, email library integration, main dashboard development  
- **Planned:** Frontend technology selection, app structure design, UX/UI implementation

**Team Progress Tracking:**
Tasks are managed through GitHub Projects kanban board with Todo → In Progress → Done workflow.