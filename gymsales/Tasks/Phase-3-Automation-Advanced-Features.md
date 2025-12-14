# Phase 3: Automation & Advanced Features

**Last Updated:** 2025-12-14

**Reference PRD:** `/Users/edwaldhe/Documents/project/gymsales/PRD.md` - Section 10, Phase 3

---

## Overview

Phase 3 introduces automation capabilities, the BeeFree email template editor, auto-lead creation from inbound emails, and advanced reporting. This phase significantly reduces manual data entry and provides managers with actionable insights.

**Target:** 10+ Locations
**Success Criteria:**
- 80% of staff using email templates
- 50% reduction in manual data entry
- Manager satisfaction with reporting

---

## 1. Backend - BeeFree Email Template Editor

### 1.1 BeeFree Integration Setup

- [ ] **1.1.1** Register with BeeFree.io
  - [ ] Create BeeFree account
  - [ ] Obtain client ID and secret
  - [ ] Configure allowed domains

- [ ] **1.1.2** Create BeeFree configuration
  - [ ] Store API credentials securely
  - [ ] Configure token endpoint
  - [ ] Set up template storage

### 1.2 BeeFree Service

- [ ] **1.2.1** Create IBeeFreeService interface
  ```csharp
  public interface IBeeFreeService
  {
      Task<BeeFreeToken> GetEditorTokenAsync(Guid userId);
      Task<string> ConvertTemplateToHtmlAsync(string beeFreeJson);
      Task<BeeFreeTemplate> GetStarterTemplateAsync(string category);
  }
  ```

- [ ] **1.2.2** Implement BeeFreeService
  - [ ] Generate editor authentication tokens
  - [ ] Convert BeeFree JSON to HTML
  - [ ] Retrieve starter templates

- [ ] **1.2.3** Update EmailTemplate entity
  - [ ] Add BeeFreeJson column for editor content
  - [ ] Keep HtmlContent for rendered output
  - [ ] Track template type (BeeFree/Legacy)

### 1.3 BeeFree API Endpoints

- [ ] **1.3.1** Add BeeFree endpoints
  - [ ] GET `/api/v1/beefree/token` - Get editor token
  - [ ] POST `/api/v1/templates/{id}/beefree` - Save BeeFree template
  - [ ] GET `/api/v1/beefree/starters` - Get starter templates

### 1.4 Template Preview Service

- [ ] **1.4.1** Implement template preview
  - [ ] Convert BeeFree JSON to HTML
  - [ ] Substitute sample variables
  - [ ] Return rendered preview

### 1.5 Unit Tests - BeeFree

- [ ] **1.5.1** BeeFreeService tests
  - [ ] Test GetEditorTokenAsync returns valid token
  - [ ] Test ConvertTemplateToHtmlAsync converts correctly
  - [ ] Test GetStarterTemplateAsync returns templates

- [ ] **1.5.2** Template preview tests
  - [ ] Test HTML generation from BeeFree JSON
  - [ ] Test variable substitution in preview

### 1.6 Integration Tests - BeeFree

- [ ] **1.6.1** BeeFree API tests
  - [ ] Test GET /beefree/token returns token
  - [ ] Test POST /templates/{id}/beefree saves template
  - [ ] Test template preview endpoint

---

## 2. Backend - Auto-Lead Creation from Email

### 2.1 Inbound Email Processing

- [ ] **2.1.1** Configure Mailgun inbound routes
  - [ ] Set up inbound email address per club
  - [ ] Configure routing rules
  - [ ] Set up webhook endpoint

- [ ] **2.1.2** Create InboundEmailService
  ```csharp
  public interface IInboundEmailService
  {
      Task ProcessInboundEmailAsync(InboundEmailPayload payload);
      Task<Lead?> ExtractLeadFromEmailAsync(InboundEmailPayload payload);
  }
  ```

- [ ] **2.1.3** Implement email parsing
  - [ ] Parse sender email
  - [ ] Parse subject line for "lead" keyword
  - [ ] Extract first name, last name from body
  - [ ] Extract phone number from body
  - [ ] Extract email from body

### 2.2 Lead Creation Rules

- [ ] **2.2.1** Implement lead creation logic
  - [ ] Check subject contains "lead"
  - [ ] Validate required fields extracted
  - [ ] Match to correct club by email address
  - [ ] Check for duplicate leads

- [ ] **2.2.2** Implement auto-assignment
  - [ ] Assign to Club Manager by default
  - [ ] Apply routing rules if configured
  - [ ] Add "from email" tag

