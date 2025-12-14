# Pre-Production E2E Tests - Comprehensive Checklist

**Last Updated:** 2025-12-14

**Reference PRD:** `/Users/edwaldhe/Documents/project/gymsales/PRD.md`

---

## Overview

This document contains a comprehensive set of end-to-end tests to be executed before each production deployment. These tests cover all critical user flows, cross-functional features, edge cases, and security scenarios. All tests must pass before the release is approved for production.

**Purpose:** Final validation before production release
**Scope:** All features across all phases
**Environment:** Staging environment with production-like data

---

## Test Environment Requirements

### Prerequisites
- [ ] Staging environment deployed with latest build
- [ ] Database seeded with test data (100+ leads, 10+ users, 3+ clubs)
- [ ] All third-party integrations configured (Aircall, Mailgun, SMS, GymMaster)
- [ ] Test accounts created for each role (SuperAdmin, ClubManager, Staff)
- [ ] Browser testing tools ready (Playwright/Cypress)
- [ ] Mobile devices ready for testing (iOS + Android)

### Test Data Setup
- [ ] Organization with 3 clubs (Macquarie Park, Thornleigh, Hornsby)
- [ ] 10 users across different roles
- [ ] 100+ leads with varied statuses and sources
- [ ] 50+ communication log entries
- [ ] 20+ appointments (past and future)
- [ ] 10+ email templates and 5+ SMS templates
- [ ] 5+ automation rules
- [ ] Task data (overdue, today, future)

---

## 1. Authentication & Authorization Tests

### 1.1 Login Flow
- [ ] **AUTH-001** Valid login with correct credentials
  - [ ] Enter valid email and password
  - [ ] Submit login form
  - [ ] Verify redirect to dashboard
  - [ ] Verify user name displayed in header
  - [ ] Verify access token stored correctly

- [ ] **AUTH-002** Login with "Remember me" enabled
  - [ ] Check "Remember me" checkbox
  - [ ] Login successfully
  - [ ] Close browser completely
  - [ ] Reopen browser and navigate to app
  - [ ] Verify still logged in

- [ ] **AUTH-003** Login with "Remember me" disabled
  - [ ] Uncheck "Remember me" checkbox
  - [ ] Login successfully
  - [ ] Close browser completely
  - [ ] Reopen browser and navigate to app
  - [ ] Verify redirected to login

- [ ] **AUTH-004** Invalid email format
  - [ ] Enter invalid email (no @, invalid domain)
  - [ ] Verify validation error shown
  - [ ] Verify login button disabled

- [ ] **AUTH-005** Invalid credentials
  - [ ] Enter valid email with wrong password
  - [ ] Submit login form
  - [ ] Verify error message "Invalid credentials"
  - [ ] Verify still on login page

- [ ] **AUTH-006** Inactive user login
  - [ ] Attempt login with deactivated account
  - [ ] Verify error message "Account is deactivated"
  - [ ] Verify cannot access any pages

- [ ] **AUTH-007** Rate limiting
  - [ ] Attempt login with wrong password 6 times
  - [ ] Verify rate limit message shown
  - [ ] Wait 15 minutes
  - [ ] Verify can attempt login again

### 1.2 Logout Flow
- [ ] **AUTH-008** Logout from header menu
  - [ ] Click user menu
  - [ ] Click logout
  - [ ] Verify redirected to login page
  - [ ] Verify cannot access protected routes
  - [ ] Verify access token removed

- [ ] **AUTH-009** Session expiration
  - [ ] Login and wait for access token to expire (15 min)
  - [ ] Verify automatic token refresh occurs
  - [ ] Verify user remains logged in

- [ ] **AUTH-010** Refresh token expiration
  - [ ] Login without "Remember me"
  - [ ] Wait for refresh token to expire (7 days in test env: use accelerated timeout)
  - [ ] Verify redirected to login
  - [ ] Verify cannot refresh session

### 1.3 Password Recovery
- [ ] **AUTH-011** Request password reset
  - [ ] Click "Forgot password" link
  - [ ] Enter valid email
  - [ ] Submit form
  - [ ] Verify success message shown
  - [ ] Verify email received (check test inbox)

