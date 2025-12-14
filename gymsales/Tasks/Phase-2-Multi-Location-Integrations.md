# Phase 2: Multi-Location & Integrations

**Last Updated:** 2025-12-14

**Reference PRD:** `/Users/edwaldhe/Documents/project/gymsales/PRD.md` - Section 10, Phase 2

---

## Overview

Phase 2 extends the MVP to support multiple locations and integrates key communication platforms (Aircall, Mailgun, SMS). This phase enables sales staff to make calls, send emails, and track all communications in a unified timeline.

**Target:** 5-10 Locations
**Success Criteria:**
- 50+ users across multiple locations
- 1000+ leads managed
- 500+ calls logged via Aircall

---

## 1. Backend - Multi-Location Support

### 1.1 Enhanced Club Management

- [ ] **1.1.1** Update club access control
  - [ ] Ensure all queries filter by user's accessible clubs
  - [ ] Add club context to all API requests
  - [ ] Implement club-switching API endpoint

- [ ] **1.1.2** Update authorization middleware
  - [ ] Validate club access on every request
  - [ ] Add `X-Club-Id` header support
  - [ ] Return 403 for unauthorized club access

- [ ] **1.1.3** Create multi-club user management
  - [ ] Support assigning users to multiple clubs
  - [ ] Track primary club per user
  - [ ] Club-specific role assignments

### 1.2 User Management (Club Manager Level)

- [ ] **1.2.1** Create UserService
  - [ ] GetUsersForClubAsync
  - [ ] CreateUserAsync (with club assignment)
  - [ ] UpdateUserAsync
  - [ ] DeactivateUserAsync
  - [ ] InviteUserAsync (send email invitation)

- [ ] **1.2.2** Create User DTOs
  - [ ] UserResponse DTO
  - [ ] UserListItemDto
  - [ ] CreateUserRequest DTO
  - [ ] UpdateUserRequest DTO
  - [ ] InviteUserRequest DTO

- [ ] **1.2.3** Create UsersController
  - [ ] GET `/api/v1/clubs/{clubId}/users` - List club users
  - [ ] GET `/api/v1/users/{id}` - Get user details
  - [ ] POST `/api/v1/clubs/{clubId}/users` - Create/invite user
  - [ ] PUT `/api/v1/users/{id}` - Update user
  - [ ] POST `/api/v1/users/{id}/deactivate` - Deactivate user
  - [ ] POST `/api/v1/users/{id}/reactivate` - Reactivate user

- [ ] **1.2.4** Implement user invitation flow
  - [ ] Generate invitation token
  - [ ] Send invitation email
  - [ ] Accept invitation endpoint
  - [ ] Set password on accept

### 1.3 Unit Tests - Multi-Location

- [ ] **1.3.1** Club access tests
  - [ ] Test user can only access assigned clubs
  - [ ] Test SuperAdmin can access all clubs
  - [ ] Test unauthorized club returns 403
  - [ ] Test club context is enforced on all operations

- [ ] **1.3.2** UserService tests
  - [ ] Test GetUsersForClubAsync returns only club users
  - [ ] Test CreateUserAsync creates user with club assignment
  - [ ] Test DeactivateUserAsync revokes all tokens
  - [ ] Test InviteUserAsync sends email

### 1.4 Integration Tests - Multi-Location

- [ ] **1.4.1** Multi-club API tests
  - [ ] Test club switching updates context
  - [ ] Test leads are scoped to active club
  - [ ] Test cross-club lead access is blocked

- [ ] **1.4.2** User management API tests
  - [ ] Test GET /clubs/{id}/users returns club users
  - [ ] Test POST /clubs/{id}/users creates user
  - [ ] Test user invitation flow works end-to-end

---

## 2. Backend - Aircall Integration

### 2.1 Aircall Configuration

- [ ] **2.1.1** Set up Aircall integration
  - [ ] Register app with Aircall
  - [ ] Configure OAuth 2.0 credentials
  - [ ] Store API keys securely