- [ ] **2.2.3** Create InboundEmail entity for tracking
  - [ ] Store original email content
  - [ ] Track processing status
  - [ ] Link to created lead (if any)
  - [ ] Track duplicate detection

### 2.3 Inbound Email Controller

- [ ] **2.3.1** Create webhook endpoint
  - [ ] POST `/api/v1/webhooks/mailgun/inbound` - Process inbound email

- [ ] **2.3.2** Create management endpoints
  - [ ] GET `/api/v1/clubs/{id}/inbound-emails` - List inbound emails
  - [ ] GET `/api/v1/inbound-emails/{id}` - Get email details
  - [ ] POST `/api/v1/inbound-emails/{id}/retry` - Retry processing

### 2.4 Unit Tests - Auto-Lead

- [ ] **2.4.1** InboundEmailService tests
  - [ ] Test email parsing extracts fields correctly
  - [ ] Test subject keyword detection
  - [ ] Test lead creation from valid email
  - [ ] Test duplicate detection prevents creation
  - [ ] Test invalid email does not create lead

- [ ] **2.4.2** Lead assignment tests
  - [ ] Test assigns to Club Manager
  - [ ] Test adds "from email" tag
  - [ ] Test routing rules applied

### 2.5 Integration Tests - Auto-Lead

- [ ] **2.5.1** Inbound email webhook tests
  - [ ] Test POST /webhooks/mailgun/inbound processes email
  - [ ] Test valid email creates lead
  - [ ] Test invalid email is logged but no lead created
  - [ ] Test duplicate email detection

---

## 3. Backend - Automation Rules Engine

### 3.1 Automation Rule Entity

- [ ] **3.1.1** Create/Update AutomationRule entity
  ```csharp
  public class AutomationRule
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public string Description { get; set; }
      public Guid ClubId { get; set; }
      public TriggerType TriggerType { get; set; }
      public JsonDocument TriggerConditions { get; set; }
      public ActionType ActionType { get; set; }
      public JsonDocument ActionConfig { get; set; }
      public int Priority { get; set; }
      public bool IsActive { get; set; }
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
  }
  ```

- [ ] **3.1.2** Define trigger types
  ```csharp
  public enum TriggerType
  {
      LeadCreated,
      LeadStatusChanged,
      NoContactForDays,
      AppointmentScheduled,
      AppointmentCompleted,
      TagAdded,
      CustomEvent
  }
  ```

- [ ] **3.1.3** Define action types
  ```csharp
  public enum ActionType
  {
      SendEmail,
      SendSms,
      CreateTask,
      AssignToUser,
      AddTag,
      ChangeStatus,
      SendNotification
  }
  ```

### 3.2 Automation Service

- [ ] **3.2.1** Create IAutomationService interface
  ```csharp
  public interface IAutomationService
  {
      Task<IEnumerable<AutomationRule>> GetRulesForClubAsync(Guid clubId);
      Task<AutomationRule> CreateRuleAsync(CreateAutomationRuleRequest request);
      Task<AutomationRule> UpdateRuleAsync(Guid id, UpdateAutomationRuleRequest request);
      Task DeleteRuleAsync(Guid id);
      Task ProcessTriggerAsync(TriggerType type, TriggerContext context);
  }
  ```

- [ ] **3.2.2** Implement rule matching
  - [ ] Evaluate trigger conditions
  - [ ] Support AND/OR logic
  - [ ] Support field comparisons

- [ ] **3.2.3** Implement action execution
  - [ ] SendEmail action
  - [ ] SendSms action
  - [ ] CreateTask action
  - [ ] AssignToUser action
  - [ ] AddTag action
  - [ ] ChangeStatus action
  - [ ] SendNotification action

### 3.3 Automation Trigger Points

- [ ] **3.3.1** Integrate with Lead service
  - [ ] Trigger LeadCreated on lead creation
  - [ ] Trigger LeadStatusChanged on status update
  - [ ] Trigger TagAdded when tag is added

- [ ] **3.3.2** Integrate with Appointment service
  - [ ] Trigger AppointmentScheduled on creation
  - [ ] Trigger AppointmentCompleted on completion

- [ ] **3.3.3** Create background job for time-based triggers
  - [ ] Check NoContactForDays rules daily
  - [ ] Process in batches

### 3.4 Automation Controller