- [ ] **AUTH-012** Reset password with valid token
  - [ ] Click link in reset email
  - [ ] Enter new password (meeting complexity)
  - [ ] Confirm password
  - [ ] Submit form
  - [ ] Verify success message
  - [ ] Verify can login with new password

- [ ] **AUTH-013** Reset password with expired token
  - [ ] Use expired reset link (24+ hours old)
  - [ ] Verify error message "Token expired"
  - [ ] Verify prompted to request new reset

### 1.4 Authorization - Role-Based Access
- [ ] **AUTH-014** SuperAdmin full access
  - [ ] Login as SuperAdmin
  - [ ] Verify can see all menu items
  - [ ] Verify can access all clubs
  - [ ] Verify can access system settings
  - [ ] Verify can manage all users

- [ ] **AUTH-015** ClubManager scoped access
  - [ ] Login as ClubManager
  - [ ] Verify only sees assigned clubs in selector
  - [ ] Verify cannot see other clubs' data
  - [ ] Verify cannot access SuperAdmin settings
  - [ ] Verify can manage club users

- [ ] **AUTH-016** Staff limited access
  - [ ] Login as Staff
  - [ ] Verify only sees assigned leads
  - [ ] Verify cannot access user management
  - [ ] Verify cannot access settings
  - [ ] Verify can see own performance only

- [ ] **AUTH-017** Direct URL access denied
  - [ ] Login as Staff
  - [ ] Attempt to navigate directly to /settings/users
  - [ ] Verify redirected or access denied message

- [ ] **AUTH-018** API authorization
  - [ ] Make API call with Staff token to admin endpoint
  - [ ] Verify 403 Forbidden response

---

## 2. Multi-Location & Club Management Tests

### 2.1 Club Switching
- [ ] **CLUB-001** View available clubs
  - [ ] Login as multi-club user
  - [ ] Click club selector dropdown
  - [ ] Verify only assigned clubs shown
  - [ ] Verify current club highlighted

- [ ] **CLUB-002** Switch clubs
  - [ ] Click different club in selector
  - [ ] Verify club name updates in header
  - [ ] Verify lead list refreshes
  - [ ] Verify shows new club's leads
  - [ ] Verify dashboard metrics refresh

- [ ] **CLUB-003** Data isolation between clubs
  - [ ] Note leads in Club A
  - [ ] Switch to Club B
  - [ ] Verify leads are different
  - [ ] Switch back to Club A
  - [ ] Verify original leads shown

- [ ] **CLUB-004** Create lead in specific club
  - [ ] Switch to Club A
  - [ ] Create new lead
  - [ ] Switch to Club B
  - [ ] Verify lead NOT in Club B
  - [ ] Switch to Club A
  - [ ] Verify lead IS in Club A

### 2.2 User Management
- [ ] **USER-001** View users list (ClubManager)
  - [ ] Navigate to Settings > Users
  - [ ] Verify can see users in assigned clubs only
  - [ ] Verify can filter by status
  - [ ] Verify can search by name

- [ ] **USER-002** Create new user
  - [ ] Click "New User"
  - [ ] Fill in user details
  - [ ] Select role
  - [ ] Assign to club(s)
  - [ ] Save user
  - [ ] Verify user appears in list
  - [ ] Verify invitation email sent (check test inbox)

- [ ] **USER-003** Edit user
  - [ ] Click on existing user
  - [ ] Change user name
  - [ ] Change role
  - [ ] Save changes
  - [ ] Verify changes persisted

- [ ] **USER-004** Deactivate user
  - [ ] Click on existing user
  - [ ] Click "Deactivate"
  - [ ] Confirm action
  - [ ] Verify user shows as inactive
  - [ ] Verify user cannot login

- [ ] **USER-005** Reactivate user
  - [ ] Filter to show inactive users
  - [ ] Click on inactive user
  - [ ] Click "Reactivate"
  - [ ] Verify user shows as active
  - [ ] Verify user can login again

---

## 3. Lead Management Tests

### 3.1 Lead List
- [ ] **LEAD-001** View lead list
  - [ ] Navigate to People page
  - [ ] Verify leads displayed in table
  - [ ] Verify all columns visible (Name, Status, Salesperson, Source, Phone)
  - [ ] Verify total count displayed

