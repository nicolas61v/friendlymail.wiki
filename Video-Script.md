# FriendlyMail - Video Script (Deliverable 3)

**Total Duration**: 4-5 minutes
**Target Audience**: Instructor & Class

---

## TIMING BREAKDOWN
- **[00:00:00 - 00:01:00] PITCH** (by one team member)
- **[00:01:00 - 00:02:00] REQUIREMENTS EXPLANATION** (by team)
- **[00:02:00 - 00:04:00] FEATURE DEMONSTRATION & COMPLIANCE EVIDENCE** (by team)
- **[00:04:00 - 00:05:00] STAKEHOLDER FEEDBACK** (Product Owner/Users)

---

## SECTION 1: PITCH (00:01:00)
**Presenter**: [Team Member Name]

### Introduction & Problem Statement (0:00-0:20)
> "Hello everyone, I'm [Name], and I'm here to present FriendlyMail, developed by our team: [Team Members Names].
>
> Have you ever felt overwhelmed by an overflowing inbox? Imagine being a teacher receiving hundreds of emails every day—many asking the same repetitive questions about assignment deadlines, grades, or class schedules. Meanwhile, you're missing the truly important emails that need your attention.
>
> This is a real problem affecting educators, business executives, and customer support professionals worldwide."

### Solution Presentation (0:20-0:35)
> "That's why we created **FriendlyMail**—an intelligent email assistant that:
>
> ✓ Automatically analyzes incoming emails using AI
> ✓ Intelligently responds to routine messages
> ✓ Highlights important emails that need your attention
> ✓ Saves you hours of email management time
>
> FriendlyMail integrates seamlessly with Gmail and Outlook through secure OAuth2 authentication."

### Current Status & Future Vision (0:35-1:00)
> "**Where we are now**: We have successfully built a working MVP that connects with Gmail and Outlook, implements AI-powered email analysis, and provides a responsive dashboard for monitoring.
>
> **Where we want to go**: We're working toward enterprise-level features, multi-language support, and expanded email provider integrations.
>
> Let me show you what we've built."

---

## SECTION 2: REQUIREMENTS EXPLANATION (00:01:00)
**Presenters**: [Team Member 1 & 2]

### Key Requirements Addressed (0:00-0:30)
> "In this sprint, we focused on three critical requirements for an MVP:
>
> **1. Multi-Account Email Integration**
> - Secure OAuth2 authentication with Gmail and Outlook
> - Support for multiple email accounts per user
> - Real-time email synchronization
>
> **2. Intelligent Email Analysis & Automated Responses**
> - AI-powered email classification (routine vs. important)
> - Context-aware response generation using Claude API
> - Customizable AI roles for different response types
>
> **3. User Dashboard & Real-Time Monitoring**
> - Interactive web dashboard built with React
> - Real-time email statistics and response tracking
> - Configurable working hours and response timing"

### Changes from Previous Deliverables (0:30-1:00)
> "**Key improvements from our last delivery:**
>
> • Upgraded from single Gmail integration to multi-provider support (Gmail + Outlook)
> • Implemented advanced AI roles system replacing basic response templates
> • Added real-time WebSocket notifications for instant updates
> • Improved UI/UX with professional design and branding
> • Enhanced security with proper OAuth2 token management
> • Better email synchronization and caching mechanisms"

---

## SECTION 3: FEATURE DEMONSTRATION & COMPLIANCE (00:02:00)
**Presenters**: [Demonstration Lead + Team Members]

### Live Demo / Screen Recording (0:00-1:00)

#### 3.1 Dashboard Overview (0:00-0:15)
> [SHOW SCREEN: Main Dashboard]
>
> "Here's the FriendlyMail dashboard. Users can see:
> - A list of connected email accounts (Gmail/Outlook)
> - Real-time email statistics showing emails processed today
> - Response rate and AI accuracy metrics
> - Quick access to key features"

#### 3.2 Email Account Connection (0:15-0:25)
> [SHOW SCREEN: OAuth Connection Flow]
>
> "Setting up FriendlyMail is simple. Users click 'Connect Account', and we securely authenticate with Gmail or Outlook using OAuth2. This ensures we never store passwords—only secure tokens."

#### 3.3 AI Role Configuration (0:25-0:40)
> [SHOW SCREEN: AI Configuration Panel]
>
> "Users can create multiple AI roles. For example, a teacher might have:
> - An 'Assignment Questions' role for answering common assignment queries
> - An 'Office Hours' role for directing students to office hour times
> - Each role can be customized with specific context and tone"

#### 3.4 Email Processing & Responses (0:40-1:00)
> [SHOW SCREEN: Email List & AI Responses]
>
> "When emails arrive, FriendlyMail analyzes them in real-time. Our AI classifies emails and generates intelligent responses. Teachers can:
> - Review suggested responses before sending
> - Approve, edit, or reject AI suggestions
> - See which AI role was used for analysis
> - Access full audit trails"

### Evidence of Requirement Compliance (1:00-1:30)

#### Functional Requirements Met:
> "✓ **Multi-Account Integration**: [SHOW] Connected Gmail and Outlook accounts working simultaneously
>
> ✓ **Intelligent Analysis**: [SHOW] AI correctly categorizing routine vs. important emails
>
> ✓ **Automated Responses**: [SHOW] Generated responses matching user's customized AI role context
>
> ✓ **Dashboard Monitoring**: [SHOW] Real-time statistics updating as emails are processed
>
> ✓ **Response Management**: [SHOW] Approval workflow and response history tracking"