- [ ] **3.4.1** Create AutomationRulesController
  - [ ] GET `/api/v1/clubs/{clubId}/automation-rules` - List rules
  - [ ] GET `/api/v1/automation-rules/{id}` - Get rule details
  - [ ] POST `/api/v1/clubs/{clubId}/automation-rules` - Create rule
  - [ ] PUT `/api/v1/automation-rules/{id}` - Update rule
  - [ ] POST `/api/v1/automation-rules/{id}/toggle` - Enable/disable
  - [ ] DELETE `/api/v1/automation-rules/{id}` - Delete rule
  - [ ] GET `/api/v1/automation-rules/{id}/logs` - View execution logs

### 3.5 Automation Logging

- [ ] **3.5.1** Create AutomationLog entity
  - [ ] RuleId, TriggerId, TriggerType
  - [ ] ActionType, ActionResult
  - [ ] ExecutedAt, Duration
  - [ ] ErrorMessage (if failed)

- [ ] **3.5.2** Implement logging
  - [ ] Log all rule executions
  - [ ] Track success/failure
  - [ ] Store context for debugging

### 3.6 Unit Tests - Automation

- [ ] **3.6.1** AutomationService tests
  - [ ] Test GetRulesForClubAsync returns club rules
  - [ ] Test CreateRuleAsync creates rule
  - [ ] Test ProcessTriggerAsync matches rules
  - [ ] Test ProcessTriggerAsync executes actions

- [ ] **3.6.2** Rule matching tests
  - [ ] Test condition evaluation
  - [ ] Test AND logic
  - [ ] Test OR logic
  - [ ] Test field comparisons

- [ ] **3.6.3** Action execution tests
  - [ ] Test SendEmail action sends email
  - [ ] Test SendSms action sends SMS
  - [ ] Test CreateTask action creates task
  - [ ] Test AddTag action adds tag

### 3.7 Integration Tests - Automation

- [ ] **3.7.1** Automation rule API tests
  - [ ] Test GET /automation-rules returns rules
  - [ ] Test POST creates rule
  - [ ] Test PUT updates rule
  - [ ] Test DELETE removes rule

- [ ] **3.7.2** Automation trigger tests
  - [ ] Test lead creation triggers rules
  - [ ] Test status change triggers rules
  - [ ] Test actions execute correctly

---

## 4. Backend - Appointment Reminders

### 4.1 Reminder Configuration

- [ ] **4.1.1** Create ReminderSettings entity
  - [ ] ClubId, ReminderType (Email/SMS/Both)
  - [ ] TimeBefore (hours)
  - [ ] EmailTemplateId, SmsTemplateId
  - [ ] IsActive

- [ ] **4.1.2** Create Reminder DTOs
  - [ ] ReminderSettingsResponse
  - [ ] UpdateReminderSettingsRequest

### 4.2 Reminder Service

- [ ] **4.2.1** Implement ReminderService
  - [ ] GetReminderSettingsAsync
  - [ ] UpdateReminderSettingsAsync
  - [ ] ScheduleReminderAsync
  - [ ] SendReminderAsync

- [ ] **4.2.2** Create background job for reminders
  - [ ] Check for appointments needing reminders
  - [ ] Send email/SMS based on settings
  - [ ] Mark reminder as sent

### 4.3 Reminder Controller

- [ ] **4.3.1** Add reminder endpoints
  - [ ] GET `/api/v1/clubs/{id}/reminder-settings` - Get settings
  - [ ] PUT `/api/v1/clubs/{id}/reminder-settings` - Update settings

### 4.4 Unit Tests - Reminders

- [ ] **4.4.1** ReminderService tests
  - [ ] Test ScheduleReminderAsync schedules correctly
  - [ ] Test SendReminderAsync sends email
  - [ ] Test SendReminderAsync sends SMS
  - [ ] Test reminder timing is correct

### 4.5 Integration Tests - Reminders

- [ ] **4.5.1** Reminder API tests
  - [ ] Test GET /reminder-settings returns settings
  - [ ] Test PUT updates settings

- [ ] **4.5.2** Reminder execution tests
  - [ ] Test reminder sent before appointment
  - [ ] Test correct template used

---

## 5. Backend - Task Management

### 5.1 Task Entity & Service