- [ ] **2.1.2** Create Aircall settings
  - [ ] Add Aircall settings to User entity (AircallUserId, AircallNumber)
  - [ ] Create Aircall configuration per organization
  - [ ] Store webhook secret

### 2.2 Aircall Service

- [ ] **2.2.1** Create IAircallService interface
  ```csharp
  public interface IAircallService
  {
      Task<AircallCall> InitiateCallAsync(string fromUserId, string toPhoneNumber);
      Task<AircallCall> GetCallAsync(string callId);
      Task<IEnumerable<AircallUser>> GetUsersAsync();
      Task ProcessWebhookAsync(AircallWebhookPayload payload);
  }
  ```

- [ ] **2.2.2** Implement AircallService
  - [ ] Implement HTTP client for Aircall API
  - [ ] Handle OAuth token management
  - [ ] Implement click-to-call functionality
  - [ ] Implement call retrieval

- [ ] **2.2.3** Create Aircall DTOs
  - [ ] AircallCallResponse
  - [ ] AircallWebhookPayload
  - [ ] AircallUserDto
  - [ ] InitiateCallRequest

### 2.3 Aircall Webhooks

- [ ] **2.3.1** Create webhook endpoint
  - [ ] POST `/api/v1/webhooks/aircall` - Receive Aircall webhooks

- [ ] **2.3.2** Implement webhook handlers
  - [ ] Handle `call.created` event
  - [ ] Handle `call.ended` event
  - [ ] Handle `call.answered` event
  - [ ] Handle `call.voicemail` event

- [ ] **2.3.3** Log calls to CommunicationLog
  - [ ] Create call entry when call starts
  - [ ] Update with duration when call ends
  - [ ] Store AI summary if available
  - [ ] Link to correct lead (match by phone number)

### 2.4 Aircall Controller

- [ ] **2.4.1** Create call endpoints
  - [ ] POST `/api/v1/leads/{id}/calls` - Initiate call to lead
  - [ ] GET `/api/v1/calls/{callId}` - Get call details
  - [ ] GET `/api/v1/users/{id}/aircall-info` - Get user's Aircall info

### 2.5 Unit Tests - Aircall

- [ ] **2.5.1** AircallService tests
  - [ ] Test InitiateCallAsync calls Aircall API
  - [ ] Test GetCallAsync retrieves call
  - [ ] Test webhook validation
  - [ ] Test call logging creates CommunicationLog entry

- [ ] **2.5.2** Webhook handler tests
  - [ ] Test call.created creates log entry
  - [ ] Test call.ended updates duration
  - [ ] Test call.answered updates status
  - [ ] Test phone number matching finds correct lead

### 2.6 Integration Tests - Aircall

- [ ] **2.6.1** Call initiation tests
  - [ ] Test POST /leads/{id}/calls initiates call
  - [ ] Test call appears in lead timeline
  - [ ] Test call is logged with correct user

- [ ] **2.6.2** Webhook integration tests
  - [ ] Test webhook creates call log
  - [ ] Test webhook signature validation
  - [ ] Test duplicate webhook handling

---

## 3. Backend - Email Integration (Mailgun)

### 3.1 Mailgun Configuration

- [ ] **3.1.1** Set up Mailgun
  - [ ] Create Mailgun account/domain
  - [ ] Configure API keys
  - [ ] Set up club-specific sending domains

- [ ] **3.1.2** Create email settings
  - [ ] Add MailgunDomain to Club entity
  - [ ] Store API keys in configuration
  - [ ] Configure webhook endpoints

### 3.2 Email Service

- [ ] **3.2.1** Create IEmailService interface
  ```csharp
  public interface IEmailService
  {
      Task<EmailResult> SendEmailAsync(SendEmailRequest request);
      Task<EmailResult> SendTemplatedEmailAsync(SendTemplatedEmailRequest request);
      Task ProcessWebhookAsync(MailgunWebhookPayload payload);
  }
  ```

- [ ] **3.2.2** Implement EmailService
  - [ ] Send emails via Mailgun API
  - [ ] Handle attachments
  - [ ] Track sending status
  - [ ] Log emails to CommunicationLog