- [ ] **LEAD-002** Paginate lead list
  - [ ] Navigate to page 2
  - [ ] Verify different leads shown
  - [ ] Navigate back to page 1
  - [ ] Verify original leads shown
  - [ ] Change page size
  - [ ] Verify more/fewer leads shown

- [ ] **LEAD-003** Filter by status
  - [ ] Select status filter "New"
  - [ ] Verify only "New" leads shown
  - [ ] Select "Contacted"
  - [ ] Verify only "Contacted" leads shown
  - [ ] Clear filter
  - [ ] Verify all leads shown

- [ ] **LEAD-004** Filter by source
  - [ ] Select source filter "Website"
  - [ ] Verify only Website leads shown
  - [ ] Clear filter
  - [ ] Verify all leads shown

- [ ] **LEAD-005** Filter by assignee
  - [ ] Select specific salesperson
  - [ ] Verify only their leads shown
  - [ ] Clear filter

- [ ] **LEAD-006** Search leads
  - [ ] Enter partial name in search
  - [ ] Verify matching leads shown
  - [ ] Enter email in search
  - [ ] Verify matching leads shown
  - [ ] Enter phone in search
  - [ ] Verify matching leads shown

- [ ] **LEAD-007** Sort leads
  - [ ] Click column header to sort
  - [ ] Verify leads reorder
  - [ ] Click again to reverse sort
  - [ ] Verify reverse order

### 3.2 Lead Creation
- [ ] **LEAD-008** Create lead with minimum fields
  - [ ] Click "New Person"
  - [ ] Enter First Name, Last Name
  - [ ] Select Contact Method
  - [ ] Select Marketing Source
  - [ ] Save lead
  - [ ] Verify lead created
  - [ ] Verify lead in list

- [ ] **LEAD-009** Create lead with all fields
  - [ ] Click "New Person"
  - [ ] Fill all fields (name, email, phone, birthday, gender, etc.)
  - [ ] Add tags
  - [ ] Add notes
  - [ ] Save lead
  - [ ] Verify all fields saved correctly

- [ ] **LEAD-010** Create lead validation
  - [ ] Try to save without First Name
  - [ ] Verify validation error
  - [ ] Try to save without Contact Method
  - [ ] Verify validation error
  - [ ] Try to save with invalid email format
  - [ ] Verify validation error

- [ ] **LEAD-011** Create lead with duplicate detection
  - [ ] Create lead with email X
  - [ ] Try to create another lead with email X
  - [ ] Verify duplicate warning shown
  - [ ] Can proceed or cancel

### 3.3 Lead Profile
- [ ] **LEAD-012** View lead profile
  - [ ] Click on lead in list
  - [ ] Verify navigates to profile page
  - [ ] Verify all contact info displayed
  - [ ] Verify stats displayed (calls, emails, SMS)
  - [ ] Verify tags displayed
  - [ ] Verify timeline displayed

- [ ] **LEAD-013** Edit lead
  - [ ] Click "Edit" on profile
  - [ ] Change lead name
  - [ ] Change status
  - [ ] Save changes
  - [ ] Verify changes reflected in profile
  - [ ] Verify status change in timeline

- [ ] **LEAD-014** Add tags to lead
  - [ ] Open edit modal
  - [ ] Add new tag
  - [ ] Save
  - [ ] Verify tag displayed
  - [ ] Remove tag
  - [ ] Verify tag removed

- [ ] **LEAD-015** Delete lead
  - [ ] Open edit modal
  - [ ] Click "Delete"
  - [ ] Confirm deletion
  - [ ] Verify redirected to list
  - [ ] Verify lead no longer in list

### 3.4 Lead Timeline
- [ ] **LEAD-016** View timeline entries
  - [ ] Navigate to lead profile
  - [ ] Verify timeline shows entries
  - [ ] Verify entries in chronological order
  - [ ] Verify different types displayed (notes, calls, emails)

- [ ] **LEAD-017** Paginate timeline
  - [ ] Scroll to bottom of timeline
  - [ ] Verify "Load more" or infinite scroll
  - [ ] Load more entries
  - [ ] Verify older entries shown

- [ ] **LEAD-018** Filter timeline
  - [ ] Select "Calls" filter
  - [ ] Verify only calls shown
  - [ ] Select "Emails" filter
  - [ ] Verify only emails shown
  - [ ] Clear filter