- [ ] **5.1.1** Create/Update Task entity (if not in Phase 1)
  ```csharp
  public class Task
  {
      public Guid Id { get; set; }
      public Guid LeadId { get; set; }
      public Guid AssignedUserId { get; set; }
      public Guid CreatedByUserId { get; set; }
      public Guid ClubId { get; set; }
      public TaskType TaskType { get; set; }
      public string Title { get; set; }
      public string? Description { get; set; }
      public DateTime DueDate { get; set; }
      public TaskPriority Priority { get; set; }
      public TaskStatus Status { get; set; }
      public DateTime? CompletedAt { get; set; }
      public bool IsRecurring { get; set; }
      public string? RecurrenceRule { get; set; }
  }
  ```

- [ ] **5.1.2** Implement TaskService
  - [ ] GetTasksAsync (filtered by status, type, assignee, due date)
  - [ ] GetTaskByIdAsync
  - [ ] CreateTaskAsync
  - [ ] UpdateTaskAsync
  - [ ] CompleteTaskAsync
  - [ ] SnoozeTaskAsync (reschedule)
  - [ ] BulkCreateTasksAsync

- [ ] **5.1.3** Implement recurring tasks
  - [ ] Parse RRULE format
  - [ ] Create next occurrence on completion
  - [ ] Support daily, weekly, monthly patterns

### 5.2 Task Controller

- [ ] **5.2.1** Create TasksController
  - [ ] GET `/api/v1/tasks` - List tasks with filters
  - [ ] GET `/api/v1/tasks/{id}` - Get task details
  - [ ] POST `/api/v1/tasks` - Create task
  - [ ] PATCH `/api/v1/tasks/{id}` - Update task
  - [ ] POST `/api/v1/tasks/{id}/complete` - Complete task
  - [ ] POST `/api/v1/tasks/{id}/snooze` - Snooze task
  - [ ] GET `/api/v1/leads/{id}/tasks` - Get lead's tasks

### 5.3 Task Auto-Completion

- [ ] **5.3.1** Implement auto-completion triggers
  - [ ] Complete call task when call logged
  - [ ] Complete email task when email sent
  - [ ] Complete meeting task when appointment completed

### 5.4 Unit Tests - Tasks

- [ ] **5.4.1** TaskService tests
  - [ ] Test GetTasksAsync returns filtered results
  - [ ] Test CreateTaskAsync creates task
  - [ ] Test CompleteTaskAsync updates status
  - [ ] Test SnoozeTaskAsync updates due date
  - [ ] Test recurring task creates next occurrence

- [ ] **5.4.2** Auto-completion tests
  - [ ] Test call task completed on call log
  - [ ] Test email task completed on email send

### 5.5 Integration Tests - Tasks

- [ ] **5.5.1** Task API tests
  - [ ] Test GET /tasks returns filtered tasks
  - [ ] Test POST /tasks creates task
  - [ ] Test POST /tasks/{id}/complete completes task

---

## 6. Backend - Advanced Reporting

### 6.1 Next Call Report

- [ ] **6.1.1** Implement NextCallReportService
  - [ ] Get leads with pending call tasks
  - [ ] Calculate days since entered
  - [ ] Calculate call statistics per lead
  - [ ] Sort by priority

- [ ] **6.1.2** Create NextCallReport DTOs
  - [ ] NextCallReportItemDto
  - [ ] NextCallReportResponse

- [ ] **6.1.3** Add endpoint
  - [ ] GET `/api/v1/reports/next-call` - Get next call report

### 6.2 Lead Statuses Report

- [ ] **6.2.1** Implement LeadStatusReportService
  - [ ] Group leads by status
  - [ ] Group by contact method
  - [ ] Calculate conversion metrics
  - [ ] Support date range filtering

- [ ] **6.2.2** Create LeadStatusReport DTOs
  - [ ] LeadStatusSummaryDto
  - [ ] LeadStatusReportResponse

- [ ] **6.2.3** Add endpoint
  - [ ] GET `/api/v1/reports/lead-statuses` - Get lead status report

### 6.3 End of Day Report

- [ ] **6.3.1** Implement EndOfDayReportService
  - [ ] Summarize daily activity
  - [ ] Calculate new leads by source
  - [ ] Calculate communication metrics
  - [ ] Calculate appointment metrics
  - [ ] Calculate task completion

- [ ] **6.3.2** Create EndOfDayReport DTOs
  - [ ] EndOfDayReportResponse
  - [ ] ActivityMetricsDto
  - [ ] AppointmentMetricsDto

- [ ] **6.3.3** Add endpoint
  - [ ] GET `/api/v1/reports/end-of-day` - Get end of day report

### 6.4 Scheduled Report Emails