- [ ] **3.2.3** Create Email DTOs
  - [ ] SendEmailRequest
  - [ ] SendTemplatedEmailRequest
  - [ ] EmailResult
  - [ ] MailgunWebhookPayload

### 3.3 Email Templates

- [ ] **3.3.1** Create EmailTemplate entity (if not done in Phase 1)
  - [ ] Id, Name, Subject, HtmlContent
  - [ ] Category, CreatedByUserId, ClubId
  - [ ] IsActive, CreatedAt, UpdatedAt

- [ ] **3.3.2** Implement template service
  - [ ] GetTemplatesForClubAsync
  - [ ] GetTemplateByIdAsync
  - [ ] CreateTemplateAsync
  - [ ] UpdateTemplateAsync
  - [ ] DeleteTemplateAsync

- [ ] **3.3.3** Implement template variable substitution
  - [ ] Replace `{{first_name}}`, `{{last_name}}`, etc.
  - [ ] Replace `{{club_name}}`, `{{club_address}}`
  - [ ] Support custom variables

### 3.4 Mailgun Webhooks

- [ ] **3.4.1** Create webhook endpoint
  - [ ] POST `/api/v1/webhooks/mailgun` - Receive Mailgun webhooks

- [ ] **3.4.2** Implement webhook handlers
  - [ ] Handle `delivered` event
  - [ ] Handle `opened` event
  - [ ] Handle `clicked` event
  - [ ] Handle `bounced` event
  - [ ] Handle `complained` event

- [ ] **3.4.3** Update email status in CommunicationLog
  - [ ] Track delivery status
  - [ ] Track open/click events
  - [ ] Handle bounces

### 3.5 Email Controller

- [ ] **3.5.1** Create email endpoints
  - [ ] POST `/api/v1/leads/{id}/emails` - Send email to lead
  - [ ] GET `/api/v1/templates` - List email templates
  - [ ] GET `/api/v1/templates/{id}` - Get template
  - [ ] POST `/api/v1/templates` - Create template
  - [ ] PUT `/api/v1/templates/{id}` - Update template
  - [ ] DELETE `/api/v1/templates/{id}` - Delete template

### 3.6 Unit Tests - Email

- [ ] **3.6.1** EmailService tests
  - [ ] Test SendEmailAsync calls Mailgun API
  - [ ] Test SendTemplatedEmailAsync substitutes variables
  - [ ] Test email logging creates CommunicationLog entry
  - [ ] Test attachment handling

- [ ] **3.6.2** Template service tests
  - [ ] Test GetTemplatesForClubAsync returns club templates
  - [ ] Test variable substitution works correctly
  - [ ] Test template CRUD operations

- [ ] **3.6.3** Webhook handler tests
  - [ ] Test delivered event updates status
  - [ ] Test opened event records tracking
  - [ ] Test bounced event handles failure

### 3.7 Integration Tests - Email

- [ ] **3.7.1** Email sending tests
  - [ ] Test POST /leads/{id}/emails sends email
  - [ ] Test email appears in lead timeline
  - [ ] Test template usage works

- [ ] **3.7.2** Template API tests
  - [ ] Test GET /templates returns templates
  - [ ] Test POST /templates creates template
  - [ ] Test template deletion

---

## 4. Backend - SMS Integration

### 4.1 SMS Configuration

- [ ] **4.1.1** Choose SMS provider
  - [ ] Evaluate Twilio, Plivo, or Aircall SMS
  - [ ] Configure API credentials
  - [ ] Set up phone numbers

- [ ] **4.1.2** Create SMS settings
  - [ ] Store SMS API credentials
  - [ ] Configure per-club phone numbers
  - [ ] Set up webhook endpoints

### 4.2 SMS Service

- [ ] **4.2.1** Create ISmsService interface
  ```csharp
  public interface ISmsService
  {
      Task<SmsResult> SendSmsAsync(SendSmsRequest request);
      Task<SmsResult> SendTemplatedSmsAsync(SendTemplatedSmsRequest request);
      Task ProcessWebhookAsync(SmsWebhookPayload payload);
  }
  ```

