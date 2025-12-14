# Product Requirements Document: GymSales

**Version:** 1.0
**Date:** December 13, 2025
**Status:** Draft
**Author:** Product Team

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Product Overview & Vision](#2-product-overview--vision)
3. [User Personas & Roles](#3-user-personas--roles)
4. [Functional Requirements](#4-functional-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Data Model / Entity Overview](#6-data-model--entity-overview)
7. [Integration Requirements](#7-integration-requirements)
8. [Security & Compliance](#8-security--compliance)
9. [Success Metrics / KPIs](#9-success-metrics--kpis)
10. [Release Phases / Roadmap](#10-release-phases--roadmap)
11. [Technical Architecture](#11-technical-architecture)
12. [Appendix](#12-appendix)
13. [Frontend-Backend Contract Additions](#13-frontend-backend-contract-additions)
14. [Real-time Events (SignalR)](#14-real-time-events-signalr)
15. [Frontend Implementation Notes](#15-frontend-implementation-notes)
16. [Frontend-Backend Data Mapping](#16-frontend-backend-data-mapping)

---

## 1. Executive Summary

### 1.1 The Opportunity

Independent and multi-location gyms lack a specialized, modern CRM tailored to their sales workflows. Existing generic CRMs are often bloated, expensive, and don't integrate well with fitness-industry tools. There is a clear market gap for a purpose-built sales management solution.

### 1.2 The Product

**GymSales** is a cloud-native, mobile-first sales CRM designed specifically for gym sales staff to manage leads, track communications, and schedule appointments efficiently. It integrates seamlessly with key communication platforms (Aircall, Email, SMS) to centralize the entire sales process.

### 1.3 Business Goals

- Increase gym membership sales by improving lead conversion rates
- Streamline salesperson workflows and reduce administrative overhead
- Provide clear visibility into sales performance across all locations
- Enable data-driven decision making for sales managers

### 1.4 Key Differentiators

- **Multi-location architecture** designed from the ground up
- **Integrated communication hub** with Aircall, Email, and SMS
- **AI-powered insights** including call summaries and next-best-action recommendations
- **Mobile-first design** for sales staff on the floor
- **Fitness-industry specific** workflows and integrations

---

## 2. Product Overview & Vision

### 2.1 Vision Statement

To become the leading sales enablement platform for the fitness industry, empowering gyms of all sizes to grow their member base through intelligent, efficient, and integrated sales tools.

### 2.2 Problem Statement

Gym sales staff currently juggle multiple disconnected tools (personal phones, email clients, spreadsheets, and separate gym management systems) to track leads. This fragmented approach leads to:

- Missed follow-ups and lost opportunities
- Inconsistent communication with prospects
- Lack of data-driven insight for managers
- Difficulty tracking salesperson performance
- Lost revenue due to inefficient processes

### 2.3 Core Pillars

| Pillar | Description |
|--------|-------------|
| **Centralization** | A single pane of glass for all lead interactions across all locations |
| **Efficiency** | Automate repetitive tasks and provide tools that speed up the sales cycle |
| **Insight** | Deliver actionable data to sales staff and managers to improve performance |
| **Scalability** | Support growth from 10 to 100+ locations without degradation |

### 2.4 Target Market

- Multi-location gym franchises (10-100+ locations)
- Independent gym chains with growth plans
- Boutique fitness studios with multiple branches
- Corporate gym management companies

---

## 3. User Personas & Roles

### 3.1 Role Hierarchy

```
Super Admin
    └── Club Manager (can manage multiple clubs)
            └── Normal Staff (can be assigned to multiple clubs)
```

### 3.2 Detailed Personas

#### Super Admin - "Sarah"

| Attribute | Details |
|-----------|---------|
| **Goals** | Ensure system integrity, consistency across the brand, and high-level business oversight |
| **Responsibilities** | - Manage all user accounts and roles<br>- Add/edit/disable gym locations<br>- Customize system-wide settings (lead statuses, tags, templates)<br>- Configure menu items visible to other roles<br>- Manage billing and subscription<br>- View aggregated reports for all locations |
| **Permissions** | Full system access. Can perform all actions and view all data across all locations |

#### Club Manager - "David"

| Attribute | Details |
|-----------|---------|
| **Goals** | Maximize their club(s)' sales performance, manage their team effectively, and report on progress |
| **Responsibilities** | - Manage staff assignments for their assigned club(s)<br>- View team performance dashboards and reports<br>- Monitor lead distribution and staff activity<br>- Handle escalated lead issues<br>- Access settings for their specific club(s) |
| **Permissions** | Access restricted to assigned locations. Can manage users within those locations. Read/write access to all data within their scope |

#### Sales Staff - "Emily"

| Attribute | Details |
|-----------|---------|
| **Goals** | Hit sales targets, manage their leads efficiently, and maintain a clear schedule |
| **Responsibilities** | - View and manage their assigned leads<br>- Log calls, send emails/SMS<br>- Schedule appointments and follow-ups<br>- View their personal performance dashboard<br>- Use email templates |
| **Permissions** | Access restricted to their assigned leads and associated data across their assigned clubs. Cannot manage other users or system settings |

### 3.3 Permission Matrix

| Feature | Super Admin | Club Manager | Staff |
|---------|:-----------:|:------------:|:-----:|
| Create/Edit Locations | ✓ | - | - |
| Manage All Users | ✓ | - | - |
| Manage Users (Assigned Clubs) | ✓ | ✓ | - |
| Configure Menu Visibility | ✓ | - | - |
| Manage Templates | ✓ | ✓ | - |
| View All Reports | ✓ | - | - |
| View Club Reports | ✓ | ✓ | - |
| View Personal Reports | ✓ | ✓ | ✓ |
| Manage Leads | ✓ | ✓ | ✓ |
| Communication (Call/Email/SMS) | ✓ | ✓ | ✓ |
| Calendar/Appointments | ✓ | ✓ | ✓ |

---

## 4. Functional Requirements

### 4.1 Authentication & User Management

#### FR-AUTH-001: User Login
- Users must be able to log in with email and password
- System returns Access Token and Refresh Token upon successful login
- Support "Remember me" functionality (extends refresh token lifetime)

#### FR-AUTH-002: Token Management
- **Access Token**: Short-lived JWT for API authentication
  - Expiration: 15 minutes
  - Contains: UserId, Email, Role, ClubIds, Permissions
  - Sent in Authorization header: `Bearer <access_token>`
- **Refresh Token**: Long-lived token for obtaining new access tokens
  - Expiration: 7 days (30 days with "Remember me")
  - Stored securely (HttpOnly cookie or secure storage)
  - Single-use with rotation (new refresh token issued on each use)
  - Revoked on logout or security events

#### FR-AUTH-003: Token Refresh Flow
- Client automatically refreshes access token before expiration
- POST `/api/auth/refresh` with refresh token
- Returns new access token + new refresh token
- If refresh token is expired/invalid, user must re-authenticate

#### FR-AUTH-004: Logout & Token Revocation
- Logout invalidates the current refresh token
- "Logout all devices" revokes all refresh tokens for the user
- Refresh tokens stored in database for revocation capability

#### FR-AUTH-005: Password Recovery
- Implement a "Forgot Password" flow via email
- Password reset links must expire after 24 hours
- Enforce password complexity requirements
- All refresh tokens revoked after password change

#### FR-AUTH-006: User Administration
- Super Admins can invite, create, edit, and deactivate users
- Club Managers can manage users within their assigned clubs
- Users can update their own profile information
- Deactivating a user revokes all their tokens immediately

#### FR-AUTH-007: Role Assignment
- Super Admins can assign/change user roles
- Club Managers can assign Staff role to users within their clubs
- Role changes take effect immediately (next token refresh)

### 4.2 Club & Location Management

#### FR-CLUB-001: Location CRUD
- Super Admins can create, edit, and archive gym locations
- Each location has a dedicated profile (name, address, phone, email)
- Each location has a dedicated email address for lead capture
- Locations can be assigned a Mailgun domain/email configuration

#### FR-CLUB-002: Location Switching
- Users can switch between assigned locations via header dropdown
- All views filter to the selected location
- Users can search/filter locations by name or ownership group

#### FR-CLUB-003: Location Settings
- Each location has configurable settings:
  - Working hours (per day of week)
  - Timezone and locale
  - Appointment settings (default length, time step)
  - Notification preferences (SMS, email alerts)
  - Max bookings per timeslot

### 4.3 Lead Management (People CRM)

#### FR-LEAD-001: Manual Lead Creation
- Users can create new leads with the following fields:
  - First Name, Last Name (required)
  - Email, Mobile Phone
  - Contact Method (required), Marketing Source (required)
  - Assigned To (salesperson)
  - Tags, Notes
  - Birthday, Gender
  - GymMaster ID (for integration)
  - Opt-out flags (Email, SMS)

#### FR-LEAD-002: Automatic Lead Creation
- System automatically creates leads from incoming emails when:
  - Email is sent to a club's dedicated email address
  - Subject line contains the word "lead"
  - Email body contains: First Name, Last Name, Phone, Email
- Auto-created leads receive the tag "from email"
- Auto-created leads are assigned to the Club Manager

#### FR-LEAD-003: Lead Status Management
- Leads have assignable statuses (configurable by Super Admin):
  - New
  - Contacted
  - Trial
  - Appointment Scheduled
  - Won (Converted)
  - Lost Interest
  - Not Qualified
- Status changes are logged in the lead's history

#### FR-LEAD-004: Lead List View
- Display leads in a filterable, sortable table
- Columns: Name, Status, Salesperson, Source, Phone
- Support bulk selection for bulk actions
- Pagination with configurable page size

#### FR-LEAD-005: Lead Profile Detail
- Comprehensive lead profile page showing:
  - Contact information with quick actions (Call, SMS, Email)
  - Membership status and statistics (call attempts, spoke to, etc.)
  - Tags (add/remove)
  - Communication history timeline
  - Notes and activity log
  - Appointment history

#### FR-LEAD-006: Bulk Actions
- Send bulk SMS to selected leads
- Send bulk Email to selected leads
- Bulk tag assignment
- Bulk reassignment to different salesperson

#### FR-LEAD-007: Automated Lead Routing
- Configurable lead distribution rules per club:
  - **Round-robin:** Distribute leads evenly among available staff
  - **Source-based:** Assign leads based on marketing source (e.g., Website leads → User A, Referral leads → User B)
  - **Load-based:** Assign to salesperson with fewest active leads
  - **Time-based:** Route based on staff working hours and availability
- Fallback assignment to Club Manager if no rules match
- Routing rule priority ordering
- Enable/disable routing rules per club
- Audit log of all automated assignments

#### FR-LEAD-008: Lead Deduplication & Merging
- Automatic duplicate detection based on:
  - Email address (exact match)
  - Phone number (normalized match)
  - Name + partial contact info (fuzzy match)
- Duplicate warning shown when creating new lead
- Lead merge functionality (Club Manager and above):
  - Select primary record to keep
  - Merge communication timelines from both records
  - Merge notes and tags
  - Preserve all appointment history
  - Audit log of merged records
- Bulk duplicate review interface

### 4.4 Communication Tracking

#### FR-COMM-001: Aircall Integration
- Each salesperson has a dedicated Aircall phone number
- Initiate outbound calls from lead profile via click-to-call
- Automatically log all inbound/outbound calls on lead timeline
- Display Aircall AI-generated call summaries
- Track call duration, outcome, and notes

#### FR-COMM-002: Email Communication
- Send emails from lead profile using templates
- Support HTML email composition with BeeFree editor
- Track sent emails on lead timeline
- Log inbound email replies on lead timeline
- Support email open/click tracking (via Mailgun)

#### FR-COMM-003: SMS Communication
- Send SMS messages from lead profile
- Support SMS templates
- Log sent and received SMS on lead timeline
- Track delivery status

#### FR-COMM-004: Communication Timeline
- Unified timeline showing all interactions:
  - Calls (with AI summary)
  - Emails (sent/received)
  - SMS (sent/received)
  - Notes
  - Status changes
  - Appointments
- Filter timeline by communication type
- Pin important items to top

### 4.5 Templates & Automation

#### FR-TEMP-001: Email Template Management
- Create/edit email templates using BeeFree editor
- Template categories (by sale type, lead status)
- Template variables ({{first_name}}, {{club_name}}, etc.)
- Preview templates before sending

#### FR-TEMP-002: SMS Template Management
- Create/edit SMS templates
- Character count indicator
- Template variables support

#### FR-TEMP-003: Automation Rules
- Configure automated actions based on triggers:
  - New lead created → Send welcome email
  - X days without contact → Send reminder to salesperson
  - Appointment scheduled → Send confirmation email/SMS
- Enable/disable automation rules per club

#### FR-TEMP-004: Appointment Reminders
- Configure automatic reminder notifications:
  - Email and/or SMS
  - Time before appointment (1 hour, 24 hours, etc.)
  - Customizable message templates

### 4.6 Calendar & Appointments

#### FR-CAL-001: Appointment Scheduling
- Create appointments with:
  - Type (Tour, Consultation, Trial, Follow-up)
  - Lead association
  - Assigned staff member
  - Date, time, duration
  - Location
  - Notes

#### FR-CAL-002: Calendar Views
- Daily view showing appointments for selected staff
- Weekly view with time slots
- Today view showing current day's schedule
- Color coding by appointment type/status

#### FR-CAL-003: Availability Management
- Staff working hours configuration
- Maximum bookings per time slot
- Block out time for breaks/meetings

#### FR-CAL-004: External Calendar Integration
- OAuth-based two-way synchronization with Google Calendar and Microsoft Outlook 365
- Appointments created in GymSales appear on user's external calendar
- Events created on external calendar block out availability in GymSales
- Support for multiple calendar accounts per user
- Conflict detection and resolution when syncing
- Configurable sync frequency (real-time push preferred, fallback to polling)

### 4.7 Reporting & Dashboards

#### FR-RPT-001: News Feed / Home Dashboard
- Activity feed showing recent actions across the team
- Quick stats: New leads today, appointments, calls made
- Tasks and follow-up reminders

#### FR-RPT-002: Performance Dashboard
- Key metrics visualization:
  - Lead conversion rate
  - Average response time
  - Calls/emails per day
  - Appointments scheduled vs completed
- Comparison by staff member
- Trend charts over time

#### FR-RPT-003: Next Call Report
- List of leads with scheduled follow-up tasks
- Prioritized by urgency
- Quick actions to call or reschedule

#### FR-RPT-004: Lead Statuses Report
- Breakdown of leads by current status
- Filter by date range, source, salesperson
- Export to CSV

#### FR-RPT-005: End of Day Report
- Summary of daily activity per salesperson:
  - Calls made
  - Emails sent
  - Appointments completed
  - New leads created
  - Leads converted
- Automatic email distribution to managers

#### FR-RPT-006: Scheduled Report Emails
- Configure automated report delivery
- Select recipients and frequency
- Customize report parameters

### 4.8 Task Management

#### FR-TASK-001: Task Creation
- Create tasks/to-dos associated with leads:
  - Task type (Call, Email, Follow-up, Meeting, Other)
  - Due date and time
  - Priority (High, Medium, Low)
  - Assigned to (self or other staff)
  - Notes/description
- Quick task creation from lead profile
- Bulk task creation for multiple leads

#### FR-TASK-002: Task Views
- **My Tasks:** Personal task list for logged-in user
- **Team Tasks:** View tasks for team members (Club Manager+)
- Filter by: status, type, due date, priority, lead
- Sort by: due date, priority, created date
- Overdue task highlighting

#### FR-TASK-003: Task Workflow
- Task status transitions: Open → In Progress → Completed
- Automatic task completion on related action (e.g., call task completed when call logged)
- Recurring tasks (daily, weekly, monthly follow-ups)
- Task reminders via notification
- Snooze/reschedule tasks

### 4.9 UI/UX Behavior & Validation
- Form validation standards: required fields per entity (lead: first name, contact method, marketing source; appointment: lead, type, start/end time; template: subject/body), phone/email formats, max lengths, gender values, timezone-safe date/time inputs.
- Error handling patterns: inline field errors plus toast banner; optimistic actions must show retry UI; failures must surface backend messages when safe.
- Loading/empty states: skeletons for lists/profile panes; empty states with CTA to create/import; pagination with total counts.
- Accessibility: keyboard focus order, ESC to close modals/dropdowns, ARIA labels on inputs/buttons, contrast meeting WCAG 2.1 AA.

### 4.10 Role & Tenant UI Behavior
- Visibility rules: hide/disable actions not permitted by role; Super Admin sees all clubs, Club Manager scoped to assigned clubs, Staff scoped to assigned leads.
- Club switching: header switcher sets active club; all list/detail views refetch using active club; cache per-club lists allowed but must invalidate on switch.
- Route protection: unauthorized routes redirect to login; missing club context prompts selection; 404 route for unknown paths.

### 4.11 Communication Policies
- Rate limits: define per-user/per-club caps for SMS and email to prevent abuse (e.g., 100 SMS/day/user, configurable).
- Attachments: size/type limits (e.g., max 5 MB, images/pdf only); strip disallowed types.
- Third-party fallback: if Aircall/Mailgun/SMS vendor fails, surface non-blocking warnings, queue retries where possible, and log for audit.
- Consent: respect opt-out flags; block send and prompt to update contact method.

### 4.12 Audit & Analytics Events
- Log CRUD on leads, status changes, assignments, communications sent/failed, template changes, automation rule changes, login/logout, role changes, data exports.
- Redact PII in analytics; audit logs retained per data retention policy.

---

## 5. Non-Functional Requirements

### 5.1 Performance

| Metric | Target |
|--------|--------|
| Page Load Time (LCP) | < 2 seconds for primary views |
| API Response Time (p95) | < 500ms for data retrieval |
| API Response Time (p99) | < 1 second |
| Time to Interactive | < 3 seconds on mobile (3G) |

### 5.2 Scalability

- Support 10 initial locations, architected for 100+ locations
- Handle 10,000 concurrent users
- Process 100,000 communications per day
- AWS infrastructure configured for auto-scaling
- Database designed for horizontal scaling

### 5.3 Availability

| Metric | Target |
|--------|--------|
| Uptime | 99.9% (excluding planned maintenance) |
| Recovery Time Objective (RTO) | < 1 hour |
| Recovery Point Objective (RPO) | < 15 minutes |

### 5.4 Usability

- Mobile-first responsive design
- Support for iOS Safari, Android Chrome
- Desktop support for Chrome, Firefox, Safari, Edge (latest 2 versions)
- Accessibility compliance (WCAG 2.1 AA)
- Offline capability for critical functions

### 5.5 Maintainability

- Unit test coverage > 80%
- Integration test coverage for critical paths
- API documentation (OpenAPI/Swagger)
- Code review required for all changes
- CI/CD pipeline for automated testing and deployment

### 5.6 Internationalization

- Support for Australian English (en-AU) initially
- Framework for additional locales
- Timezone-aware date/time handling
- Currency formatting support

### 5.7 Frontend SLOs
- Max initial bundle size: target < 250 KB gzipped for core shell.
- LCP (p75 authenticated): < 2.5s on mid-tier mobile; TTI < 3s on 3G.
- Error budget: < 0.1% UI actions fail without recovery hint; retries use backoff with max 3 attempts for idempotent calls.

### 5.8 Feature Flags & Rollout
- Feature flag system for staged releases (per role/club); dark-launch integrations; kill switches for comm providers.

### 5.9 Retry & Offline
- Standardized retry policy (exponential backoff, jitter) for GET/POST idempotent endpoints; no retry for non-idempotent actions unless explicitly marked.
- Offline-friendly affordances for note-taking and drafts, queued for sync when online (future scope).

---

## 6. Data Model / Entity Overview

### 6.1 Core Entities

```
┌─────────────────────────────────────────────────────────────────┐
│                         ORGANIZATION                             │
├─────────────────────────────────────────────────────────────────┤
│  Id, Name, Subscription, Settings                               │
└─────────────────────────────────────────────────────────────────┘
                                │
                                │ 1:N
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                            CLUB                                  │
├─────────────────────────────────────────────────────────────────┤
│  Id, Name, Email, Phone, Address, City, State, ZipCode,         │
│  Timezone, Locale, WorkingHours, Settings                       │
└─────────────────────────────────────────────────────────────────┘
                                │
                     ┌──────────┴──────────┐
                     │                     │
                     ▼                     ▼
┌─────────────────────────┐    ┌─────────────────────────┐
│         USER            │    │         LEAD            │
├─────────────────────────┤    ├─────────────────────────┤
│  Id, FirstName,         │    │  Id, FirstName,         │
│  LastName, Email,       │    │  LastName, Email,       │
│  Phone, RoleId,         │    │  Phone, Status,         │
│  AircallNumber,         │    │  AssignedUserId,        │
│  Settings               │    │  ClubId, Source,        │
└─────────────────────────┘    │  GymMasterId, Tags      │
         │                     └─────────────────────────┘
         │                                  │
         │ N:M                              │ 1:N
         ▼                                  ▼
┌─────────────────────────┐    ┌─────────────────────────┐
│    USER_CLUB_ACCESS     │    │   COMMUNICATION_LOG     │
├─────────────────────────┤    ├─────────────────────────┤
│  UserId, ClubId         │    │  Id, LeadId, Type,      │
└─────────────────────────┘    │  Content, Timestamp,    │
                               │  Direction, AISummary   │
                               └─────────────────────────┘
```

### 6.2 Entity Definitions

#### Organization
```
Organization {
  Id: UUID (PK)
  Name: string
  SubscriptionTier: string (Basic, Professional, Enterprise)
  SubscriptionStatus: enum (Active, Trial, Suspended, Cancelled)
  BillingEmail: string
  Settings: JSON
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### User
```
User {
  Id: UUID (PK)
  OrganizationId: FK → Organization
  FirstName: string
  LastName: string
  Email: string (unique)
  HashedPassword: string
  Phone: string
  RoleId: FK → Role
  AircallUserId: string
  AircallNumber: string
  Locale: string
  Settings: JSON
  IsActive: boolean
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### Role
```
Role {
  Id: UUID (PK)
  Name: string (SuperAdmin, ClubManager, Staff)
  Permissions: JSON
}
```

#### Club
```
Club {
  Id: UUID (PK)
  OrganizationId: FK → Organization
  Name: string
  Email: string
  Phone: string
  Address: string
  City: string
  State: string
  ZipCode: string
  Country: string
  Timezone: string
  Locale: string
  MailgunDomain: string
  WorkingHours: JSON
  Settings: JSON
  IsActive: boolean
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### LeadStatus (Lookup Table)
```
LeadStatus {
  Id: UUID (PK)
  OrganizationId: FK → Organization (null for system defaults)
  Name: string (New, Contacted, Trial, Appointment Scheduled, Won, Lost Interest, Not Qualified)
  Color: string (hex color for UI display)
  SortOrder: integer
  IsActive: boolean
  IsSystemDefault: boolean
  CreatedAt: timestamp
}
```

#### MarketingSource (Lookup Table)
```
MarketingSource {
  Id: UUID (PK)
  OrganizationId: FK → Organization (null for system defaults)
  Name: string (Website, Referral, Walk-in, Phone-in, Social Media, etc.)
  SortOrder: integer
  IsActive: boolean
  CreatedAt: timestamp
}
```

#### ContactMethod (Lookup Table)
```
ContactMethod {
  Id: UUID (PK)
  OrganizationId: FK → Organization (null for system defaults)
  Name: string (Internet, Walk-in, Phone-in, Referral, Guest Visit, Former Member, etc.)
  SortOrder: integer
  IsActive: boolean
  CreatedAt: timestamp
}
```

#### Lead
```
Lead {
  Id: UUID (PK)
  FirstName: string
  LastName: string
  Email: string
  Phone: string
  StatusId: FK → LeadStatus
  SourceId: FK → MarketingSource
  ContactMethodId: FK → ContactMethod
  AssignedUserId: FK → User
  ClubId: FK → Club
  GymMasterId: string
  Birthday: date
  Gender: string
  OptOutEmail: boolean
  OptOutSMS: boolean
  Notes: text
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### Task
```
Task {
  Id: UUID (PK)
  LeadId: FK → Lead
  AssignedUserId: FK → User
  CreatedByUserId: FK → User
  ClubId: FK → Club
  TaskType: enum (Call, Email, FollowUp, Meeting, Other)
  Title: string
  Description: text
  DueDate: timestamp
  Priority: enum (High, Medium, Low)
  Status: enum (Open, InProgress, Completed, Cancelled)
  CompletedAt: timestamp (nullable)
  IsRecurring: boolean
  RecurrenceRule: string (RRULE format, nullable)
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### CommunicationLog
```
CommunicationLog {
  Id: UUID (PK)
  LeadId: FK → Lead
  UserId: FK → User
  Type: enum (Call, Email, SMS, Note)
  Direction: enum (Inbound, Outbound, Internal)
  Subject: string
  Content: text
  AISummary: text
  Duration: integer (seconds, for calls)
  ExternalId: string (Aircall call ID, etc.)
  Timestamp: timestamp
  CreatedAt: timestamp
}
```

#### Appointment
```
Appointment {
  Id: UUID (PK)
  LeadId: FK → Lead
  UserId: FK → User
  ClubId: FK → Club
  Type: string
  Title: string
  StartTime: timestamp
  EndTime: timestamp
  Notes: text
  Status: enum (Scheduled, Completed, Cancelled, NoShow)
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### EmailTemplate
```
EmailTemplate {
  Id: UUID (PK)
  Name: string
  Subject: string
  HtmlContent: text
  Category: string
  CreatedByUserId: FK → User
  ClubId: FK → Club (null for global)
  IsActive: boolean
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### Tag
```
Tag {
  Id: UUID (PK)
  Name: string
  Color: string
  ClubId: FK → Club (null for global)
}
```

#### LeadTag
```
LeadTag {
  LeadId: FK → Lead (PK)
  TagId: FK → Tag (PK)
}
```

#### AutomationRule
```
AutomationRule {
  Id: UUID (PK)
  Name: string
  TriggerType: string
  TriggerConditions: JSON
  ActionType: string
  ActionConfig: JSON
  ClubId: FK → Club
  IsActive: boolean
  CreatedAt: timestamp
  UpdatedAt: timestamp
}
```

#### RefreshToken
```
RefreshToken {
  Id: UUID (PK)
  TokenHash: string (SHA256 hash of token)
  UserId: FK → User
  DeviceInfo: string (User-Agent)
  IpAddress: string
  ExpiresAt: timestamp
  CreatedAt: timestamp
  RevokedAt: timestamp (nullable)
  ReplacedByTokenId: FK → RefreshToken (nullable, for rotation tracking)
}
```

---

## 7. Integration Requirements

### 7.1 Aircall (Telephony)

| Aspect | Details |
|--------|---------|
| **Purpose** | Phone calls and SMS for sales communication |
| **Authentication** | OAuth 2.0 |
| **Key Features** | - Click-to-call from lead profile<br>- Automatic call logging via webhooks<br>- AI call summaries<br>- Dedicated numbers per salesperson |
| **Webhooks** | call.created, call.ended, call.answered, call.voicemail |
| **API Endpoints** | GET /calls, POST /calls, GET /users |

### 7.2 Mailgun (Transactional Email)

| Aspect | Details |
|--------|---------|
| **Purpose** | Email sending and receiving |
| **Authentication** | API Key |
| **Key Features** | - Send emails via API/SMTP<br>- Inbound email parsing for lead creation<br>- Open/click tracking<br>- Bounce handling |
| **Configuration** | Each club has dedicated domain/subdomain |
| **Webhooks** | delivered, opened, clicked, bounced, complained |

### 7.3 BeeFree.io (Email Editor)

| Aspect | Details |
|--------|---------|
| **Purpose** | Rich HTML email template creation |
| **Integration** | Embed BeeFree editor in settings UI |
| **Output** | Save generated HTML to database |
| **Features** | - Drag-and-drop editor<br>- Mobile-responsive templates<br>- Brand customization |

### 7.4 GymMaster (Gym Management System)

| Aspect | Details |
|--------|---------|
| **Purpose** | Sync member status for conversion tracking |
| **Integration Type** | API or Webhook |
| **Key Features** | - Update lead status to "Won" when member created<br>- Sync member ID to lead profile<br>- Export lead data to GMS |
| **Future** | Commission calculation, membership details |

### 7.5 Integration Architecture

```
                    ┌─────────────────┐
                    │   GymSales      │
                    │   Backend       │
                    └────────┬────────┘
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   Aircall     │   │   Mailgun     │   │  GymMaster    │
│   (Calls)     │   │   (Email)     │   │   (GMS)       │
└───────────────┘   └───────────────┘   └───────────────┘
        │                    │                    │
        └────────────────────┼────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   Webhooks      │
                    │   Queue (SQS)   │
                    └─────────────────┘
```

---

## 8. Security & Compliance

### 8.1 Authentication

#### Password Security
- Passwords hashed with Argon2id algorithm (memory: 64MB, iterations: 3, parallelism: 4)
- Minimum password requirements: 8 characters, mixed case, number, special character
- Password history: prevent reuse of last 5 passwords

#### Access Token (JWT)
| Property | Value |
|----------|-------|
| Algorithm | RS256 (asymmetric) |
| Expiration | 15 minutes |
| Issuer | `https://api.gymsales.com` |
| Audience | `gymsales-client` |

**JWT Payload Claims:**
```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "role": "ClubManager",
  "clubs": ["club-uuid-1", "club-uuid-2"],
  "permissions": ["leads:read", "leads:write", "reports:read"],
  "iat": 1702483200,
  "exp": 1702484100
}
```

#### Refresh Token
| Property | Value |
|----------|-------|
| Format | Opaque token (UUID v4) |
| Expiration | 7 days (default), 30 days ("Remember me") |
| Storage | Database (hashed) |
| Rotation | Single-use, new token on each refresh |

**Refresh Token Database Schema:**
```
RefreshToken {
  Id: UUID (PK)
  TokenHash: string (SHA256)
  UserId: FK → User
  DeviceInfo: string
  IpAddress: string
  ExpiresAt: timestamp
  CreatedAt: timestamp
  RevokedAt: timestamp (nullable)
  ReplacedByTokenId: FK → RefreshToken (nullable)
}
```

#### Security Controls
- Rate limiting on login: 5 attempts per 15 minutes per IP/email
- Rate limiting on token refresh: 10 requests per minute
- Automatic token revocation on: password change, account deactivation, suspicious activity
- Token blacklisting for immediate invalidation when needed

### 8.2 Authorization

- All API endpoints enforce RBAC rules
- Users cannot access data from unassigned clubs
- Audit logging for permission changes
- API key management for integrations

### 8.3 Data Privacy

- All PII encrypted at rest (AWS RDS encryption)
- All data encrypted in transit (TLS 1.2+)
- Data retention policies (configurable per region)
- Support for data export (GDPR right to portability)
- Support for data deletion (GDPR right to erasure)

### 8.4 Audit Logging

Events logged:
- User login/logout
- Lead creation/deletion
- Permission changes
- Bulk actions
- Data exports
- Configuration changes

### 8.5 Compliance Considerations

- Australian Privacy Act compliance
- GDPR readiness (for future expansion)
- Industry-standard security practices
- Regular security audits
- Penetration testing (annual)

### 8.6 Application Security (XSS, Injection, Sanitization)

#### Input Validation & Sanitization
- **Server-side validation:** All inputs validated and sanitized before processing
- **SQL Injection prevention:** Use parameterized queries/ORM (Entity Framework) exclusively
- **NoSQL Injection prevention:** Sanitize any JSON inputs before database operations

#### Cross-Site Scripting (XSS) Prevention
- **HTML Content:** All user-generated content sanitized before storage and rendering
- **BeeFree Editor:** Review and configure to generate safe HTML; strip potentially dangerous elements (script, iframe, object, embed)
- **Template Variables:** Escape all merge field values when rendering email templates
- **Rich Text Fields:** Use server-side HTML sanitization library (e.g., HtmlSanitizer for .NET)
- **Angular Security:** Leverage Angular's built-in XSS protection; avoid `bypassSecurityTrust*` methods unless absolutely necessary

**Allowed HTML Tags (for rich text fields):**
```
Allowed: p, br, strong, em, u, ol, ul, li, h1-h6, a (href only), img (src, alt only), table, tr, td, th, thead, tbody
Blocked: script, iframe, object, embed, form, input, style, link, meta, base, svg (with scripts)
```

#### Content Security Policy (CSP)
```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'unsafe-inline' https://cdn.beefree.io;
  style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
  img-src 'self' data: https: blob:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.gymsales.com wss://api.gymsales.com https://api.aircall.io;
  frame-src https://bee-plugin.getbee.io;
  object-src 'none';
  base-uri 'self';
```

#### File Upload Security
- **Allowed file types:** Images (jpg, png, gif, webp), Documents (pdf) only
- **Max file size:** 5MB per file
- **Validation:** Server-side MIME type validation (not just extension)
- **Storage:** Files stored in S3 with randomized names; original filename stored in metadata
- **Serving:** Files served via signed URLs with expiration

#### API Security
- **Rate limiting:** Applied per endpoint, per user/IP
- **Request size limits:** Max 10MB request body
- **CORS:** Strict origin whitelist (production domains only)
- **CSRF protection:** SameSite cookies + double-submit token for state-changing operations

---

## 9. Success Metrics / KPIs

### 9.1 Business KPIs

| Metric | Target | Measurement |
|--------|--------|-------------|
| Lead-to-Member Conversion Rate | +15% increase within 6 months | Compare pre/post implementation |
| Average Lead Response Time | -50% reduction | Time from lead creation to first contact |
| Sales Staff Productivity | +20% increase | Leads handled per salesperson |
| Revenue per Location | +10% increase | Monthly membership sales |

### 9.2 Product KPIs

| Metric | Target | Measurement |
|--------|--------|-------------|
| Daily Active Users (DAU) | >60% of total users | Unique logins per day |
| Feature Adoption | >70% using email templates | Within 3 months of launch |
| User Satisfaction (NPS) | >40 | Quarterly survey |
| Support Ticket Volume | <5 tickets/user/month | Help desk metrics |

### 9.3 Technical KPIs

| Metric | Target | Measurement |
|--------|--------|-------------|
| Uptime | 99.9% | Monthly availability |
| API Latency (p95) | <500ms | Monitoring system |
| Error Rate | <0.1% | Application logs |
| Deployment Frequency | Weekly | CI/CD pipeline |

---

## 10. Release Phases / Roadmap

### Phase 1: MVP (Core CRM)

**Target:** 1-2 Pilot Locations
**Duration:** 8-12 weeks

**Features:**
- User authentication and login
- Single-location support
- Manual lead creation and management
- Lead list and profile views
- Manual communication logging (notes only)
- Basic contact information management
- Simple dashboard with lead counts

**Success Criteria:**
- 5 users actively using the system
- 100+ leads created
- Positive user feedback on core workflow

### Phase 2: Multi-Location & Integrations

**Target:** 5-10 Locations
**Duration:** 8-10 weeks

**Features:**
- Full multi-location support
- User and role management for Club Managers
- Aircall integration (click-to-call, call logging)
- Email sending via Mailgun
- SMS sending and logging
- Calendar and appointment scheduling
- Basic performance dashboard

**Success Criteria:**
- 50+ users across multiple locations
- 1000+ leads managed
- 500+ calls logged via Aircall

### Phase 3: Automation & Advanced Features

**Target:** 10+ Locations
**Duration:** 6-8 weeks

**Features:**
- BeeFree email template editor
- Auto-lead creation from email
- Automation rules engine
- Appointment reminders
- Advanced reporting suite
- End-of-day reports
- Scheduled report emails

**Success Criteria:**
- 80% of staff using email templates
- 50% reduction in manual data entry
- Manager satisfaction with reporting

### Phase 4: Optimization & Scale

**Target:** 50+ Locations
**Duration:** Ongoing

**Features:**
- GymMaster integration
- Performance optimizations
- Advanced analytics and insights
- Mobile app (native)
- Advanced lead scoring
- AI-powered recommendations

---

## 11. Technical Architecture

### 11.1 Project Structure

| Project | Folder Name | Description |
|---------|-------------|-------------|
| Frontend | `gymsales_frontend` | Angular 19 + TailwindCSS application |
| Backend | `gymsales_backend` | .NET 10 Web API application |

### 11.2 Local Development Setup

**Ports Configuration:**
| Service | Port | Description |
|---------|------|-------------|
| Frontend | 4201 | Angular dev server (`ng serve --port 4201`) |
| Backend API | 5000 | .NET Web API |
| PostgreSQL | 5436 | Docker container (mapped from 5432) |
| pgAdmin | 5051 | Database management UI |
| Redis | 6380 | Cache (optional for local dev) |

**Docker Compose Services:**
```yaml
# Start with: docker-compose up -d
services:
  postgres:
    image: postgres:16-alpine
    container_name: gymsales-postgres
    ports:
      - "5436:5432"
    environment:
      POSTGRES_DB: gymsales
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres_dev_password
```

**Connection Strings (Local Development):**
```
PostgreSQL: Host=localhost;Port=5436;Database=gymsales;Username=postgres;Password=postgres_dev_password
```

### 11.3 Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | Angular 19, TailwindCSS |
| Backend | .NET 10 Web API |
| Database | PostgreSQL (AWS RDS) |
| Hosting | AWS ECS Fargate (API), Vercel (Frontend) |
| Cache | Redis (ElastiCache) |
| Queue | AWS SQS |
| File Storage | AWS S3 |
| Real-time | SignalR |
| Monitoring | CloudWatch, Application Insights |
| CI/CD | GitHub Actions |

### 11.4 Architecture Diagram

```
                                  ┌─────────────────┐
                                  │     Vercel      │
                                  │   (Frontend)    │
                                  └────────┬────────┘
                                           │
                                           │ HTTPS
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        AWS Cloud                                 │
│  ┌─────────────────┐        ┌─────────────────┐                │
│  │   CloudFront    │───────▶│   API Gateway   │                │
│  │     (CDN)       │        └────────┬────────┘                │
│  └─────────────────┘                 │                          │
│                                      ▼                          │
│                           ┌─────────────────┐                   │
│                           │   ECS Fargate   │                   │
│                           │  (.NET 10 API)   │                   │
│                           └────────┬────────┘                   │
│                                    │                            │
│          ┌─────────────────────────┼─────────────────────────┐  │
│          │                         │                         │  │
│          ▼                         ▼                         ▼  │
│  ┌───────────────┐        ┌───────────────┐        ┌───────────┐│
│  │  PostgreSQL   │        │     Redis     │        │    S3     ││
│  │   (RDS)       │        │ (ElastiCache) │        │ (Files)   ││
│  └───────────────┘        └───────────────┘        └───────────┘│
│                                    │                            │
│                                    ▼                            │
│                           ┌───────────────┐                     │
│                           │     SQS       │                     │
│                           │   (Queues)    │                     │
│                           └───────────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

### 11.5 API Design Principles

- RESTful API design
- JSON request/response format
- API versioning (v1, v2)
- Consistent error responses
- Pagination for list endpoints
- Rate limiting per client

---

## 12. Appendix

### 12.1 Glossary

| Term | Definition |
|------|------------|
| **Lead** | A potential customer who has expressed interest in gym membership |
| **Club** | A physical gym location |
| **Conversion** | When a lead becomes a paying gym member |
| **GMS** | Gym Management System (e.g., GymMaster) |

### 12.2 References

- [Angular Documentation](https://angular.io/docs)
- [TailwindCSS Documentation](https://tailwindcss.com/docs)
- [Aircall API Documentation](https://developer.aircall.io/)
- [Mailgun API Documentation](https://documentation.mailgun.com/)
- [BeeFree SDK Documentation](https://docs.beefree.io/)

### 12.3 Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-12-13 | Product Team | Initial draft |

### 12.4 Demo/Seed Plan
- Provide pilot seed data (users, clubs, leads, templates) for demos and automated tests; document fixture format (JSON/CSV) and import script.
- Include at least: 2 clubs, 3 roles, 20 leads with varied statuses/sources, 5 templates (email/SMS), 3 automation rules, 3 appointments.

---

## 13. Frontend-Backend Contract Additions

### 13.1 Expanded API Contract

#### Auth Endpoints
- `POST /api/v1/auth/login`
  - **Request**: `{ "email": "user@example.com", "password": "password123", "rememberMe": true }`
  - **Response (Success)**: `200 OK` - Sets `HttpOnly` refresh token cookie.
    ```json
    {
      "accessToken": "ey...",
      "user": {
        "id": "user-uuid",
        "firstName": "Emily",
        "lastName": "Jones",
        "email": "user@example.com",
        "role": "Staff",
        "clubs": [
          { "id": "club-uuid-1", "name": "Macquarie Park" },
          { "id": "club-uuid-2", "name": "Thornleigh" }
        ]
      }
    }
    ```
- `POST /api/v1/auth/refresh`
  - **Request**: (No body, uses `HttpOnly` cookie)
  - **Response (Success)**: `200 OK` - Sets new `HttpOnly` cookie.
    ```json
    { "accessToken": "ey..." }
    ```
- `POST /api/v1/auth/logout`
  - **Response**: `204 No Content`

#### Lead Endpoints
- `GET /api/v1/leads`
  - **Query Params**: `clubId`, `status`, `source`, `assigneeId`, `page`, `pageSize`, `sortBy`, `sortOrder`, `search`
  - **Response**: `200 OK`
    ```json
    {
      "totalCount": 128,
      "page": 1,
      "pageSize": 25,
      "items": [
        {
          "id": "lead-uuid",
          "firstName": "John",
          "lastName": "Doe",
          "status": "New",
          "salesperson": { "id": "user-uuid", "name": "Emily Jones" },
          "source": "Website",
          "phone": "+61412345678"
        }
      ]
    }
    ```
- `POST /api/v1/leads`
  - **Request Body**: `{ "firstName": "Jane", "lastName": "Doe", "email": "jane@example.com", "phone": "04...", "clubId": "club-uuid", "source": "Referral", "contactMethod": "Phone", "assignedUserId": "user-uuid" }`
  - **Response**: `201 Created` with the new lead object.

- `GET /api/v1/leads/{id}`
  - **Response**: `200 OK`
    ```json
    {
      "id": "lead-uuid",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "phone": "+61412345678",
      "address": "123 Main St",
      "status": "Contacted",
      "source": "Website",
      "assignedTo": { "id": "user-uuid", "name": "Emily Jones" },
      "mostRecentEnquiry": "2025-12-10T10:00:00Z",
      "tags": ["Urgent", "VIP"],
      "stats": { "callAttempts": 2, "spokeTo": 1, "sms": 3, "email": 5 }
    }
    ```

- `PATCH /api/v1/leads/{id}`
  - **Request Body**: `{ "status": "Appointment Scheduled" }` or `{ "assignedUserId": "new-user-uuid" }`
  - **Response**: `200 OK` with the updated lead object.

#### Communication Endpoints
- `GET /api/v1/leads/{id}/timeline`
  - **Query Params**: `page`, `pageSize`, `type` (Call, Email, SMS, Note)
  - **Response**: `200 OK`
    ```json
    {
      "totalCount": 42,
      "items": [
        {
          "id": "comm-log-uuid",
          "type": "Call",
          "direction": "Outbound",
          "title": "Call with John",
          "content": "Discussed membership options.",
          "aiSummary": "User was interested in the premium package.",
          "user": { "id": "user-uuid", "name": "Emily Jones" },
          "timestamp": "2025-12-13T14:30:00Z"
        }
      ]
    }
    ```
- `POST /api/v1/leads/{id}/notes`
  - **Request Body**: `{ "content": "Follow up next week." }`
  - **Response**: `201 Created` with the new communication log entry.

- `POST /api/v1/leads/{id}/emails`
    - **Request Body**: `{ "templateId": "template-uuid", "subject": "Your Gym Enquiry", "body": "...", "attachments": [...] }`
    - **Response**: `202 Accepted`

#### Task Endpoints
- `GET /api/v1/tasks`
  - **Query Params**: `clubId`, `assigneeId`, `status`, `type`, `dueDateFrom`, `dueDateTo`, `leadId`, `page`, `pageSize`
  - **Response**: `200 OK` with paginated task list
- `POST /api/v1/tasks`
  - **Request Body**: `{ "leadId": "...", "taskType": "Call", "title": "...", "dueDate": "...", "priority": "High" }`
  - **Response**: `201 Created`
- `PATCH /api/v1/tasks/{id}`
  - **Request Body**: `{ "status": "Completed" }` or `{ "dueDate": "..." }`
  - **Response**: `200 OK`

#### Settings/Lookup Endpoints (Super Admin)
- `GET /api/v1/settings/lead-statuses`
  - **Response**: `200 OK` - Array of `{ "id": "...", "name": "New", "color": "#4CAF50", "sortOrder": 1, "isActive": true }`
- `POST /api/v1/settings/lead-statuses`
  - **Request Body**: `{ "name": "Custom Status", "color": "#FF5722", "sortOrder": 10 }`
  - **Response**: `201 Created`
- `PATCH /api/v1/settings/lead-statuses/{id}`
  - **Request Body**: `{ "name": "Updated Name", "isActive": false }`
  - **Response**: `200 OK`

- `GET /api/v1/settings/marketing-sources`
- `POST /api/v1/settings/marketing-sources`
- `PATCH /api/v1/settings/marketing-sources/{id}`

- `GET /api/v1/settings/contact-methods`
- `POST /api/v1/settings/contact-methods`
- `PATCH /api/v1/settings/contact-methods/{id}`

- `GET /api/v1/settings/appointment-types`
- `POST /api/v1/settings/appointment-types`
- `PATCH /api/v1/settings/appointment-types/{id}`

#### Lead Merge Endpoint
- `POST /api/v1/leads/merge`
  - **Request Body**: `{ "primaryLeadId": "uuid-to-keep", "secondaryLeadId": "uuid-to-merge" }`
  - **Response**: `200 OK` with merged lead object
  - **Permissions**: Club Manager and above

#### Calendar Sync Endpoints
- `GET /api/v1/users/{id}/calendar-connections`
  - **Response**: List of connected external calendars
- `POST /api/v1/users/{id}/calendar-connections/google`
  - Initiates OAuth flow for Google Calendar
- `POST /api/v1/users/{id}/calendar-connections/outlook`
  - Initiates OAuth flow for Microsoft Outlook
- `DELETE /api/v1/users/{id}/calendar-connections/{connectionId}`
  - Disconnects external calendar

### 13.2 Client State & Caching Strategy
- State store: Angular signals or ngrx (choose and document). Normalize entities (leads, users, clubs, templates).
- Data fetching: stale-while-revalidate for lists, pessimistic updates for destructive actions; cache keyed by club and filters.
- Invalidation: on create/update/delete, invalidate relevant list/detail caches; on club switch, drop non-shared caches.
- Global error boundary for API failures with retry; centralized toast service for success/error/info.

### 13.3 Validation & UX Rules
- Enforce field constraints from FR 4.9; block submission until valid; display inline errors and summary toast.
- Disable submit while saving; show spinner; on success, optimistic UI update then reconcile with server response.
- Keyboard support: Tab/Shift+Tab for focus traversal; Enter submits primary action; ESC closes modals/dropdowns.

### 13.4 Role & Tenant Scoping
- All API calls include active club context (header or query). Staff must not see unassigned leads; managers limited to their clubs.
- UI hides menu items not permitted; buttons disabled with tooltip explaining required role.

### 13.5 Communications Policies & Limits
- Client enforces daily send caps from server-configured limits; surface remaining quota.
- Respect opt-out flags; block send with clear error; provide link to edit contact preferences.
- Attachment rules: enforce size/type before upload; show progress and failure reasons.

### 13.6 Audit, Analytics & Logging
- Frontend emits analytics events: lead_view, lead_update, status_change, comm_send_attempt/success/fail, appointment_create/update, template_use.
- Audit log writes happen server-side; client supplies traceId/requestId for correlation.

### 13.7 Data Lifecycle & Retention
- Retention defaults: communications 24 months, audits 12 months, tokens per security policy; configurable per region.
- Export/delete flows: frontend initiates data export/erasure requests; show status and delivery channel.

### 13.8 Demo/Seed Data (Client)
- Provide mock API layer for offline demo mirroring the above contracts; enable via feature flag.
- Include fixtures for leads, templates, automation rules, appointments to support UI prototyping without backend.

---
## 14. Real-time Events (SignalR)

The backend will use SignalR to push real-time updates to connected clients. This is essential for a collaborative environment where multiple users may be working with the same data.

### 14.1 Hubs
- **`NotificationsHub`**: A generic hub for broadcasting events to users.

### 14.2 Connection Scoping & Groups

To ensure data isolation in a multi-tenant environment and optimize performance:

- **Club-based Groups:** On connection, users are added to SignalR groups based on their accessible `clubId`s
  ```csharp
  // Server-side example
  foreach (var clubId in user.AccessibleClubIds)
  {
      await Groups.AddToGroupAsync(Context.ConnectionId, $"club_{clubId}");
  }
  ```
- **User-specific Group:** Each user is also added to a personal group for direct notifications
  ```csharp
  await Groups.AddToGroupAsync(Context.ConnectionId, $"user_{userId}");
  ```
- **Event Broadcasting:** Events are published to specific groups, not broadcast globally
  ```csharp
  // Publish lead update only to users with access to that club
  await Clients.Group($"club_{clubId}").SendAsync("LeadUpdated", payload);
  ```

### 14.3 Client-side Events (Server to Client)

Clients will listen for these events to update their UI in real-time without needing to poll for changes.

| Event Name | Payload | Description |
|------------|---------|-------------|
| **`LeadCreated`** | `{ "leadId": "...", "clubId": "..." }` | A new lead has been created. Clients should invalidate their lead list cache. |
| **`LeadUpdated`** | `{ "leadId": "...", "changedProperties": ["status", "assignedTo"] }` | An existing lead has been updated. Clients should update the specific lead in their store. |
| **`LeadDeleted`** | `{ "leadId": "..." }` | A lead has been deleted. |
| **`LeadsMerged`** | `{ "primaryLeadId": "...", "mergedLeadId": "..." }` | Two leads have been merged. Clients should remove the merged lead and refresh the primary. |
| **`CommunicationLogged`** | `{ "leadId": "...", "communicationLog": { ... } }` | A new communication (call, email, SMS, note) has been logged for a lead. Clients should update the lead's timeline. |
| **`AppointmentChanged`** | `{ "appointmentId": "...", "status": "Created/Updated/Deleted" }` | An appointment has been created, updated or deleted. Clients should refresh their calendar view. |
| **`TaskChanged`** | `{ "taskId": "...", "status": "Created/Updated/Completed/Deleted" }` | A task has been changed. Clients should refresh their task list. |
| **`NotificationReceived`** | `{ "type": "info/warning/error", "message": "Your report is ready for download." }` | A general notification for the user. Displayed as a toast. |
| **`UserPermissionsChanged`** | `{ "userId": "...", "reason": "role_changed/club_access_changed" }` | User's permissions have changed. Client should immediately refresh the access token via `/api/auth/refresh` to get updated JWT claims. Sent to user-specific group only. |
| **`ForceLogout`** | `{ "reason": "account_deactivated/password_changed/security_event" }` | User must log out immediately. Client should clear tokens and redirect to login. |

### 14.4 Handling Stale JWT Permissions

The JWT access token contains user permissions and club access, which is cached for up to 15 minutes. For security-sensitive changes, the following flow ensures immediate permission updates:

1. **Admin changes user's role or club access** → Backend saves changes to database
2. **Backend sends `UserPermissionsChanged` event** to the affected user's personal group
3. **Client receives event** → Immediately calls `/api/auth/refresh` to get new JWT with updated claims
4. **Client replaces access token** → UI updates to reflect new permissions

This ensures permission changes take effect within seconds rather than waiting for token expiration.

---

## 15. Frontend Implementation Notes

This section contains observations from reviewing the current frontend codebase and suggestions for further development.

### 15.1 Current Frontend Structure

**Technology Stack:**
- Angular 19.2 (Standalone Components)
- TypeScript 5.7
- Tailwind CSS 4.1.14
- ngx-quill 28.0.1 (Rich text editor)
- RxJS 7.8

**Routing Structure (11 routes):**
| Route | Component | Description |
|-------|-----------|-------------|
| `/` | HomeComponent | News feed & dashboard |
| `/performance` | PerformanceComponent | Performance metrics |
| `/people` | PeopleComponent | Lead list view |
| `/people/:id` | ProfileDetailComponent | Lead profile detail |
| `/calendar` | CalendarComponent | Calendar views |
| `/calendar/today` | TodayComponent | Today's tasks & appointments |
| `/reports/next_call` | NextCallComponent | Next call report |
| `/reports/lead_statuses` | ReportsComponent | Lead status report |
| `/reports/end_of_day` | EndOfDayComponent | End of day report |
| `/companies/:slug` | CompanySettingsComponent | Club settings (16 tabs) |

### 15.2 Implemented Page Features

#### Home Page (`/`)
- News feed with activity items (email, SMS, calls, status updates)
- People metrics cards (leads, enquiries, tours, sales)
- Activity metrics cards (calls, SMS, emails, appointments)
- KPI dashboard with 5 KPI cards showing actual vs target with trend bars
- Sales funnel visualization (Tour → Trial → Sale → Former Member)
- Pie chart: Leads by contact method (Internet, Walk-in, Phone-in, Referral, Guest Visit, Former Member, Other)
- Pie chart: Leads by marketing source (Unallocated, Internet, Inbound, Referral, Local Referral, Free Pass, Meta Ads)

#### Performance Page (`/performance`)
- Club summary metrics (4 KPIs with color coding)
- New leads breakdown by source
- Contact-to-appointment metrics
- Appointment sales data (appointments, buybacks, show-up ratio, sales, close ratio)
- Walk-in sales data
- Referral tracking (total sales, referrals, referrals per sale)

#### People Page (`/people`)
- Lead list with columns: Name, Status, Salesperson, Source, Phone
- Multi-select functionality (select all, individual)
- Total count display
- Navigation to profile detail

#### Profile Detail Page (`/people/:id`)
- Contact information with quick actions (Call, SMS, Email)
- Membership info panel (assigned to, status, activity stats)
- Activity history timeline with pagination
- Tag management (add/remove)
- Export to Gymmaster link (UI only)
- Add referrals link (UI only)
- **Modals:**
  - Edit Person Modal (all lead fields: name, email, phones, assigned to, contact method, source, tags, birthday, gender, GymMaster ID, email/SMS opt-out toggles)
  - New Call Modal (call type, scheduling, outcome tracking)
  - New ToDo Modal (summary, description, scheduling)
  - New Email Modal (template selection, Quill editor, scheduling)

**Profile Detail - Missing Components (Not Yet Implemented):**
| Component | Priority | PRD Reference | Description |
|-----------|----------|---------------|-------------|
| **New SMS Modal** | High | FR-COMM-003 | Modal for composing and sending SMS with template selection |
| **New Event/Appointment Modal** | High | FR-CAL-001 | Modal for scheduling appointments linked to this lead |
| **Appointments Section** | High | FR-LEAD-005 | Display past and upcoming appointments with this lead |
| **Aircall AI Summary** | Medium | FR-COMM-001 | Display AI-generated call summaries in timeline |
| **Timeline Filter** | Medium | FR-COMM-004 | Functional filter by communication type (Call, Email, SMS, Note) |
| **Pin to Top** | Low | FR-COMM-004 | Pin important timeline items to top of list |
| **Referral Management** | Low | - | Add and track referrals from this lead |
| **Export to Gymmaster** | Low | FR-CLUB-003 | Functional export/sync with GymMaster system |
| **Activity Section** | Low | - | Show recent activities summary (currently shows "No recent activity") |

#### Calendar Page (`/calendar`)
- **Month View:** Grid calendar with appointment badges
- **Week View:** 7-day grid with hourly time slots (10am-7pm), unavailable slot visualization
- **Day View:** Hourly schedule with event duration display, color-coded legend
- **Per User View:** Side-by-side staff schedules (43 users)
- Legend with 9 appointment type categories (Booking, Confirmed, Did Not Show, Trial, Sale, No Sale, Personal, Non-Sales Appointment, Ignite Membership Appointment)

#### Today Page (`/calendar/today`)
- Task filters with counts: Overdue (110), Today, Tomorrow, Next seven days, Future (15)
- Appointment filters: Overdue, Today, Tomorrow
- Expandable task cards with activity logs (SMS/call/appointment events)
- Checkbox completion tracking

#### Next Call Report (`/reports/next_call`)
- Columns: Name, Days since entered, Spoken to, Unsuccessful calls, Emails, SMS, Days since last call, Contacts in last 4 hours

#### Lead Status Report (`/reports/lead_statuses`)
- Summary table by contact method with conversion metrics
- Detailed lead list with activity counts and next action field

#### End of Day Report (`/reports/end_of_day`)
- New leads by source (Today, This Week, This Month)
- Activity metrics (calls, SMS, emails, spoken to)
- Appointments booked by category (A1, A2, A3)
- Booked appointments completed (sales, trials, show ratio, close ratio)
- Walk-ins completed
- Uncompleted tasks breakdown
- Future appointments summary

#### Company Settings Page (`/companies/:slug`) - 16 Tabs
| Tab | Features |
|-----|----------|
| **General** | Company info, email config, notification preferences, locale/timezone, working hours, appointment settings |
| **Users** | User list with roles, search, filter (active/inactive), New User Modal |
| **Templates** | SMS/Email templates, type filter, New Template Modal with merge fields |
| **Automated Items** | Workflow automation, rules engine, scheduling, New Automated Item Modal |
| **Scheduler** | Appointment reminders, Report email scheduling |
| **Custom Forms** | (Empty - future feature) |
| **Tags** | Tag list with usage count (19 predefined tags) |
| **Inbound Emails** | Email entries with status (new/duplicate) |
| **Calls** | Call logs with duration, status, direction filters |
| **Appointment Categories** | A1, A2, A3 categories with ordering |
| **Secondary Sale Types** | Additional sale types (e.g., Personal Training) |
| **KPI** | KPI definitions and formulas |
| **Monthly Sales Targets** | Target entries with daily distribution |
| **Marketing Sources** | (Empty - future feature) |
| **System Integration** | 12 fitness systems (Gymmaster enabled, ABC Fitness, ASF, etc.) |
| **Sign-In App Settings** | Branding (colors, logo), legal text, form fields, custom CSS |

### 15.3 Shared Layout Component
- Top navigation bar with main menu
- Club selector dropdown (switches between locations)
- Profile dropdown with user settings modal
- Quick-add new person tooltip/modal
- User settings modal with tabs: Advanced, Working Time, Site Access

### 15.4 Routing Improvements Needed
- Company settings routes are hardcoded (`/companies/macquarie-park`). Should be dynamic: `/company-settings/:id`
- Consider adding route guards for role-based access control

### 15.5 Missing UI Components
The following components are implied by the PRD but not yet implemented:

| Component | Priority | Description |
|-----------|----------|-------------|
| **Login Page** | High | Email/password form with "Remember me" option |
| **Password Reset Page** | High | Request reset form + set new password form |
| **User Profile Page** | Medium | Personal settings, change password, notification preferences |
| **Super Admin Dashboard** | Medium | Multi-club overview, system-wide metrics, user management |
| **Bulk Action UI** | Medium | Bulk SMS/email/tag/reassign interface for People page |
| **Email Inbox View** | Low | View and manage inbound emails for lead creation |

### 15.6 Backend Integration Requirements
- Create Angular services for each API domain (AuthService, LeadService, CalendarService, etc.)
- Implement HTTP interceptor for JWT token management and refresh
- Replace all hardcoded mock data with API calls
- Add loading states, error handling, and retry logic
- Implement SignalR client for real-time updates (LeadCreated, LeadUpdated, AppointmentChanged, etc.)

### 15.7 Form Validation Implementation
Forms should implement validation rules from FR-4.9:
- Lead: First Name (required), Contact Method (required), Marketing Source (required)
- Appointment: Lead (required), Type (required), Start/End Time (required)
- Template: Subject (required for email), Body (required)
- Phone format: Australian mobile (+61 4XX XXX XXX)
- Email format: Standard RFC 5322

### 15.8 State Management Recommendation
- Use Angular Signals for component-level state
- Consider NgRx or a lightweight store for:
  - Current user and authentication state
  - Active club context
  - Lead list cache (keyed by club + filters)
  - Normalized entity cache (leads, users, templates)

---

## 16. Frontend-Backend Data Mapping

This section maps frontend UI elements to their corresponding API endpoints.

### 16.1 Page-to-Endpoint Mapping

| Page | Primary Endpoints |
|------|-------------------|
| Home | `GET /api/v1/dashboard/news-feed`, `GET /api/v1/dashboard/metrics`, `GET /api/v1/dashboard/kpis` |
| Performance | `GET /api/v1/reports/performance?clubId=...` |
| People | `GET /api/v1/leads?clubId=...&status=...&page=...` |
| Profile Detail | `GET /api/v1/leads/{id}`, `GET /api/v1/leads/{id}/timeline` |
| Calendar | `GET /api/v1/appointments?clubId=...&startDate=...&endDate=...&view=...` |
| Today | `GET /api/v1/tasks?clubId=...&filter=...`, `GET /api/v1/appointments?date=today` |
| Next Call | `GET /api/v1/reports/next-call?clubId=...` |
| Lead Statuses | `GET /api/v1/reports/lead-statuses?clubId=...&dateRange=...` |
| End of Day | `GET /api/v1/reports/end-of-day?clubId=...&date=...` |
| Company Settings | `GET /api/v1/clubs/{id}/settings`, `GET /api/v1/clubs/{id}/users`, etc. |

### 16.2 Modal-to-Endpoint Mapping

| Modal | Endpoint |
|-------|----------|
| New Person | `POST /api/v1/leads` |
| Edit Person | `PATCH /api/v1/leads/{id}` |
| New Call | `POST /api/v1/leads/{id}/calls` |
| New ToDo | `POST /api/v1/leads/{id}/tasks` |
| New Email | `POST /api/v1/leads/{id}/emails` |
| New User | `POST /api/v1/clubs/{clubId}/users` |
| New Template | `POST /api/v1/templates` |
| New Automated Item | `POST /api/v1/automation-rules` |

---

*This document is subject to change as the product evolves. All stakeholders should be notified of significant changes.*