- [ ] **6.4.1** Create ReportSchedule entity
  - [ ] ReportType, Recipients
  - [ ] Frequency (daily, weekly, monthly)
  - [ ] Time to send, Timezone
  - [ ] IsActive

- [ ] **6.4.2** Implement scheduled report service
  - [ ] Generate report HTML
  - [ ] Send email to recipients
  - [ ] Track delivery

- [ ] **6.4.3** Create background job
  - [ ] Check schedules daily
  - [ ] Generate and send reports
  - [ ] Log execution

- [ ] **6.4.4** Add endpoints
  - [ ] GET `/api/v1/clubs/{id}/report-schedules` - List schedules
  - [ ] POST `/api/v1/clubs/{id}/report-schedules` - Create schedule
  - [ ] PUT `/api/v1/report-schedules/{id}` - Update schedule
  - [ ] DELETE `/api/v1/report-schedules/{id}` - Delete schedule

### 6.5 Report Export

- [ ] **6.5.1** Implement CSV export
  - [ ] Lead list export
  - [ ] Activity report export
  - [ ] Performance report export

- [ ] **6.5.2** Add export endpoints
  - [ ] GET `/api/v1/reports/lead-statuses/export` - Export CSV
  - [ ] GET `/api/v1/leads/export` - Export leads CSV

### 6.6 Unit Tests - Reports

- [ ] **6.6.1** Report service tests
  - [ ] Test NextCallReportService returns correct data
  - [ ] Test LeadStatusReportService groups correctly
  - [ ] Test EndOfDayReportService calculates correctly

- [ ] **6.6.2** Scheduled report tests
  - [ ] Test report generation
  - [ ] Test email delivery
  - [ ] Test schedule timing

### 6.7 Integration Tests - Reports

- [ ] **6.7.1** Report API tests
  - [ ] Test GET /reports/next-call returns report
  - [ ] Test GET /reports/lead-statuses returns report
  - [ ] Test GET /reports/end-of-day returns report

- [ ] **6.7.2** Export tests
  - [ ] Test CSV export format
  - [ ] Test export filters work

---

## 7. Backend - Lead Routing

### 7.1 Lead Routing Rules

- [ ] **7.1.1** Create LeadRoutingRule entity
  - [ ] ClubId, Name, Priority
  - [ ] RuleType (RoundRobin, SourceBased, LoadBased, TimeBased)
  - [ ] RuleConfig (JSON)
  - [ ] AssignToUserId (for specific rules)
  - [ ] IsActive

- [ ] **7.1.2** Implement routing strategies
  - [ ] Round-robin: Even distribution
  - [ ] Source-based: Match marketing source
  - [ ] Load-based: Fewest active leads
  - [ ] Time-based: Staff availability

### 7.2 Routing Service

- [ ] **7.2.1** Create ILeadRoutingService
  ```csharp
  public interface ILeadRoutingService
  {
      Task<Guid> DetermineAssigneeAsync(Lead lead);
      Task<IEnumerable<LeadRoutingRule>> GetRulesForClubAsync(Guid clubId);
      Task<LeadRoutingRule> CreateRuleAsync(CreateRoutingRuleRequest request);
      Task<LeadRoutingRule> UpdateRuleAsync(Guid id, UpdateRoutingRuleRequest request);
      Task DeleteRuleAsync(Guid id);
  }
  ```

- [ ] **7.2.2** Implement routing logic
  - [ ] Evaluate rules by priority
  - [ ] Execute matching strategy
  - [ ] Fallback to Club Manager
  - [ ] Log routing decision

### 7.3 Routing Controller

- [ ] **7.3.1** Create LeadRoutingController
  - [ ] GET `/api/v1/clubs/{id}/routing-rules` - List rules
  - [ ] POST `/api/v1/clubs/{id}/routing-rules` - Create rule
  - [ ] PUT `/api/v1/routing-rules/{id}` - Update rule
  - [ ] DELETE `/api/v1/routing-rules/{id}` - Delete rule

### 7.4 Unit Tests - Routing

- [ ] **7.4.1** Routing service tests
  - [ ] Test round-robin distribution
  - [ ] Test source-based matching
  - [ ] Test load-based assignment
  - [ ] Test fallback to manager
  - [ ] Test rule priority ordering

### 7.5 Integration Tests - Routing

- [ ] **7.5.1** Routing API tests
  - [ ] Test routing rules CRUD
  - [ ] Test lead assignment uses rules

---

## 8. Backend - Lead Deduplication

### 8.1 Duplicate Detection