- [ ] **4.2.2** Implement SmsService
  - [ ] Send SMS via provider API
  - [ ] Track delivery status
  - [ ] Log SMS to CommunicationLog
  - [ ] Handle opt-out checking

- [ ] **4.2.3** Create SMS DTOs
  - [ ] SendSmsRequest
  - [ ] SendTemplatedSmsRequest
  - [ ] SmsResult
  - [ ] SmsWebhookPayload

### 4.3 SMS Templates

- [ ] **4.3.1** Create SmsTemplate entity
  - [ ] Id, Name, Content, Category
  - [ ] ClubId, IsActive, CreatedAt

- [ ] **4.3.2** Implement SMS template service
  - [ ] GetSmsTemplatesAsync
  - [ ] CreateSmsTemplateAsync
  - [ ] UpdateSmsTemplateAsync
  - [ ] DeleteSmsTemplateAsync

- [ ] **4.3.3** Character count validation
  - [ ] Enforce SMS character limits
  - [ ] Handle multi-part SMS

### 4.4 SMS Controller

- [ ] **4.4.1** Create SMS endpoints
  - [ ] POST `/api/v1/leads/{id}/sms` - Send SMS to lead
  - [ ] GET `/api/v1/sms-templates` - List SMS templates
  - [ ] POST `/api/v1/sms-templates` - Create SMS template
  - [ ] PUT `/api/v1/sms-templates/{id}` - Update SMS template
  - [ ] DELETE `/api/v1/sms-templates/{id}` - Delete SMS template

### 4.5 Unit Tests - SMS

- [ ] **4.5.1** SmsService tests
  - [ ] Test SendSmsAsync calls provider API
  - [ ] Test SendTemplatedSmsAsync substitutes variables
  - [ ] Test SMS logging creates CommunicationLog entry
  - [ ] Test opt-out checking blocks send

- [ ] **4.5.2** SMS template tests
  - [ ] Test template CRUD operations
  - [ ] Test character count validation
  - [ ] Test variable substitution

### 4.6 Integration Tests - SMS

- [ ] **4.6.1** SMS sending tests
  - [ ] Test POST /leads/{id}/sms sends SMS
  - [ ] Test SMS appears in lead timeline
  - [ ] Test opt-out prevents sending

---

## 5. Backend - Calendar & Appointments

### 5.1 Appointment Entity

- [ ] **5.1.1** Create/Update Appointment entity
  ```csharp
  public class Appointment
  {
      public Guid Id { get; set; }
      public Guid LeadId { get; set; }
      public Guid UserId { get; set; }
      public Guid ClubId { get; set; }
      public string Type { get; set; }
      public string? Title { get; set; }
      public DateTime StartTime { get; set; }
      public DateTime EndTime { get; set; }
      public string? Notes { get; set; }
      public AppointmentStatus Status { get; set; }
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
  }
  ```

- [ ] **5.1.2** Create AppointmentType lookup table
  - [ ] Tour, Consultation, Trial, Follow-up

- [ ] **5.1.3** Create Appointment DTOs
  - [ ] AppointmentResponse
  - [ ] AppointmentListItemDto
  - [ ] CreateAppointmentRequest
  - [ ] UpdateAppointmentRequest

### 5.2 Appointment Service

- [ ] **5.2.1** Implement AppointmentService
  - [ ] GetAppointmentsAsync (filtered by date range, user, club)
  - [ ] GetAppointmentByIdAsync
  - [ ] CreateAppointmentAsync
  - [ ] UpdateAppointmentAsync
  - [ ] CancelAppointmentAsync
  - [ ] CompleteAppointmentAsync

- [ ] **5.2.2** Implement availability checking
  - [ ] Check user working hours
  - [ ] Check for conflicting appointments
  - [ ] Check max bookings per time slot

- [ ] **5.2.3** Implement calendar views
  - [ ] Day view: appointments for specific date
  - [ ] Week view: appointments for week
  - [ ] Month view: appointments for month
  - [ ] Per-user view: side-by-side staff schedules