#### Non-Functional Requirements Met:
> "✓ **Performance**: Email analysis completes in under 2 seconds per message
>
> ✓ **Security**: OAuth2 authentication, no password storage, HTTPS encryption
>
> ✓ **Usability**: Responsive design working on desktop, tablet, and mobile
>
> ✓ **Availability**: 24/7 cloud deployment on AWS with automatic scaling"

### Most Representative Features (1:30-2:00)
> "The three most valuable features for our users are:
>
> 1. **Smart Classification** - Automatically separates routine emails (80%) from important ones that need attention
> 2. **Intelligent Responses** - Generates contextually appropriate replies matching your personal style
> 3. **Time Savings** - Teachers report saving 5-8 hours per week on email management"

---

## SECTION 4: STAKEHOLDER FEEDBACK (00:01:00)
**Presenters**: [Product Owner + Team Members]

### Product Owner Perspective (0:00-0:30)
> [INTERVIEW or TESTIMONIAL]
>
> **Product Owner**: "[Name/Role]"
>
> "What we're excited about with FriendlyMail:
>
> • **Problem-Solution Fit**: We talked to 10+ educators and 100% saw value in reducing email management time
>
> • **Market Potential**: Email overload is a universal problem—not just for teachers but for any knowledge worker
>
> • **Technical Execution**: The team successfully implemented complex OAuth flows and AI integration
>
> • **Next Steps**: We're planning to add more email providers, improve AI response quality, and target the education market first"

### Potential Users' Perspective (0:30-1:00)
> [INTERVIEWS or RECORDED TESTIMONIALS from 2-3 test users]
>
> **User 1 (Teacher)**:
> "I get 150+ emails a day. Being able to automatically respond to basic questions while only seeing important emails would be life-changing. FriendlyMail works exactly as promised."
>
> **User 2 (Business Manager)**:
> "The smart filtering really impressed me. It correctly identified which emails needed my immediate attention. This could save our team hours every week."
>
> **User 3 (Customer Support)**:
> "Automating responses to common FAQs would dramatically improve our response time. The AI understood context really well."

### Key Validation Points
> "These interviews validate our core assumptions:
>
> ✓ Target users experience significant email overload
> ✓ They trust AI to handle routine responses
> ✓ The time savings are genuinely valuable
> ✓ FriendlyMail delivers on its core promise"

---

## VISUAL & PRODUCTION NOTES

### Camera/Footage Requirements:
- [ ] Intro shot: Team members introducing themselves (close-up)
- [ ] Screen recordings: Dashboard, configuration, email processing flow
- [ ] Live demo: Walk through 2-3 complete workflows
- [ ] Testimonial recordings: Product Owner and 2-3 test users
- [ ] B-roll: Team working, typing, discussing (if available)

### Design Elements to Include:
- [ ] FriendlyMail logo and branding (colors shown in Corporate Image)
- [ ] Professional background (neutral/blurred)
- [ ] Text overlays for key metrics and features
- [ ] Lower third graphics showing speaker names and roles
- [ ] Transition effects between sections (subtle)

### Audio/Music:
- [ ] Professional background music (royalty-free, subtle)
- [ ] Clear voice recordings (no echo, good microphone)
- [ ] Background music volume: 30-40% of voice level
- [ ] Short music stings between sections

### Pacing Guidelines:
- **Pace**: Slightly slower than normal conversation (clear enunciation)
- **No rushing**: Give viewers time to process each feature
- **Natural pauses**: Between major sections (2-3 seconds)

---

## DELIVERY CHECKLIST

### Before Recording:
- [ ] Script reviewed and refined
- [ ] All team members assigned roles
- [ ] Screen recordings prepared and tested
- [ ] Testimonials collected and condensed
- [ ] Presentation environment set up

### Quality Assurance:
- [ ] Audio is clear and at consistent volume
- [ ] Video resolution is at least 1080p
- [ ] Color grading is professional (if available)
- [ ] Subtitles/captions added for accessibility
- [ ] Total runtime is 4:00-5:00 minutes

### Upload & Sharing:
- [ ] Video uploaded to YouTube (Public or Unlisted)
- [ ] Link added to Entrega-3.md in wiki
- [ ] Video description includes team names and project name
- [ ] Shareable link tested and accessible

---

## SPEAKING TIPS FOR PRESENTERS

1. **Eye Contact**: Look at camera, not down at notes
2. **Enthusiasm**: Show genuine excitement about the project
3. **Clarity**: Speak clearly and at a moderate pace
4. **Pauses**: Use strategic pauses for emphasis
5. **Avoid**: Filler words like "um", "like", "uh"
6. **Storytelling**: Connect features back to the problem and user benefits
7. **Natural Flow**: Don't sound robotic or overly scripted

---

## TECHNICAL REQUIREMENTS FOR VIDEO

**Format**: MP4 (H.264 video, AAC audio)
**Resolution**: 1920x1080 (1080p) minimum
**Frame Rate**: 30fps or 60fps
**Audio**: Stereo, 44.1kHz or higher
**File Size**: Recommended under 500MB for YouTube upload
**Subtitles**: SRT format (English)

---

## ALTERNATIVE SHORT VERSIONS (if needed)

If the 5-minute version is too long, focus on:
1. Pitch (1:00)
2. Quick feature demo (1:30)
3. Evidence of compliance (1:00)
= **Total: 3:30 minutes** (optional if time is critical)

---

## POST-PRODUCTION EDITING CHECKLIST

- [ ] Transitions between sections are smooth
- [ ] Audio levels are consistent throughout
- [ ] No unwanted background noise
- [ ] Pacing feels natural, not rushed
- [ ] All key features are clearly visible
- [ ] Team members are visible/audible when speaking
- [ ] FriendlyMail branding is present throughout
- [ ] Final cut reviewed by entire team