- [ ] **8.1.1** Create DuplicateDetectionService
  - [ ] FindPotentialDuplicatesAsync
  - [ ] DetectDuplicateOnCreateAsync
  - [ ] GetDuplicatePairsAsync

- [ ] **8.1.2** Implement detection strategies
  - [ ] Exact email match
  - [ ] Normalized phone match
  - [ ] Fuzzy name match

### 8.2 Lead Merge

- [ ] **8.2.1** Implement LeadMergeService
  - [ ] MergeLeadsAsync
  - [ ] Preview merge result
  - [ ] Handle communication timeline merge
  - [ ] Handle appointment merge
  - [ ] Handle tag merge

- [ ] **8.2.2** Create audit log for merges
  - [ ] Track merged lead IDs
  - [ ] Track merge date and user
  - [ ] Store original data for reference

### 8.3 Deduplication Endpoints

- [ ] **8.3.1** Add endpoints
  - [ ] GET `/api/v1/leads/duplicates` - List potential duplicates
  - [ ] POST `/api/v1/leads/merge` - Merge two leads
  - [ ] GET `/api/v1/leads/{id}/potential-duplicates` - Get lead's duplicates

### 8.4 Unit Tests - Deduplication

- [ ] **8.4.1** Detection tests
  - [ ] Test email exact match detection
  - [ ] Test phone normalized match
  - [ ] Test fuzzy name match

- [ ] **8.4.2** Merge tests
  - [ ] Test merge keeps primary data
  - [ ] Test merge combines timelines
  - [ ] Test merge combines tags
  - [ ] Test audit log created

### 8.5 Integration Tests - Deduplication

- [ ] **8.5.1** Deduplication API tests
  - [ ] Test GET /leads/duplicates returns pairs
  - [ ] Test POST /leads/merge merges correctly
  - [ ] Test duplicate warning on create

---

## 9. Frontend - BeeFree Template Editor

### 9.1 BeeFree Integration

- [ ] **9.1.1** Install BeeFree SDK
  - [ ] Add BeeFree script to index.html
  - [ ] Create BeeFree wrapper service

- [ ] **9.1.2** Create BeeFreeEditorComponent
  - [ ] Initialize editor with token
  - [ ] Handle save callback
  - [ ] Handle cancel callback
  - [ ] Configure merge tags

### 9.2 Template Editor Page

- [ ] **9.2.1** Create TemplateEditorComponent
  - [ ] Template name input
  - [ ] Category selector
  - [ ] BeeFree editor embedded
  - [ ] Preview button
  - [ ] Save/cancel buttons

- [ ] **9.2.2** Update templates list
  - [ ] Show editor type (BeeFree/Legacy)
  - [ ] Open appropriate editor

### 9.3 Unit Tests - BeeFree Frontend

- [ ] **9.3.1** BeeFree component tests
  - [ ] Test editor initializes
  - [ ] Test save callback saves template
  - [ ] Test cancel callback closes editor

---

## 10. Frontend - Automation Rules UI

### 10.1 Automation Rules Page

- [ ] **10.1.1** Create AutomationRulesComponent
  - [ ] List automation rules
  - [ ] Filter by trigger type
  - [ ] Enable/disable toggle
  - [ ] Delete confirmation

- [ ] **10.1.2** Create AutomationRuleModal
  - [ ] Rule name and description
  - [ ] Trigger type selector
  - [ ] Trigger conditions builder
  - [ ] Action type selector
  - [ ] Action configuration
  - [ ] Save/cancel buttons

### 10.2 Rule Builder Components

- [ ] **10.2.1** Create TriggerConditionBuilder
  - [ ] Field selector
  - [ ] Operator selector
  - [ ] Value input
  - [ ] AND/OR toggle

- [ ] **10.2.2** Create ActionConfigComponent
  - [ ] Template selector (for email/SMS)
  - [ ] User selector (for assignment)
  - [ ] Tag selector (for tagging)
  - [ ] Status selector (for status change)

### 10.3 Automation Logs View

- [ ] **10.3.1** Create AutomationLogsComponent
  - [ ] List execution logs
  - [ ] Filter by rule, status
  - [ ] Show success/failure
  - [ ] View execution details

### 10.4 Unit Tests - Automation Frontend

- [ ] **10.4.1** Automation components tests
  - [ ] Test rule list displays correctly
  - [ ] Test rule creation modal
  - [ ] Test condition builder

---

## 11. Frontend - Task Management