### 5.3 Appointment Controller

- [ ] **5.3.1** Create AppointmentsController
  - [ ] GET `/api/v1/appointments` - List appointments with filters
  - [ ] GET `/api/v1/appointments/{id}` - Get appointment details
  - [ ] POST `/api/v1/appointments` - Create appointment
  - [ ] PUT `/api/v1/appointments/{id}` - Update appointment
  - [ ] POST `/api/v1/appointments/{id}/cancel` - Cancel appointment
  - [ ] POST `/api/v1/appointments/{id}/complete` - Mark as completed
  - [ ] GET `/api/v1/users/{id}/availability` - Get user availability

### 5.4 Unit Tests - Appointments

- [ ] **5.4.1** AppointmentService tests
  - [ ] Test GetAppointmentsAsync returns filtered results
  - [ ] Test CreateAppointmentAsync creates appointment
  - [ ] Test availability check prevents conflicts
  - [ ] Test CancelAppointmentAsync updates status
  - [ ] Test CompleteAppointmentAsync updates status

- [ ] **5.4.2** Availability tests
  - [ ] Test working hours are respected
  - [ ] Test conflicting appointments blocked
  - [ ] Test max bookings enforced

### 5.5 Integration Tests - Appointments

- [ ] **5.5.1** Appointment API tests
  - [ ] Test GET /appointments returns filtered list
  - [ ] Test POST /appointments creates appointment
  - [ ] Test PUT /appointments/{id} updates appointment
  - [ ] Test appointment conflicts return error

---

## 6. Backend - Basic Performance Dashboard

### 6.1 Performance Metrics Service

- [ ] **6.1.1** Implement PerformanceService
  - [ ] GetPerformanceMetricsAsync
  - [ ] GetLeadsBySourceAsync
  - [ ] GetConversionMetricsAsync
  - [ ] GetStaffPerformanceAsync

- [ ] **6.1.2** Create Performance DTOs
  - [ ] PerformanceMetricsResponse
  - [ ] LeadsBySourceDto
  - [ ] ConversionMetricsDto
  - [ ] StaffPerformanceDto

### 6.2 Performance Controller

- [ ] **6.2.1** Create PerformanceController
  - [ ] GET `/api/v1/reports/performance` - Get performance metrics
  - [ ] GET `/api/v1/reports/performance/staff` - Get staff comparison

### 6.3 Unit Tests - Performance

- [ ] **6.3.1** PerformanceService tests
  - [ ] Test GetPerformanceMetricsAsync calculates correctly
  - [ ] Test GetLeadsBySourceAsync groups correctly
  - [ ] Test GetConversionMetricsAsync calculates rates

### 6.4 Integration Tests - Performance

- [ ] **6.4.1** Performance API tests
  - [ ] Test GET /reports/performance returns metrics
  - [ ] Test metrics are scoped to club

---

## 7. Backend - SignalR Real-time Updates

### 7.1 SignalR Setup

- [ ] **7.1.1** Configure SignalR
  - [ ] Install Microsoft.AspNetCore.SignalR
  - [ ] Add SignalR services to DI
  - [ ] Configure hub endpoints

- [ ] **7.1.2** Create NotificationsHub
  ```csharp
  public class NotificationsHub : Hub
  {
      public override async Task OnConnectedAsync()
      {
          // Add user to club-specific groups
      }

      public override async Task OnDisconnectedAsync(Exception? exception)
      {
          // Remove from groups
      }
  }
  ```

### 7.2 Implement Real-time Events

- [ ] **7.2.1** Create event publisher service
  - [ ] Publish LeadCreated event
  - [ ] Publish LeadUpdated event
  - [ ] Publish CommunicationLogged event
  - [ ] Publish AppointmentChanged event

- [ ] **7.2.2** Implement connection scoping
  - [ ] Add users to club-specific groups
  - [ ] Add users to personal groups
  - [ ] Broadcast events to appropriate groups

### 7.3 Unit Tests - SignalR