- [ ] **LEAD-019** Add note to timeline
  - [ ] Click "Add Note"
  - [ ] Enter note content
  - [ ] Save note
  - [ ] Verify note appears in timeline immediately

### 3.5 Bulk Operations
- [ ] **LEAD-020** Select multiple leads
  - [ ] Check checkbox for multiple leads
  - [ ] Verify bulk action toolbar appears
  - [ ] Verify count of selected leads shown

- [ ] **LEAD-021** Select all leads
  - [ ] Click "Select All" checkbox
  - [ ] Verify all visible leads selected
  - [ ] Uncheck "Select All"
  - [ ] Verify all deselected

- [ ] **LEAD-022** Bulk tag assignment
  - [ ] Select multiple leads
  - [ ] Click "Add Tags"
  - [ ] Select tag(s)
  - [ ] Apply
  - [ ] Verify tag added to all selected leads

- [ ] **LEAD-023** Bulk reassignment
  - [ ] Select multiple leads
  - [ ] Click "Reassign"
  - [ ] Select new salesperson
  - [ ] Apply
  - [ ] Verify leads reassigned

---

## 4. Communication Tests

### 4.1 Call Integration (Aircall)
- [ ] **CALL-001** Initiate call from lead profile
  - [ ] Navigate to lead with phone number
  - [ ] Click "Call" button
  - [ ] Verify call initiated in Aircall
  - [ ] Verify call appears in timeline

- [ ] **CALL-002** Call logging via webhook
  - [ ] Complete a call in Aircall
  - [ ] Verify call logged in GymSales
  - [ ] Verify duration recorded
  - [ ] Verify AI summary displayed (if available)

- [ ] **CALL-003** Call outcome tracking
  - [ ] After call, open call log
  - [ ] Select outcome (Spoke, Voicemail, No Answer)
  - [ ] Add notes
  - [ ] Save
  - [ ] Verify outcome saved

### 4.2 Email Integration
- [ ] **EMAIL-001** Send email with template
  - [ ] Open email modal on lead
  - [ ] Select email template
  - [ ] Verify fields populated
  - [ ] Verify merge tags replaced
  - [ ] Send email
  - [ ] Verify email in timeline
  - [ ] Verify email received (check test inbox)

- [ ] **EMAIL-002** Send email without template
  - [ ] Open email modal on lead
  - [ ] Enter subject manually
  - [ ] Compose email in editor
  - [ ] Send email
  - [ ] Verify sent successfully

- [ ] **EMAIL-003** Email with attachments
  - [ ] Open email modal
  - [ ] Attach file (PDF, image)
  - [ ] Verify file attached
  - [ ] Send email
  - [ ] Verify attachment in email (check test inbox)

- [ ] **EMAIL-004** Email delivery tracking
  - [ ] Send email
  - [ ] Wait for delivery
  - [ ] Verify "Delivered" status in timeline
  - [ ] Open email in test inbox
  - [ ] Verify "Opened" status updates

- [ ] **EMAIL-005** Email to opted-out lead
  - [ ] Set lead as email opt-out
  - [ ] Try to send email
  - [ ] Verify blocked with message
  - [ ] Verify prompted to update preferences

### 4.3 SMS Integration
- [ ] **SMS-001** Send SMS with template
  - [ ] Open SMS modal on lead
  - [ ] Select SMS template
  - [ ] Verify content populated
  - [ ] Send SMS
  - [ ] Verify SMS in timeline

- [ ] **SMS-002** Send SMS without template
  - [ ] Open SMS modal
  - [ ] Type message manually
  - [ ] Verify character count shown
  - [ ] Send SMS
  - [ ] Verify sent successfully

- [ ] **SMS-003** SMS character limit
  - [ ] Type long message
  - [ ] Verify character count updates
  - [ ] Verify multi-part SMS indicator

- [ ] **SMS-004** SMS to opted-out lead
  - [ ] Set lead as SMS opt-out
  - [ ] Try to send SMS
  - [ ] Verify blocked with message

- [ ] **SMS-005** Receive inbound SMS
  - [ ] Send SMS to club number from test phone
  - [ ] Verify appears in lead timeline
  - [ ] Verify shows as inbound