### 11.1 Task Service

- [ ] **11.1.1** Create TaskService
  - [ ] getTasks() - Fetch tasks with filters
  - [ ] getTask() - Fetch single task
  - [ ] createTask() - Create task
  - [ ] updateTask() - Update task
  - [ ] completeTask() - Mark complete
  - [ ] snoozeTask() - Reschedule

### 11.2 Today Page Updates

- [ ] **11.2.1** Connect Today page to API
  - [ ] Load tasks from API
  - [ ] Implement filters (overdue, today, tomorrow, etc.)
  - [ ] Implement task completion
  - [ ] Implement task snoozing

- [ ] **11.2.2** Create NewTaskModal
  - [ ] Task type selector
  - [ ] Lead selector
  - [ ] Due date/time picker
  - [ ] Priority selector
  - [ ] Description field

### 11.3 Lead Profile Task Section

- [ ] **11.3.1** Add tasks section to profile
  - [ ] Show lead's pending tasks
  - [ ] Quick complete action
  - [ ] Quick create new task

### 11.4 Unit Tests - Tasks Frontend

- [ ] **11.4.1** Task service tests
  - [ ] Test getTasks calls API
  - [ ] Test completeTask calls API
  - [ ] Test snoozeTask calls API

- [ ] **11.4.2** Today page tests
  - [ ] Test loads tasks
  - [ ] Test filters work
  - [ ] Test completion updates list

---

## 12. Frontend - Advanced Reports

### 12.1 Report Services

- [ ] **12.1.1** Create ReportService
  - [ ] getNextCallReport()
  - [ ] getLeadStatusReport()
  - [ ] getEndOfDayReport()
  - [ ] exportReport()

### 12.2 Report Pages

- [ ] **12.2.1** Connect Next Call page to API
  - [ ] Load report data
  - [ ] Display columns
  - [ ] Quick call action

- [ ] **12.2.2** Connect Lead Statuses page to API
  - [ ] Load summary data
  - [ ] Display breakdown table
  - [ ] Export button

- [ ] **12.2.3** Connect End of Day page to API
  - [ ] Load daily metrics
  - [ ] Display activity summary
  - [ ] Display appointment summary

### 12.3 Report Scheduling UI

- [ ] **12.3.1** Create ReportSchedulerComponent
  - [ ] Select report type
  - [ ] Configure recipients
  - [ ] Set frequency
  - [ ] Set time to send

### 12.4 Unit Tests - Reports Frontend

- [ ] **12.4.1** Report service tests
  - [ ] Test getNextCallReport calls API
  - [ ] Test exportReport downloads CSV

- [ ] **12.4.2** Report page tests
  - [ ] Test reports load correctly
  - [ ] Test export functionality

---

## 13. Frontend - Settings Updates

### 13.1 Inbound Emails Tab

- [ ] **13.1.1** Create InboundEmailsComponent
  - [ ] List inbound emails
  - [ ] Show status (processed, new, duplicate)
  - [ ] Link to created lead
  - [ ] Retry failed processing

### 13.2 Lead Routing Tab

- [ ] **13.2.1** Create LeadRoutingComponent
  - [ ] List routing rules
  - [ ] Rule priority ordering (drag & drop)
  - [ ] Enable/disable toggle
  - [ ] Create/edit rule modal

### 13.3 Appointment Reminders Tab

- [ ] **13.3.1** Create ReminderSettingsComponent
  - [ ] Enable/disable reminders
  - [ ] Select reminder type (email/SMS/both)
  - [ ] Select timing (hours before)
  - [ ] Select templates

### 13.4 Unit Tests - Settings Frontend

- [ ] **13.4.1** Settings component tests
  - [ ] Test inbound emails list
  - [ ] Test routing rules management
  - [ ] Test reminder settings

---

## 14. E2E Tests - Phase 3

### 14.1 Template Editor E2E Tests

- [ ] **14.1.1** Create email template with BeeFree
  - [ ] Navigate to templates
  - [ ] Click new template
  - [ ] Use BeeFree editor
  - [ ] Add merge tags
  - [ ] Save template
  - [ ] Verify in list

- [ ] **14.1.2** Edit existing template
  - [ ] Open template
  - [ ] Make changes
  - [ ] Save
  - [ ] Verify updates

- [ ] **14.1.3** Use template in email
  - [ ] Navigate to lead
  - [ ] Open email modal
  - [ ] Select BeeFree template
  - [ ] Verify preview
  - [ ] Send email

