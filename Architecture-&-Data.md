# Architecture & Data

## 1.1. Deployment Diagram

<img width="830" height="492" alt="Diagrama de despliegue" src="https://github.com/user-attachments/assets/d2c71b49-c418-4388-b7aa-13a3f5273240" />

The deployment diagram shows the physical distribution of the AI Email Assistant system across different nodes. The **Client Device** runs web browsers (Chrome/Firefox) with JavaScript for the frontend. The **Django Server** hosts the main application using Django 4.2.15, Python 3.11, and Gunicorn for production deployment on ports 8000/80. External services include **SQLite 3.x Database** for local file-based storage, **Gmail API** with OAuth2 and REST API over HTTPS, and **OpenAI API** using GPT-4o-mini via REST API over HTTPS.

## 1.2. Component Diagram

<img width="1023" height="584" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/cc3b7f33-327d-47ab-b327-2b4829e70913" />


The component diagram illustrates the modular architecture with five main layers:
- **Frontend Layer**: HTML templates including base layout, dashboard, AI configuration, and response management
- **View Layer**: Django views handling dashboard display, AI configuration, email synchronization, response management, and OAuth callbacks
- **Business Logic**: Core services including GmailService for OAuth flow and email operations, and AIService for email analysis, intent detection, and response generation
- **External APIs**: Integration with Gmail API, Google OAuth2, and OpenAI API (GPT-4o-mini with Chat API)
- **Data Layer**: Django models for GmailAccount, Email, AIContext, TemporalRule, EmailIntent, AIResponse, and AIStats

## 1.3. Data Model

<img width="448" height="769" alt="Diagrama de relaciones" src="https://github.com/user-attachments/assets/85c87803-7a1f-464b-bae1-61fb6d1bb3a9" />

The relational database model supports the AI email assistant functionality with the following entities:
- **User**: Stores Django authentication data (username, email, password)
- **GmailAccount**: Links users to their Gmail accounts with OAuth tokens and metadata
- **Email**: Contains email data from Gmail API including thread information, content, and processing status
- **AIContext**: Manages conversation context and user preferences for AI processing
- **TemporalRule**: Defines time-based rules for automated responses with priority and scheduling
- **EmailIntent**: Stores AI-analyzed email intents with confidence scores and processing metadata
- **AIResponse**: Contains generated responses with approval status and feedback tracking

The model supports 1:1 relationships between User and GmailAccount, 1:N relationships from GmailAccount to Email, and tracks the complete AI processing pipeline from email analysis to response generation.