---

## 5. Calendar & Appointment Tests

### 5.1 Calendar Views
- [ ] **CAL-001** Month view
  - [ ] Navigate to calendar
  - [ ] Verify month view displays
  - [ ] Verify appointments shown on correct dates
  - [ ] Navigate to next/previous month
  - [ ] Verify data updates

- [ ] **CAL-002** Week view
  - [ ] Switch to week view
  - [ ] Verify 7 days displayed
  - [ ] Verify time slots shown
  - [ ] Verify appointments in correct slots

- [ ] **CAL-003** Day view
  - [ ] Switch to day view
  - [ ] Verify hourly schedule shown
  - [ ] Verify appointments displayed with duration
  - [ ] Verify color coding by type

- [ ] **CAL-004** Per-user view
  - [ ] Switch to per-user view
  - [ ] Verify multiple staff columns
  - [ ] Verify appointments under correct staff

### 5.2 Appointment Management
- [ ] **CAL-005** Create appointment
  - [ ] Click on calendar time slot
  - [ ] Fill in appointment details
  - [ ] Select lead
  - [ ] Select type
  - [ ] Save appointment
  - [ ] Verify appears on calendar

- [ ] **CAL-006** Create appointment from lead profile
  - [ ] Navigate to lead profile
  - [ ] Click "Schedule Appointment"
  - [ ] Fill in details (lead pre-filled)
  - [ ] Save
  - [ ] Verify on calendar and lead profile

- [ ] **CAL-007** Edit appointment
  - [ ] Click on existing appointment
  - [ ] Change time
  - [ ] Change type
  - [ ] Save
  - [ ] Verify changes reflected

- [ ] **CAL-008** Cancel appointment
  - [ ] Click on existing appointment
  - [ ] Click "Cancel"
  - [ ] Confirm cancellation
  - [ ] Verify removed from calendar
  - [ ] Verify cancellation in lead timeline

- [ ] **CAL-009** Mark appointment completed
  - [ ] Click on past appointment
  - [ ] Click "Mark Completed"
  - [ ] Select outcome (sale, no sale, no show)
  - [ ] Save
  - [ ] Verify status updated

- [ ] **CAL-010** Availability conflict
  - [ ] Try to create appointment at booked time
  - [ ] Verify conflict warning shown
  - [ ] Can force create or choose different time

### 5.3 Appointment Reminders
- [ ] **CAL-011** Automatic reminder email
  - [ ] Create appointment for tomorrow
  - [ ] Configure email reminder (24 hours before)
  - [ ] Wait for reminder time (use accelerated time in test)
  - [ ] Verify reminder email sent

- [ ] **CAL-012** Automatic reminder SMS
  - [ ] Configure SMS reminder
  - [ ] Verify reminder SMS sent

---

## 6. Task Management Tests

### 6.1 Task List (Today Page)
- [ ] **TASK-001** View tasks
  - [ ] Navigate to Today page
  - [ ] Verify tasks displayed
  - [ ] Verify task counts by filter (overdue, today, tomorrow)

- [ ] **TASK-002** Filter tasks
  - [ ] Click "Overdue" filter
  - [ ] Verify only overdue tasks shown
  - [ ] Click "Today" filter
  - [ ] Verify only today's tasks shown

- [ ] **TASK-003** Create task
  - [ ] Click "New Task"
  - [ ] Fill in details (type, due date, priority)
  - [ ] Link to lead
  - [ ] Save
  - [ ] Verify task in list

- [ ] **TASK-004** Complete task
  - [ ] Click checkbox on task
  - [ ] Verify task marked complete
  - [ ] Verify removed from active list
  - [ ] Verify completion logged

- [ ] **TASK-005** Snooze task
  - [ ] Click snooze on task
  - [ ] Select new due date
  - [ ] Save
  - [ ] Verify due date updated

- [ ] **TASK-006** Task auto-completion
  - [ ] Create "Call" task for lead
  - [ ] Make call to lead (via Aircall)
  - [ ] Verify task auto-completed

---

## 7. Automation Tests