### 14.2 Automation E2E Tests

- [ ] **14.2.1** Create automation rule
  - [ ] Navigate to automation settings
  - [ ] Create new rule
  - [ ] Set trigger: Lead Created
  - [ ] Set action: Send Email
  - [ ] Save rule
  - [ ] Verify active

- [ ] **14.2.2** Test automation execution
  - [ ] Create new lead
  - [ ] Wait for automation
  - [ ] Verify email sent
  - [ ] Verify in automation logs

- [ ] **14.2.3** Disable automation
  - [ ] Toggle rule off
  - [ ] Create lead
  - [ ] Verify no email sent

### 14.3 Auto-Lead E2E Tests

- [ ] **14.3.1** Verify auto-lead creation
  - [ ] Send email to club inbox
  - [ ] Wait for processing
  - [ ] Verify lead created
  - [ ] Verify tagged "from email"
  - [ ] Verify assigned to manager

- [ ] **14.3.2** View inbound emails
  - [ ] Navigate to settings
  - [ ] Open inbound emails tab
  - [ ] Verify email listed
  - [ ] Verify linked to lead

### 14.4 Task Management E2E Tests

- [ ] **14.4.1** Create task
  - [ ] Navigate to lead profile
  - [ ] Create new task
  - [ ] Set due date
  - [ ] Verify on Today page

- [ ] **14.4.2** Complete task
  - [ ] Navigate to Today page
  - [ ] Complete a task
  - [ ] Verify removed from list
  - [ ] Verify in lead timeline

- [ ] **14.4.3** Snooze task
  - [ ] Open overdue task
  - [ ] Snooze to tomorrow
  - [ ] Verify due date updated

### 14.5 Reporting E2E Tests

- [ ] **14.5.1** View Next Call report
  - [ ] Navigate to reports
  - [ ] Open Next Call
  - [ ] Verify data displayed
  - [ ] Click to call

- [ ] **14.5.2** Export lead data
  - [ ] Navigate to lead statuses report
  - [ ] Click export
  - [ ] Verify CSV downloads
  - [ ] Verify data correct

- [ ] **14.5.3** Schedule report email
  - [ ] Navigate to scheduler
  - [ ] Create schedule
  - [ ] Set daily delivery
  - [ ] Verify schedule saved

### 14.6 Lead Routing E2E Tests

- [ ] **14.6.1** Configure routing rule
  - [ ] Navigate to routing settings
  - [ ] Create round-robin rule
  - [ ] Save rule

- [ ] **14.6.2** Verify routing works
  - [ ] Create multiple leads
  - [ ] Verify distributed to staff
  - [ ] Verify distribution is even

### 14.7 Lead Deduplication E2E Tests

- [ ] **14.7.1** Detect duplicate on create
  - [ ] Create lead with email
  - [ ] Try to create another with same email
  - [ ] Verify duplicate warning shown

- [ ] **14.7.2** Merge duplicate leads
  - [ ] Navigate to duplicates page
  - [ ] Select pair to merge
  - [ ] Choose primary record
  - [ ] Merge
  - [ ] Verify merged correctly

---

## Quick Reference - Files to Create/Modify

### Backend Files
| File | Description |
|------|-------------|
| `GymSales.Infrastructure/Services/BeeFreeService.cs` | BeeFree integration |
| `GymSales.Infrastructure/Services/InboundEmailService.cs` | Inbound email processing |
| `GymSales.Infrastructure/Services/AutomationService.cs` | Automation rules engine |
| `GymSales.Infrastructure/Services/ReminderService.cs` | Appointment reminders |
| `GymSales.Infrastructure/Services/TaskService.cs` | Task management |
| `GymSales.Infrastructure/Services/LeadRoutingService.cs` | Lead routing |
| `GymSales.Infrastructure/Services/LeadMergeService.cs` | Lead deduplication |
| `GymSales.API/Controllers/AutomationRulesController.cs` | Automation API |
| `GymSales.API/Controllers/TasksController.cs` | Tasks API |

### Frontend Files
| File | Description |
|------|-------------|
| `src/app/components/beefree-editor/*` | BeeFree editor component |
| `src/app/pages/settings/automation/*` | Automation rules UI |
| `src/app/pages/settings/routing/*` | Lead routing UI |
| `src/app/core/services/task.service.ts` | Task service |
| `src/app/core/services/report.service.ts` | Report service |

---

**Last Review Date:** 2025-12-14
**Status:** Ready for implementation