- [ ] **7.3.1** Event publisher tests
  - [ ] Test events published to correct groups
  - [ ] Test event payloads are correct

### 7.4 Integration Tests - SignalR

- [ ] **7.4.1** SignalR connection tests
  - [ ] Test client can connect
  - [ ] Test client receives events
  - [ ] Test club scoping works

---

## 8. Frontend - Multi-Location Support

### 8.1 Club Selector Enhancement

- [ ] **8.1.1** Update ClubService
  - [ ] Load clubs from API
  - [ ] Store active club in state
  - [ ] Persist club selection

- [ ] **8.1.2** Update club selector component
  - [ ] Show all user's clubs
  - [ ] Display club name and location
  - [ ] Handle club switching

- [ ] **8.1.3** Implement data refresh on club change
  - [ ] Clear cached data
  - [ ] Reload current view data
  - [ ] Update URL/state

### 8.2 User Management Page

- [ ] **8.2.1** Create UserListComponent
  - [ ] Display club users in table
  - [ ] Filter by status (active/inactive)
  - [ ] Search by name/email
  - [ ] Role display

- [ ] **8.2.2** Create NewUserModal
  - [ ] First Name, Last Name, Email
  - [ ] Role dropdown
  - [ ] Club assignment (multi-select)
  - [ ] Send invitation option

- [ ] **8.2.3** Create EditUserModal
  - [ ] Edit user details
  - [ ] Change role
  - [ ] Update club assignments
  - [ ] Deactivate/reactivate

### 8.3 Unit Tests - Multi-Location Frontend

- [ ] **8.3.1** ClubService tests
  - [ ] Test loads clubs from API
  - [ ] Test stores active club
  - [ ] Test club switch triggers refresh

- [ ] **8.3.2** User management tests
  - [ ] Test user list loads
  - [ ] Test create user modal
  - [ ] Test edit user modal

---

## 9. Frontend - Communication Features

### 9.1 Call Integration

- [ ] **9.1.1** Create CallService
  - [ ] initiateCall() - Start call via Aircall
  - [ ] getCallDetails() - Get call info

- [ ] **9.1.2** Update Call Modal
  - [ ] Click-to-call button
  - [ ] Call status display
  - [ ] Call outcome selection
  - [ ] Notes field

- [ ] **9.1.3** Update timeline for calls
  - [ ] Display call entries
  - [ ] Show call duration
  - [ ] Show AI summary (if available)

### 9.2 Email Integration

- [ ] **9.2.1** Create EmailService
  - [ ] sendEmail() - Send email to lead
  - [ ] getTemplates() - Get email templates
  - [ ] createTemplate() - Create template
  - [ ] updateTemplate() - Update template

- [ ] **9.2.2** Update Email Modal
  - [ ] Template selector dropdown
  - [ ] Subject field
  - [ ] Rich text editor (Quill)
  - [ ] Preview mode
  - [ ] Send/Schedule buttons

- [ ] **9.2.3** Update timeline for emails
  - [ ] Display email entries
  - [ ] Show subject and preview
  - [ ] Show delivery status
  - [ ] Show open/click tracking

### 9.3 SMS Integration

- [ ] **9.3.1** Create SmsService
  - [ ] sendSms() - Send SMS to lead
  - [ ] getSmsTemplates() - Get SMS templates

- [ ] **9.3.2** Create SMS Modal
  - [ ] Template selector
  - [ ] Message textarea
  - [ ] Character count display
  - [ ] Send button

- [ ] **9.3.3** Update timeline for SMS
  - [ ] Display SMS entries
  - [ ] Show message content
  - [ ] Show delivery status

### 9.4 Unit Tests - Communication Frontend

- [ ] **9.4.1** CallService tests
  - [ ] Test initiateCall calls API
  - [ ] Test call details retrieval

- [ ] **9.4.2** EmailService tests
  - [ ] Test sendEmail calls API
  - [ ] Test template loading

- [ ] **9.4.3** SmsService tests
  - [ ] Test sendSms calls API
  - [ ] Test opt-out checking

---

## 10. Frontend - Calendar Page