### 7.1 Automation Rules
- [ ] **AUTO-001** Create automation rule
  - [ ] Navigate to Automation settings
  - [ ] Click "New Rule"
  - [ ] Set trigger: Lead Created
  - [ ] Set action: Send Email
  - [ ] Select template
  - [ ] Save rule
  - [ ] Verify rule active

- [ ] **AUTO-002** Test automation execution
  - [ ] Create new lead
  - [ ] Wait for automation
  - [ ] Verify email sent to lead
  - [ ] Verify execution logged

- [ ] **AUTO-003** Edit automation rule
  - [ ] Click on existing rule
  - [ ] Change trigger conditions
  - [ ] Save
  - [ ] Verify changes saved

- [ ] **AUTO-004** Disable automation rule
  - [ ] Toggle rule to disabled
  - [ ] Create new lead
  - [ ] Verify email NOT sent

- [ ] **AUTO-005** Delete automation rule
  - [ ] Click delete on rule
  - [ ] Confirm deletion
  - [ ] Verify rule removed

### 7.2 Lead Routing
- [ ] **ROUTE-001** Round-robin routing
  - [ ] Configure round-robin rule
  - [ ] Create lead 1 - assigned to User A
  - [ ] Create lead 2 - assigned to User B
  - [ ] Create lead 3 - assigned to User A
  - [ ] Verify even distribution

- [ ] **ROUTE-002** Source-based routing
  - [ ] Configure source-based rule (Website → User A)
  - [ ] Create lead with Website source
  - [ ] Verify assigned to User A

---

## 8. Template Management Tests

### 8.1 Email Templates
- [ ] **TEMP-001** Create email template
  - [ ] Navigate to Templates settings
  - [ ] Click "New Template"
  - [ ] Enter name and subject
  - [ ] Use BeeFree editor
  - [ ] Add merge tags
  - [ ] Save template
  - [ ] Verify in list

- [ ] **TEMP-002** Edit email template
  - [ ] Click on existing template
  - [ ] Make changes
  - [ ] Save
  - [ ] Verify changes saved

- [ ] **TEMP-003** Delete email template
  - [ ] Click delete on template
  - [ ] Confirm
  - [ ] Verify removed from list

- [ ] **TEMP-004** Preview email template
  - [ ] Click preview on template
  - [ ] Verify merge tags replaced with sample data
  - [ ] Verify formatting correct

### 8.2 SMS Templates
- [ ] **TEMP-005** Create SMS template
  - [ ] Navigate to SMS templates
  - [ ] Create new template
  - [ ] Verify character count
  - [ ] Save
  - [ ] Verify in list

---

## 9. Reporting Tests

### 9.1 Dashboard Reports
- [ ] **RPT-001** Home dashboard metrics
  - [ ] Navigate to Home
  - [ ] Verify lead count cards display
  - [ ] Verify activity metrics display
  - [ ] Verify news feed shows activities

- [ ] **RPT-002** Performance dashboard
  - [ ] Navigate to Performance
  - [ ] Verify club metrics display
  - [ ] Verify conversion metrics
  - [ ] Verify staff comparison

### 9.2 Detailed Reports
- [ ] **RPT-003** Next Call report
  - [ ] Navigate to Reports > Next Call
  - [ ] Verify leads with pending calls shown
  - [ ] Verify sorting by priority
  - [ ] Click to call from report

- [ ] **RPT-004** Lead Statuses report
  - [ ] Navigate to Reports > Lead Statuses
  - [ ] Verify summary by status
  - [ ] Verify summary by source
  - [ ] Export to CSV
  - [ ] Verify CSV downloads correctly

- [ ] **RPT-005** End of Day report
  - [ ] Navigate to Reports > End of Day
  - [ ] Verify activity summary
  - [ ] Verify appointment summary
  - [ ] Verify task completion

### 9.3 Scheduled Reports
- [ ] **RPT-006** Schedule report email
  - [ ] Navigate to Scheduler settings
  - [ ] Create daily report schedule
  - [ ] Select recipients
  - [ ] Save
  - [ ] Verify schedule active

---

## 10. Integration Tests

### 10.1 GymMaster Integration
- [ ] **GYM-001** Configure GymMaster connection
  - [ ] Navigate to System Integration
  - [ ] Enter GymMaster credentials
  - [ ] Save
  - [ ] Verify connection successful