### 10.1 Calendar Service

- [ ] **10.1.1** Create CalendarService
  - [ ] getAppointments() - Fetch appointments for date range
  - [ ] getAppointment() - Fetch single appointment
  - [ ] createAppointment() - Create appointment
  - [ ] updateAppointment() - Update appointment
  - [ ] cancelAppointment() - Cancel appointment

### 10.2 Update Calendar Views

- [ ] **10.2.1** Connect month view to API
  - [ ] Load appointments for month
  - [ ] Display appointment badges
  - [ ] Handle click to view details

- [ ] **10.2.2** Connect week view to API
  - [ ] Load appointments for week
  - [ ] Display in time slots
  - [ ] Show unavailable slots

- [ ] **10.2.3** Connect day view to API
  - [ ] Load appointments for day
  - [ ] Display with duration
  - [ ] Color coding by type

- [ ] **10.2.4** Connect per-user view to API
  - [ ] Load appointments for all staff
  - [ ] Side-by-side display
  - [ ] Filtered by date

### 10.3 Appointment Modal

- [ ] **10.3.1** Create AppointmentModal
  - [ ] Lead selector (search)
  - [ ] Type dropdown
  - [ ] Date/time pickers
  - [ ] Duration selector
  - [ ] Staff assignment
  - [ ] Notes field

- [ ] **10.3.2** Implement availability checking
  - [ ] Show unavailable times
  - [ ] Prevent double-booking
  - [ ] Warning for conflicts

### 10.4 Unit Tests - Calendar Frontend

- [ ] **10.4.1** CalendarService tests
  - [ ] Test getAppointments calls API
  - [ ] Test createAppointment calls API
  - [ ] Test date range handling

- [ ] **10.4.2** Calendar component tests
  - [ ] Test month view renders appointments
  - [ ] Test week view renders appointments
  - [ ] Test appointment creation

---

## 11. Frontend - Real-time Updates

### 11.1 SignalR Client

- [ ] **11.1.1** Create SignalRService
  - [ ] Connect to hub
  - [ ] Handle reconnection
  - [ ] Subscribe to events

- [ ] **11.1.2** Implement event handlers
  - [ ] LeadCreated - Add to list
  - [ ] LeadUpdated - Update in store
  - [ ] CommunicationLogged - Update timeline
  - [ ] AppointmentChanged - Update calendar

### 11.2 Real-time UI Updates

- [ ] **11.2.1** Update lead list for real-time
  - [ ] Add new leads to list
  - [ ] Update existing leads
  - [ ] Remove deleted leads

- [ ] **11.2.2** Update timeline for real-time
  - [ ] Add new communications
  - [ ] Update communication status

- [ ] **11.2.3** Update calendar for real-time
  - [ ] Add new appointments
  - [ ] Update existing appointments
  - [ ] Remove cancelled appointments

### 11.3 Unit Tests - Real-time

- [ ] **11.3.1** SignalRService tests
  - [ ] Test connection established
  - [ ] Test event subscription
  - [ ] Test reconnection handling

---

## 12. Frontend - Settings Pages

### 12.1 Template Management

- [ ] **12.1.1** Connect Templates tab to API
  - [ ] Load email templates
  - [ ] Load SMS templates
  - [ ] Create/edit/delete templates

- [ ] **12.1.2** Template editor improvements
  - [ ] Merge field insertion
  - [ ] Preview with sample data
  - [ ] Rich text for email

### 12.2 User Settings

- [ ] **12.2.1** Connect Users tab to API
  - [ ] Load club users
  - [ ] Create/invite users
  - [ ] Edit user roles
  - [ ] Deactivate users

### 12.3 Unit Tests - Settings

- [ ] **12.3.1** Settings component tests
  - [ ] Test template management
  - [ ] Test user management

---

## 13. E2E Tests - Phase 2

### 13.1 Multi-Location E2E Tests

- [ ] **13.1.1** Club switching
  - [ ] Login as multi-club user
  - [ ] Switch between clubs
  - [ ] Verify data changes per club
  - [ ] Verify lead isolation