- [ ] **GYM-002** Export lead to GymMaster
  - [ ] Navigate to lead profile
  - [ ] Click "Export to GymMaster"
  - [ ] Verify GymMaster ID assigned
  - [ ] Verify in GymMaster (manual check)

- [ ] **GYM-003** Member sync from GymMaster
  - [ ] Create member in GymMaster for existing lead
  - [ ] Wait for webhook/sync
  - [ ] Verify lead status changed to "Won"

### 10.2 Calendar Sync
- [ ] **CALSYNC-001** Connect Google Calendar
  - [ ] Navigate to Calendar settings
  - [ ] Click "Connect Google"
  - [ ] Complete OAuth flow
  - [ ] Verify connection shown

- [ ] **CALSYNC-002** Sync to Google
  - [ ] Create appointment in GymSales
  - [ ] Verify appears in Google Calendar

- [ ] **CALSYNC-003** Sync from Google
  - [ ] Create event in Google Calendar
  - [ ] Verify blocks availability in GymSales

---

## 11. Real-time Updates Tests

### 11.1 SignalR Events
- [ ] **RT-001** Real-time lead creation
  - [ ] Open app in Browser A
  - [ ] Open app in Browser B (same club)
  - [ ] Create lead in Browser A
  - [ ] Verify lead appears in Browser B immediately

- [ ] **RT-002** Real-time lead update
  - [ ] View lead profile in Browser A
  - [ ] Update lead in Browser B
  - [ ] Verify changes appear in Browser A

- [ ] **RT-003** Real-time timeline update
  - [ ] View lead timeline in Browser A
  - [ ] Add note to lead in Browser B
  - [ ] Verify note appears in Browser A

- [ ] **RT-004** Real-time appointment update
  - [ ] View calendar in Browser A
  - [ ] Create appointment in Browser B
  - [ ] Verify appointment appears in Browser A

- [ ] **RT-005** Connection recovery
  - [ ] Disconnect network briefly
  - [ ] Reconnect network
  - [ ] Verify SignalR reconnects
  - [ ] Verify updates continue

---

## 12. Security Tests

### 12.1 Authentication Security
- [ ] **SEC-001** HTTPS enforcement
  - [ ] Try HTTP URL
  - [ ] Verify redirect to HTTPS

- [ ] **SEC-002** Token security
  - [ ] Verify access token not in URL
  - [ ] Verify refresh token in HttpOnly cookie
  - [ ] Verify tokens not exposed in browser storage

- [ ] **SEC-003** XSS prevention
  - [ ] Enter script tag in lead name
  - [ ] Save lead
  - [ ] View lead profile
  - [ ] Verify script not executed

- [ ] **SEC-004** SQL injection prevention
  - [ ] Enter SQL in search field
  - [ ] Verify query fails safely
  - [ ] Verify no data exposed

### 12.2 Authorization Security
- [ ] **SEC-005** Cross-club access prevention
  - [ ] Login as Staff in Club A
  - [ ] Try to access lead from Club B via API
  - [ ] Verify 403 Forbidden

- [ ] **SEC-006** Cross-tenant access prevention
  - [ ] Try to access data from different organization
  - [ ] Verify 403 Forbidden

- [ ] **SEC-007** Privilege escalation prevention
  - [ ] Login as Staff
  - [ ] Try to access admin endpoints
  - [ ] Verify 403 Forbidden

---

## 13. Performance Tests

### 13.1 Load Time
- [ ] **PERF-001** Dashboard load time
  - [ ] Navigate to dashboard
  - [ ] Verify loads within 2 seconds
  - [ ] Verify no blocking requests

- [ ] **PERF-002** Lead list load time
  - [ ] Navigate to People page
  - [ ] Verify loads within 2 seconds
  - [ ] Verify pagination loads fast

- [ ] **PERF-003** Lead profile load time
  - [ ] Click on lead with many timeline entries
  - [ ] Verify loads within 2 seconds

### 13.2 Large Data Performance
- [ ] **PERF-004** Large lead list
  - [ ] Test with 10,000 leads in club
  - [ ] Verify list remains responsive
  - [ ] Verify search remains fast
  - [ ] Verify filtering remains fast

- [ ] **PERF-005** Large timeline
  - [ ] Test lead with 500+ timeline entries
  - [ ] Verify timeline loads with pagination
  - [ ] Verify scrolling smooth

---

## 14. Mobile Responsiveness Tests

### 14.1 Responsive Layout
- [ ] **MOB-001** Dashboard mobile
  - [ ] View dashboard on mobile
  - [ ] Verify layout adapts
  - [ ] Verify all elements accessible

- [ ] **MOB-002** Lead list mobile
  - [ ] View lead list on mobile
  - [ ] Verify table scrollable or cards view
  - [ ] Verify touch interactions work

- [ ] **MOB-003** Lead profile mobile
  - [ ] View lead profile on mobile
  - [ ] Verify all sections visible
  - [ ] Verify modals work on mobile

- [ ] **MOB-004** Calendar mobile
  - [ ] View calendar on mobile
  - [ ] Verify day view works well
  - [ ] Verify can create appointments

---

## 15. Error Handling Tests

### 15.1 API Errors
- [ ] **ERR-001** Network error handling
  - [ ] Disable network
  - [ ] Try to perform action
  - [ ] Verify error message shown
  - [ ] Verify retry option available

- [ ] **ERR-002** Server error handling
  - [ ] Trigger 500 error (use test endpoint)
  - [ ] Verify user-friendly error message
  - [ ] Verify can recover

- [ ] **ERR-003** Validation error handling
  - [ ] Submit invalid form data
  - [ ] Verify field-level errors shown
  - [ ] Verify can fix and resubmit

### 15.2 Graceful Degradation
- [ ] **ERR-004** Third-party service failure
  - [ ] Simulate Aircall unavailable
  - [ ] Verify app continues to work
  - [ ] Verify warning message shown

---

## 16. Browser Compatibility Tests

### 16.1 Desktop Browsers
- [ ] **BROWSER-001** Chrome (latest)
  - [ ] Full app functionality test
  - [ ] Verify no console errors

- [ ] **BROWSER-002** Firefox (latest)
  - [ ] Full app functionality test
  - [ ] Verify no console errors

- [ ] **BROWSER-003** Safari (latest)
  - [ ] Full app functionality test
  - [ ] Verify no console errors

- [ ] **BROWSER-004** Edge (latest)
  - [ ] Full app functionality test
  - [ ] Verify no console errors

### 16.2 Mobile Browsers
- [ ] **BROWSER-005** iOS Safari
  - [ ] Core functionality test
  - [ ] Verify touch interactions

- [ ] **BROWSER-006** Android Chrome
  - [ ] Core functionality test
  - [ ] Verify touch interactions

---

## 17. Accessibility Tests

### 17.1 WCAG Compliance
- [ ] **A11Y-001** Keyboard navigation
  - [ ] Tab through all interactive elements
  - [ ] Verify logical tab order
  - [ ] Verify focus visible

- [ ] **A11Y-002** Screen reader compatibility
  - [ ] Test with VoiceOver (Mac) or NVDA (Windows)
  - [ ] Verify all elements announced
  - [ ] Verify form labels read

- [ ] **A11Y-003** Color contrast
  - [ ] Run automated contrast check
  - [ ] Verify WCAG AA compliance

---

## Test Sign-off

### Completion Checklist
- [ ] All tests executed
- [ ] All critical tests passed
- [ ] All blockers resolved
- [ ] Test report generated
- [ ] Screenshots captured for failures

### Sign-off
| Role | Name | Date | Signature |
|------|------|------|-----------|
| QA Lead | | | |
| Dev Lead | | | |
| Product Manager | | | |

---

## Appendix - Test Data

### Test Accounts
| Role | Email | Password |
|------|-------|----------|
| SuperAdmin | admin@gymsales.test | TestPass123! |
| ClubManager | manager@gymsales.test | TestPass123! |
| Staff | staff@gymsales.test | TestPass123! |

### Test Clubs
| Club | Manager | Staff Count |
|------|---------|-------------|
| Macquarie Park | manager@gymsales.test | 5 |
| Thornleigh | manager2@gymsales.test | 3 |
| Hornsby | manager@gymsales.test | 4 |

---

**Last Review Date:** 2025-12-14
**Status:** Ready for execution