- [ ] **13.1.2** User management
  - [ ] Navigate to settings > users
  - [ ] Create new user
  - [ ] Verify user appears in list
  - [ ] Edit user role
  - [ ] Deactivate user

### 13.2 Communication E2E Tests

- [ ] **13.2.1** Make a call
  - [ ] Navigate to lead profile
  - [ ] Click call button
  - [ ] Verify call initiates
  - [ ] Log call outcome
  - [ ] Verify call in timeline

- [ ] **13.2.2** Send email
  - [ ] Navigate to lead profile
  - [ ] Click email button
  - [ ] Select template
  - [ ] Customize message
  - [ ] Send email
  - [ ] Verify email in timeline

- [ ] **13.2.3** Send SMS
  - [ ] Navigate to lead profile
  - [ ] Click SMS button
  - [ ] Enter message
  - [ ] Send SMS
  - [ ] Verify SMS in timeline

- [ ] **13.2.4** Opt-out handling
  - [ ] Set lead as opted out of SMS
  - [ ] Try to send SMS
  - [ ] Verify blocked with message

### 13.3 Calendar E2E Tests

- [ ] **13.3.1** Create appointment
  - [ ] Navigate to calendar
  - [ ] Click to create appointment
  - [ ] Fill in details
  - [ ] Save appointment
  - [ ] Verify on calendar

- [ ] **13.3.2** Edit appointment
  - [ ] Click on existing appointment
  - [ ] Change time
  - [ ] Save changes
  - [ ] Verify updated

- [ ] **13.3.3** Cancel appointment
  - [ ] Click on appointment
  - [ ] Click cancel
  - [ ] Confirm cancellation
  - [ ] Verify removed from calendar

- [ ] **13.3.4** View modes
  - [ ] Switch to month view
  - [ ] Switch to week view
  - [ ] Switch to day view
  - [ ] Verify data displays correctly

### 13.4 Template E2E Tests

- [ ] **13.4.1** Create email template
  - [ ] Navigate to settings > templates
  - [ ] Click new template
  - [ ] Fill in details
  - [ ] Save template
  - [ ] Verify in list

- [ ] **13.4.2** Use email template
  - [ ] Navigate to lead profile
  - [ ] Open email modal
  - [ ] Select template
  - [ ] Verify fields populated
  - [ ] Send email

### 13.5 Real-time E2E Tests

- [ ] **13.5.1** Real-time lead updates
  - [ ] Open app in two browsers
  - [ ] Create lead in one
  - [ ] Verify appears in other immediately

- [ ] **13.5.2** Real-time communication updates
  - [ ] View lead profile in two browsers
  - [ ] Add note in one
  - [ ] Verify appears in other immediately

---

## Quick Reference - Files to Create/Modify

### Backend Files
| File | Description |
|------|-------------|
| `GymSales.Infrastructure/Services/AircallService.cs` | Aircall integration |
| `GymSales.Infrastructure/Services/EmailService.cs` | Mailgun integration |
| `GymSales.Infrastructure/Services/SmsService.cs` | SMS integration |
| `GymSales.Infrastructure/Services/AppointmentService.cs` | Appointment service |
| `GymSales.API/Controllers/UsersController.cs` | User management |
| `GymSales.API/Controllers/AppointmentsController.cs` | Appointments |
| `GymSales.API/Controllers/TemplatesController.cs` | Templates |
| `GymSales.API/Hubs/NotificationsHub.cs` | SignalR hub |

### Frontend Files
| File | Description |
|------|-------------|
| `src/app/core/services/call.service.ts` | Call service |
| `src/app/core/services/email.service.ts` | Email service |
| `src/app/core/services/sms.service.ts` | SMS service |
| `src/app/core/services/calendar.service.ts` | Calendar service |
| `src/app/core/services/signalr.service.ts` | SignalR client |
| `src/app/pages/calendar/*` | Calendar updates |
| `src/app/pages/profile-detail/*` | Communication updates |

---

**Last Review Date:** 2025-12-14
**Status:** Ready for implementation
