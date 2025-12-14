# Phase 1: Foundation (Single Location MVP)

**Last Updated:** 2025-12-14

**Reference PRD:** `/Users/edwaldhe/Documents/project/gymsales/PRD.md` - Section 10, Phase 1

---

## Overview

Phase 1 focuses on building the core CRM functionality for a single-location pilot. This phase establishes the foundation for user authentication, lead management, and basic communication tracking.

**Target:** 1-2 Pilot Locations
**Success Criteria:**
- 5 users actively using the system
- 100+ leads created
- Positive user feedback on core workflow

---

## 1. Backend - Project Setup & Infrastructure

### 1.1 Project Initialization

- [ ] **1.1.1** Create .NET 10 Web API project
  - [ ] Run `dotnet new webapi -n GymSales.API -o gymsales_backend/src/GymSales.API`
  - [ ] Create solution file: `dotnet new sln -n GymSales`
  - [ ] Add API project to solution

- [ ] **1.1.2** Create project structure
  ```
  gymsales_backend/
  ├── src/
  │   ├── GymSales.API/           # Web API controllers
  │   ├── GymSales.Core/          # Domain entities, interfaces, DTOs
  │   └── GymSales.Infrastructure/ # Data access, services
  └── tests/
      ├── GymSales.UnitTests/
      └── GymSales.IntegrationTests/
  ```

- [ ] **1.1.3** Install core NuGet packages
  - [ ] Microsoft.EntityFrameworkCore.Design
  - [ ] Npgsql.EntityFrameworkCore.PostgreSQL
  - [ ] Microsoft.AspNetCore.Authentication.JwtBearer
  - [ ] Swashbuckle.AspNetCore
  - [ ] FluentValidation.AspNetCore
  - [ ] Serilog.AspNetCore

- [ ] **1.1.4** Configure appsettings.json
  - [ ] Database connection string (PostgreSQL port 5436)
  - [ ] JWT settings (issuer, audience, expiration)
  - [ ] Logging configuration
  - [ ] CORS settings

### 1.2 Database Setup

- [ ] **1.2.1** Create ApplicationDbContext
  - [ ] Define DbSets for all Phase 1 entities
  - [ ] Configure entity relationships
  - [ ] Add soft delete query filters

- [ ] **1.2.2** Create initial migration
  - [ ] Run `dotnet ef migrations add InitialCreate`
  - [ ] Review migration for correctness
  - [ ] Apply migration: `dotnet ef database update`

- [ ] **1.2.3** Seed initial data
  - [ ] Create default roles (SuperAdmin, ClubManager, Staff)
  - [ ] Create default lead statuses (New, Contacted, Trial, Appointment Scheduled, Won, Lost Interest, Not Qualified)
  - [ ] Create default marketing sources
  - [ ] Create default contact methods
  - [ ] Create test organization and club

### 1.3 Unit Tests - Infrastructure Setup

- [ ] **1.3.1** Create test projects
  - [ ] Create GymSales.UnitTests project
  - [ ] Create GymSales.IntegrationTests project
  - [ ] Add xUnit, Moq, FluentAssertions packages

- [ ] **1.3.2** Test database configuration
  - [ ] Test ApplicationDbContext creation
  - [ ] Test entity configurations
  - [ ] Test soft delete filters

---

## 2. Backend - Authentication & Authorization

### 2.1 User Entity & Authentication

- [ ] **2.1.1** Create User entity
  ```csharp
  public class User
  {
      public Guid Id { get; set; }
      public Guid OrganizationId { get; set; }
      public string FirstName { get; set; }
      public string LastName { get; set; }
      public string Email { get; set; }
      public string HashedPassword { get; set; }
      public string? Phone { get; set; }
      public Guid RoleId { get; set; }
      public bool IsActive { get; set; }
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
  }
  ```

- [ ] **2.1.2** Create Role entity and default roles
  - [ ] SuperAdmin role with full permissions
  - [ ] ClubManager role with club-scoped permissions
  - [ ] Staff role with lead-only permissions

- [ ] **2.1.3** Create RefreshToken entity
  - [ ] TokenHash (SHA256 of token)
  - [ ] UserId, DeviceInfo, IpAddress
  - [ ] ExpiresAt, CreatedAt, RevokedAt
  - [ ] ReplacedByTokenId (for rotation tracking)

### 2.2 Authentication Service

- [ ] **2.2.1** Implement password hashing
  - [ ] Use Argon2id algorithm
  - [ ] Configure: memory 64MB, iterations 3, parallelism 4
  - [ ] Create IPasswordHasher interface and implementation

- [ ] **2.2.2** Implement JWT token generation
  - [ ] Generate access token with claims (userId, email, role, clubIds, permissions)
  - [ ] Set 15-minute expiration
  - [ ] Use RS256 algorithm

- [ ] **2.2.3** Implement refresh token management
  - [ ] Generate opaque refresh token (UUID v4)
  - [ ] Store hashed token in database
  - [ ] Implement token rotation on refresh
  - [ ] 7-day default expiration, 30-day with "Remember me"

- [ ] **2.2.4** Implement token revocation
  - [ ] Revoke single token on logout
  - [ ] Revoke all tokens for user (logout all devices)
  - [ ] Revoke tokens on password change

### 2.3 Auth Controller & Endpoints

- [ ] **2.3.1** Create AuthController
  - [ ] POST `/api/v1/auth/login` - User login
  - [ ] POST `/api/v1/auth/refresh` - Refresh access token
  - [ ] POST `/api/v1/auth/logout` - Logout (revoke token)
  - [ ] POST `/api/v1/auth/logout-all` - Logout all devices
  - [ ] POST `/api/v1/auth/forgot-password` - Request password reset
  - [ ] POST `/api/v1/auth/reset-password` - Reset password with token

- [ ] **2.3.2** Implement rate limiting
  - [ ] 5 login attempts per 15 minutes per IP/email
  - [ ] 10 refresh requests per minute

- [ ] **2.3.3** Configure JWT middleware
  - [ ] Add authentication middleware
  - [ ] Configure authorization policies for roles

### 2.4 Unit Tests - Authentication

- [ ] **2.4.1** PasswordHasher tests
  - [ ] Test password hashing creates valid hash
  - [ ] Test password verification succeeds for correct password
  - [ ] Test password verification fails for incorrect password
  - [ ] Test different passwords produce different hashes

- [ ] **2.4.2** JwtTokenService tests
  - [ ] Test access token generation includes all claims
  - [ ] Test access token expiration is 15 minutes
  - [ ] Test refresh token generation creates valid UUID
  - [ ] Test token validation succeeds for valid token
  - [ ] Test token validation fails for expired token

- [ ] **2.4.3** AuthService tests
  - [ ] Test login succeeds with valid credentials
  - [ ] Test login fails with invalid email
  - [ ] Test login fails with invalid password
  - [ ] Test login fails for inactive user
  - [ ] Test refresh token rotation works correctly
  - [ ] Test logout revokes token
  - [ ] Test logout all revokes all user tokens

### 2.5 Integration Tests - Authentication

- [ ] **2.5.1** Login endpoint tests
  - [ ] Test successful login returns tokens and user info
  - [ ] Test login sets HttpOnly cookie for refresh token
  - [ ] Test invalid credentials return 401
  - [ ] Test inactive user returns 401
  - [ ] Test rate limiting activates after 5 failed attempts

- [ ] **2.5.2** Refresh endpoint tests
  - [ ] Test valid refresh token returns new access token
  - [ ] Test refresh rotates refresh token
  - [ ] Test expired refresh token returns 401
  - [ ] Test revoked refresh token returns 401

- [ ] **2.5.3** Logout endpoint tests
  - [ ] Test logout invalidates current refresh token
  - [ ] Test logout all invalidates all user tokens
  - [ ] Test using revoked token fails

---

## 3. Backend - Organization & Club Management

### 3.1 Organization Entity

- [ ] **3.1.1** Create Organization entity
  - [ ] Id, Name, SubscriptionTier, SubscriptionStatus
  - [ ] BillingEmail, Settings (JSON)
  - [ ] CreatedAt, UpdatedAt

- [ ] **3.1.2** Create Organization DTOs
  - [ ] OrganizationResponse DTO
  - [ ] CreateOrganizationRequest DTO
  - [ ] UpdateOrganizationRequest DTO

### 3.2 Club Entity & Service

- [ ] **3.2.1** Create Club entity
  ```csharp
  public class Club
  {
      public Guid Id { get; set; }
      public Guid OrganizationId { get; set; }
      public string Name { get; set; }
      public string Email { get; set; }
      public string? Phone { get; set; }
      public string? Address { get; set; }
      public string? City { get; set; }
      public string? State { get; set; }
      public string? ZipCode { get; set; }
      public string Country { get; set; }
      public string Timezone { get; set; }
      public string Locale { get; set; }
      public JsonDocument? WorkingHours { get; set; }
      public JsonDocument? Settings { get; set; }
      public bool IsActive { get; set; }
  }
  ```

- [ ] **3.2.2** Create Club DTOs
  - [ ] ClubResponse DTO (including working hours)
  - [ ] CreateClubRequest DTO
  - [ ] UpdateClubRequest DTO
  - [ ] ClubSummaryDto (for dropdowns)

- [ ] **3.2.3** Implement ClubService
  - [ ] GetByIdAsync
  - [ ] GetByOrganizationAsync
  - [ ] GetClubsForUserAsync
  - [ ] CreateAsync (SuperAdmin only)
  - [ ] UpdateAsync
  - [ ] ArchiveAsync (soft delete)

### 3.3 Club Controller & Endpoints

- [ ] **3.3.1** Create ClubsController
  - [ ] GET `/api/v1/clubs` - List user's accessible clubs
  - [ ] GET `/api/v1/clubs/{id}` - Get club details
  - [ ] POST `/api/v1/clubs` - Create club (SuperAdmin)
  - [ ] PUT `/api/v1/clubs/{id}` - Update club
  - [ ] DELETE `/api/v1/clubs/{id}` - Archive club (SuperAdmin)
  - [ ] GET `/api/v1/clubs/{id}/settings` - Get club settings
  - [ ] PATCH `/api/v1/clubs/{id}/settings` - Update club settings

### 3.4 User-Club Access

- [ ] **3.4.1** Create UserClubAccess join entity
  - [ ] UserId, ClubId, CreatedAt

- [ ] **3.4.2** Implement user-club access management
  - [ ] AssignUserToClub
  - [ ] RemoveUserFromClub
  - [ ] GetUsersForClub
  - [ ] GetClubsForUser

### 3.5 Unit Tests - Clubs

- [ ] **3.5.1** ClubService tests
  - [ ] Test GetByIdAsync returns club when exists
  - [ ] Test GetByIdAsync returns null when not found
  - [ ] Test GetClubsForUserAsync returns only accessible clubs
  - [ ] Test CreateAsync creates club with correct organization
  - [ ] Test UpdateAsync updates club properties
  - [ ] Test ArchiveAsync sets IsActive to false

- [ ] **3.5.2** Authorization tests
  - [ ] Test SuperAdmin can access all clubs
  - [ ] Test ClubManager can only access assigned clubs
  - [ ] Test Staff can only access assigned clubs
  - [ ] Test unauthorized club access returns 403

### 3.6 Integration Tests - Clubs

- [ ] **3.6.1** Club endpoint tests
  - [ ] Test GET /clubs returns user's accessible clubs
  - [ ] Test GET /clubs/{id} returns club details
  - [ ] Test POST /clubs creates club (SuperAdmin only)
  - [ ] Test PUT /clubs/{id} updates club
  - [ ] Test DELETE /clubs/{id} archives club
  - [ ] Test non-SuperAdmin cannot create/delete clubs

---

## 4. Backend - Lead Management

### 4.1 Lead Entity & Lookup Tables

- [ ] **4.1.1** Create LeadStatus lookup table
  - [ ] Id, OrganizationId, Name, Color, SortOrder, IsActive, IsSystemDefault

- [ ] **4.1.2** Create MarketingSource lookup table
  - [ ] Id, OrganizationId, Name, SortOrder, IsActive

- [ ] **4.1.3** Create ContactMethod lookup table
  - [ ] Id, OrganizationId, Name, SortOrder, IsActive

- [ ] **4.1.4** Create Lead entity
  ```csharp
  public class Lead
  {
      public Guid Id { get; set; }
      public string FirstName { get; set; }
      public string LastName { get; set; }
      public string? Email { get; set; }
      public string? Phone { get; set; }
      public Guid StatusId { get; set; }
      public Guid SourceId { get; set; }
      public Guid ContactMethodId { get; set; }
      public Guid? AssignedUserId { get; set; }
      public Guid ClubId { get; set; }
      public string? GymMasterId { get; set; }
      public DateOnly? Birthday { get; set; }
      public string? Gender { get; set; }
      public bool OptOutEmail { get; set; }
      public bool OptOutSMS { get; set; }
      public string? Notes { get; set; }
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
  }
  ```

- [ ] **4.1.5** Create Tag entity and LeadTag join table
  - [ ] Tag: Id, Name, Color, ClubId
  - [ ] LeadTag: LeadId, TagId

### 4.2 Lead DTOs

- [ ] **4.2.1** Create LeadResponse DTO
  - [ ] Include all lead fields
  - [ ] Include salesperson summary (id, name)
  - [ ] Include tags array
  - [ ] Include stats (callAttempts, spokeTo, sms, email)

- [ ] **4.2.2** Create LeadListItemDto
  - [ ] Optimized for list view (name, status, salesperson, source, phone)

- [ ] **4.2.3** Create CreateLeadRequest DTO
  - [ ] FirstName (required), LastName (required)
  - [ ] Email, Phone
  - [ ] ContactMethodId (required), SourceId (required)
  - [ ] AssignedUserId, ClubId
  - [ ] Tags, Notes, Birthday, Gender

- [ ] **4.2.4** Create UpdateLeadRequest DTO
  - [ ] All fields optional for partial updates
  - [ ] StatusId for status changes

### 4.3 Lead Service

- [ ] **4.3.1** Implement LeadService
  - [ ] GetByIdAsync - Get lead with all related data
  - [ ] GetListAsync - Paginated list with filters (status, source, assignee, search)
  - [ ] CreateAsync - Create lead with validation
  - [ ] UpdateAsync - Partial update support
  - [ ] DeleteAsync - Soft delete
  - [ ] BulkUpdateAsync - For bulk operations

- [ ] **4.3.2** Implement lead search
  - [ ] Search by name (first + last)
  - [ ] Search by email
  - [ ] Search by phone
  - [ ] Full-text search support

- [ ] **4.3.3** Implement lead filtering
  - [ ] Filter by status
  - [ ] Filter by source
  - [ ] Filter by assigned user
  - [ ] Filter by date range (created, updated)
  - [ ] Filter by tags

### 4.4 Lead Controller & Endpoints

- [ ] **4.4.1** Create LeadsController
  - [ ] GET `/api/v1/leads` - List leads with pagination/filters
  - [ ] GET `/api/v1/leads/{id}` - Get lead details
  - [ ] POST `/api/v1/leads` - Create lead
  - [ ] PATCH `/api/v1/leads/{id}` - Update lead
  - [ ] DELETE `/api/v1/leads/{id}` - Delete lead
  - [ ] POST `/api/v1/leads/bulk-update` - Bulk operations

- [ ] **4.4.2** Implement club-scoped access
  - [ ] All lead operations scoped to active club
  - [ ] Staff can only access assigned leads
  - [ ] Club Managers can access all club leads

### 4.5 Tag Management

- [ ] **4.5.1** Create TagService
  - [ ] GetTagsForClubAsync
  - [ ] CreateTagAsync
  - [ ] UpdateTagAsync
  - [ ] DeleteTagAsync

- [ ] **4.5.2** Create TagsController
  - [ ] GET `/api/v1/clubs/{clubId}/tags` - List club tags
  - [ ] POST `/api/v1/clubs/{clubId}/tags` - Create tag
  - [ ] PATCH `/api/v1/tags/{id}` - Update tag
  - [ ] DELETE `/api/v1/tags/{id}` - Delete tag

- [ ] **4.5.3** Implement lead-tag operations
  - [ ] AddTagToLeadAsync
  - [ ] RemoveTagFromLeadAsync
  - [ ] BulkAddTagsAsync

### 4.6 Unit Tests - Leads

- [ ] **4.6.1** LeadService tests
  - [ ] Test GetByIdAsync returns lead with related data
  - [ ] Test GetByIdAsync returns null for non-existent lead
  - [ ] Test GetListAsync returns paginated results
  - [ ] Test GetListAsync filters by status correctly
  - [ ] Test GetListAsync filters by source correctly
  - [ ] Test GetListAsync filters by assignee correctly
  - [ ] Test GetListAsync search finds by name
  - [ ] Test GetListAsync search finds by email
  - [ ] Test CreateAsync creates lead with all fields
  - [ ] Test CreateAsync sets ClubId from context
  - [ ] Test UpdateAsync updates only provided fields
  - [ ] Test UpdateAsync logs status changes
  - [ ] Test DeleteAsync soft deletes lead

- [ ] **4.6.2** Lead validation tests
  - [ ] Test FirstName is required
  - [ ] Test ContactMethodId is required
  - [ ] Test SourceId is required
  - [ ] Test Email format validation
  - [ ] Test Phone format validation
  - [ ] Test Gender accepts valid values only

- [ ] **4.6.3** TagService tests
  - [ ] Test GetTagsForClubAsync returns only club tags
  - [ ] Test CreateTagAsync creates tag in correct club
  - [ ] Test AddTagToLeadAsync adds tag to lead
  - [ ] Test RemoveTagFromLeadAsync removes tag

### 4.7 Integration Tests - Leads

- [ ] **4.7.1** Lead CRUD endpoint tests
  - [ ] Test GET /leads returns paginated list
  - [ ] Test GET /leads with filters returns filtered results
  - [ ] Test GET /leads/{id} returns lead details
  - [ ] Test POST /leads creates lead
  - [ ] Test PATCH /leads/{id} updates lead
  - [ ] Test DELETE /leads/{id} soft deletes

- [ ] **4.7.2** Lead authorization tests
  - [ ] Test Staff can only see assigned leads
  - [ ] Test ClubManager can see all club leads
  - [ ] Test SuperAdmin can see all leads
  - [ ] Test cross-club access is blocked

- [ ] **4.7.3** Tag endpoint tests
  - [ ] Test GET /clubs/{id}/tags returns club tags
  - [ ] Test POST /clubs/{id}/tags creates tag
  - [ ] Test tag operations on leads work correctly

---

## 5. Backend - Communication Logging (Notes Only)

### 5.1 CommunicationLog Entity

- [ ] **5.1.1** Create CommunicationLog entity
  ```csharp
  public class CommunicationLog
  {
      public Guid Id { get; set; }
      public Guid LeadId { get; set; }
      public Guid UserId { get; set; }
      public CommunicationType Type { get; set; } // Note only in Phase 1
      public CommunicationDirection Direction { get; set; }
      public string? Subject { get; set; }
      public string Content { get; set; }
      public DateTime Timestamp { get; set; }
      public DateTime CreatedAt { get; set; }
  }
  ```

- [ ] **5.1.2** Create CommunicationLog DTOs
  - [ ] CommunicationLogResponse DTO
  - [ ] CreateNoteRequest DTO
  - [ ] TimelineItemDto (for timeline view)

### 5.2 Communication Service

- [ ] **5.2.1** Implement CommunicationService
  - [ ] GetTimelineAsync - Paginated timeline for lead
  - [ ] CreateNoteAsync - Add note to lead
  - [ ] UpdateNoteAsync - Edit existing note
  - [ ] DeleteNoteAsync - Remove note

### 5.3 Communication Endpoints

- [ ] **5.3.1** Add to LeadsController or create dedicated controller
  - [ ] GET `/api/v1/leads/{id}/timeline` - Get lead timeline
  - [ ] POST `/api/v1/leads/{id}/notes` - Add note
  - [ ] PATCH `/api/v1/communications/{id}` - Update note
  - [ ] DELETE `/api/v1/communications/{id}` - Delete note

### 5.4 Unit Tests - Communications

- [ ] **5.4.1** CommunicationService tests
  - [ ] Test GetTimelineAsync returns paginated results
  - [ ] Test GetTimelineAsync filters by type
  - [ ] Test CreateNoteAsync creates note for lead
  - [ ] Test UpdateNoteAsync updates note content
  - [ ] Test DeleteNoteAsync removes note

### 5.5 Integration Tests - Communications

- [ ] **5.5.1** Timeline endpoint tests
  - [ ] Test GET /leads/{id}/timeline returns timeline
  - [ ] Test POST /leads/{id}/notes creates note
  - [ ] Test PATCH /communications/{id} updates note
  - [ ] Test DELETE /communications/{id} deletes note

---

## 6. Backend - Dashboard & Reports

### 6.1 Dashboard Service

- [ ] **6.1.1** Implement DashboardService
  - [ ] GetLeadCountsAsync - Total leads, by status
  - [ ] GetActivityMetricsAsync - Notes created today/week
  - [ ] GetNewsFeedAsync - Recent activity items

- [ ] **6.1.2** Create Dashboard DTOs
  - [ ] DashboardMetricsResponse
  - [ ] ActivityFeedItemDto

### 6.2 Dashboard Endpoints

- [ ] **6.2.1** Create DashboardController
  - [ ] GET `/api/v1/dashboard/metrics` - Get dashboard metrics
  - [ ] GET `/api/v1/dashboard/news-feed` - Get activity feed

### 6.3 Unit Tests - Dashboard

- [ ] **6.3.1** DashboardService tests
  - [ ] Test GetLeadCountsAsync returns correct counts
  - [ ] Test GetActivityMetricsAsync returns today's activity
  - [ ] Test GetNewsFeedAsync returns recent items

### 6.4 Integration Tests - Dashboard

- [ ] **6.4.1** Dashboard endpoint tests
  - [ ] Test GET /dashboard/metrics returns metrics
  - [ ] Test GET /dashboard/news-feed returns feed items
  - [ ] Test dashboard is scoped to user's clubs

---

## 7. Frontend - Project Setup & Infrastructure

### 7.1 Service Layer Setup

- [ ] **7.1.1** Create core services
  - [ ] Create `src/app/core/services/` directory structure
  - [ ] Create AuthService for authentication
  - [ ] Create ApiService as base HTTP service
  - [ ] Create StorageService for token storage

- [ ] **7.1.2** Create HTTP interceptors
  - [ ] AuthInterceptor - Add JWT to requests
  - [ ] RefreshTokenInterceptor - Handle token refresh
  - [ ] ErrorInterceptor - Global error handling

- [ ] **7.1.3** Create auth guard
  - [ ] AuthGuard - Check authentication
  - [ ] RoleGuard - Check user role permissions
  - [ ] ClubGuard - Ensure club is selected

### 7.2 State Management Setup

- [ ] **7.2.1** Set up Angular Signals store
  - [ ] Create AuthStore for user state
  - [ ] Create ClubStore for active club
  - [ ] Create LeadStore for lead list cache

- [ ] **7.2.2** Create store services
  - [ ] User state (current user, permissions)
  - [ ] Active club context
  - [ ] UI state (loading, errors)

### 7.3 Shared Components

- [ ] **7.3.1** Create shared UI components
  - [ ] LoadingSpinner component
  - [ ] ErrorMessage component
  - [ ] Toast/notification service
  - [ ] ConfirmDialog component
  - [ ] Pagination component

- [ ] **7.3.2** Create form components
  - [ ] FormField component with validation display
  - [ ] SelectDropdown component
  - [ ] DatePicker component
  - [ ] PhoneInput component

---

## 8. Frontend - Authentication Pages

### 8.1 Login Page

- [ ] **8.1.1** Create LoginComponent
  - [ ] Email input with validation
  - [ ] Password input with show/hide toggle
  - [ ] "Remember me" checkbox
  - [ ] Login button with loading state
  - [ ] Error message display
  - [ ] "Forgot password" link

- [ ] **8.1.2** Implement login flow
  - [ ] Call AuthService.login()
  - [ ] Store tokens securely
  - [ ] Redirect to dashboard on success
  - [ ] Display error on failure

- [ ] **8.1.3** Style login page
  - [ ] Centered card layout
  - [ ] Company branding
  - [ ] Mobile responsive

### 8.2 Password Reset Pages

- [ ] **8.2.1** Create ForgotPasswordComponent
  - [ ] Email input
  - [ ] Submit button
  - [ ] Success message after submission

- [ ] **8.2.2** Create ResetPasswordComponent
  - [ ] New password input
  - [ ] Confirm password input
  - [ ] Password strength indicator
  - [ ] Submit button

### 8.3 Unit Tests - Auth Pages

- [ ] **8.3.1** LoginComponent tests
  - [ ] Test form validation (required fields)
  - [ ] Test form validation (email format)
  - [ ] Test login button disabled when invalid
  - [ ] Test successful login redirects
  - [ ] Test error display on login failure

- [ ] **8.3.2** AuthService tests
  - [ ] Test login stores tokens
  - [ ] Test logout clears tokens
  - [ ] Test isAuthenticated returns correct state
  - [ ] Test token refresh works

---

## 9. Frontend - Layout & Navigation

### 9.1 Update Layout Component

- [ ] **9.1.1** Connect layout to auth state
  - [ ] Show/hide based on authentication
  - [ ] Display current user name
  - [ ] Display current user role

- [ ] **9.1.2** Connect club selector
  - [ ] Load user's accessible clubs from API
  - [ ] Store selected club in state
  - [ ] Trigger data refresh on club change

- [ ] **9.1.3** Implement navigation guards
  - [ ] Redirect to login if not authenticated
  - [ ] Redirect to club selector if no club selected
  - [ ] Show/hide menu items based on role

### 9.2 Unit Tests - Layout

- [ ] **9.2.1** Layout component tests
  - [ ] Test shows user name when authenticated
  - [ ] Test shows login when not authenticated
  - [ ] Test club selector shows user's clubs
  - [ ] Test club selection updates state

---

## 10. Frontend - Lead List Page

### 10.1 Connect to Backend

- [ ] **10.1.1** Create LeadService
  - [ ] getLeads() - Fetch paginated leads
  - [ ] getLead() - Fetch single lead
  - [ ] createLead() - Create new lead
  - [ ] updateLead() - Update lead
  - [ ] deleteLead() - Delete lead

- [ ] **10.1.2** Update PeopleComponent
  - [ ] Replace mock data with API calls
  - [ ] Implement pagination
  - [ ] Implement filters (status, source, assignee)
  - [ ] Implement search
  - [ ] Add loading states
  - [ ] Add error handling

- [ ] **10.1.3** Implement multi-select actions
  - [ ] Select all checkbox
  - [ ] Individual row selection
  - [ ] Bulk action toolbar

### 10.2 New Lead Modal

- [ ] **10.2.1** Create NewLeadModal component
  - [ ] First Name (required)
  - [ ] Last Name (required)
  - [ ] Email
  - [ ] Phone
  - [ ] Contact Method dropdown (required)
  - [ ] Marketing Source dropdown (required)
  - [ ] Assigned To dropdown
  - [ ] Tags input
  - [ ] Notes textarea
  - [ ] Birthday picker
  - [ ] Gender dropdown

- [ ] **10.2.2** Implement form validation
  - [ ] Required field validation
  - [ ] Email format validation
  - [ ] Phone format validation

- [ ] **10.2.3** Implement submit flow
  - [ ] Call LeadService.createLead()
  - [ ] Close modal on success
  - [ ] Refresh lead list
  - [ ] Show success toast

### 10.3 Unit Tests - Lead List

- [ ] **10.3.1** PeopleComponent tests
  - [ ] Test loads leads on init
  - [ ] Test displays lead list
  - [ ] Test pagination works
  - [ ] Test filter by status
  - [ ] Test search by name
  - [ ] Test multi-select functionality

- [ ] **10.3.2** NewLeadModal tests
  - [ ] Test form validation
  - [ ] Test required fields
  - [ ] Test submit creates lead
  - [ ] Test cancel closes modal

---

## 11. Frontend - Lead Profile Page

### 11.1 Connect to Backend

- [ ] **11.1.1** Update ProfileDetailComponent
  - [ ] Load lead data from API
  - [ ] Load timeline from API
  - [ ] Add loading states
  - [ ] Add error handling

- [ ] **11.1.2** Implement timeline
  - [ ] Display notes from API
  - [ ] Paginate timeline
  - [ ] Filter timeline by type

### 11.2 Edit Person Modal

- [ ] **11.2.1** Update EditPersonModal
  - [ ] Pre-populate form with lead data
  - [ ] Implement all field edits
  - [ ] Handle tag add/remove

- [ ] **11.2.2** Implement save flow
  - [ ] Call LeadService.updateLead()
  - [ ] Close modal on success
  - [ ] Refresh lead data
  - [ ] Show success toast

- [ ] **11.2.3** Implement delete flow
  - [ ] Confirm dialog before delete
  - [ ] Call LeadService.deleteLead()
  - [ ] Navigate back to list
  - [ ] Show success toast

### 11.3 Add Note Modal

- [ ] **11.3.1** Create AddNoteModal component
  - [ ] Note content textarea
  - [ ] Submit button
  - [ ] Cancel button

- [ ] **11.3.2** Implement submit flow
  - [ ] Call API to create note
  - [ ] Update timeline
  - [ ] Show success toast

### 11.4 Unit Tests - Profile Page

- [ ] **11.4.1** ProfileDetailComponent tests
  - [ ] Test loads lead on init
  - [ ] Test displays lead info
  - [ ] Test displays timeline
  - [ ] Test timeline pagination
  - [ ] Test opens edit modal

- [ ] **11.4.2** EditPersonModal tests
  - [ ] Test pre-populates form
  - [ ] Test save updates lead
  - [ ] Test delete removes lead

- [ ] **11.4.3** AddNoteModal tests
  - [ ] Test creates note
  - [ ] Test updates timeline

---

## 12. Frontend - Home Dashboard

### 12.1 Connect to Backend

- [ ] **12.1.1** Create DashboardService
  - [ ] getMetrics() - Fetch dashboard metrics
  - [ ] getNewsFeed() - Fetch activity feed

- [ ] **12.1.2** Update HomeComponent
  - [ ] Load metrics from API
  - [ ] Load news feed from API
  - [ ] Add loading states
  - [ ] Add error handling

- [ ] **12.1.3** Display metrics
  - [ ] Lead count cards
  - [ ] Activity metrics
  - [ ] Simple charts (lead by status)

### 12.2 Unit Tests - Dashboard

- [ ] **12.2.1** HomeComponent tests
  - [ ] Test loads metrics on init
  - [ ] Test displays lead counts
  - [ ] Test displays news feed
  - [ ] Test refresh updates data

---

## 13. E2E Tests - Phase 1

### 13.1 Authentication E2E Tests

- [ ] **13.1.1** Login flow
  - [ ] Navigate to login page
  - [ ] Enter valid credentials
  - [ ] Submit form
  - [ ] Verify redirect to dashboard
  - [ ] Verify user name displayed

- [ ] **13.1.2** Login error handling
  - [ ] Enter invalid credentials
  - [ ] Verify error message displayed
  - [ ] Verify stays on login page

- [ ] **13.1.3** Logout flow
  - [ ] Click logout
  - [ ] Verify redirect to login
  - [ ] Verify cannot access protected routes

- [ ] **13.1.4** Session persistence
  - [ ] Login with "Remember me"
  - [ ] Close and reopen browser
  - [ ] Verify still authenticated

### 13.2 Lead Management E2E Tests

- [ ] **13.2.1** View lead list
  - [ ] Navigate to /people
  - [ ] Verify lead list displayed
  - [ ] Verify pagination works
  - [ ] Verify filters work

- [ ] **13.2.2** Create new lead
  - [ ] Click "New Person" button
  - [ ] Fill in required fields
  - [ ] Submit form
  - [ ] Verify lead appears in list
  - [ ] Verify success toast

- [ ] **13.2.3** View lead profile
  - [ ] Click on lead in list
  - [ ] Verify navigates to profile page
  - [ ] Verify lead info displayed
  - [ ] Verify timeline displayed

- [ ] **13.2.4** Edit lead
  - [ ] Open edit modal
  - [ ] Change lead name
  - [ ] Save changes
  - [ ] Verify name updated

- [ ] **13.2.5** Add note to lead
  - [ ] Open add note modal
  - [ ] Enter note content
  - [ ] Submit
  - [ ] Verify note appears in timeline

- [ ] **13.2.6** Delete lead
  - [ ] Open edit modal
  - [ ] Click delete
  - [ ] Confirm deletion
  - [ ] Verify lead removed from list

### 13.3 Club Switching E2E Tests

- [ ] **13.3.1** Switch clubs
  - [ ] Login as user with multiple clubs
  - [ ] Switch to different club
  - [ ] Verify lead list refreshes
  - [ ] Verify shows correct club's leads

### 13.4 Dashboard E2E Tests

- [ ] **13.4.1** View dashboard
  - [ ] Navigate to home
  - [ ] Verify metrics displayed
  - [ ] Verify news feed displayed

---

## 14. Deployment - Phase 1

### 14.1 Backend Deployment

- [ ] **14.1.1** Prepare for deployment
  - [ ] Configure production appsettings
  - [ ] Set up environment variables
  - [ ] Configure logging for production

- [ ] **14.1.2** Database setup
  - [ ] Create production database
  - [ ] Run migrations
  - [ ] Seed initial data

- [ ] **14.1.3** Deploy to AWS
  - [ ] Build Docker image
  - [ ] Push to ECR
  - [ ] Deploy to ECS Fargate
  - [ ] Configure load balancer
  - [ ] Set up SSL certificate

### 14.2 Frontend Deployment

- [ ] **14.2.1** Build for production
  - [ ] Configure environment.prod.ts
  - [ ] Run `ng build --configuration=production`
  - [ ] Verify bundle size

- [ ] **14.2.2** Deploy to Vercel
  - [ ] Connect repository
  - [ ] Configure build settings
  - [ ] Set environment variables
  - [ ] Deploy

### 14.3 Post-Deployment Verification

- [ ] **14.3.1** Verify functionality
  - [ ] Test login flow
  - [ ] Test lead creation
  - [ ] Test lead editing
  - [ ] Test dashboard

- [ ] **14.3.2** Monitor
  - [ ] Check application logs
  - [ ] Monitor error rates
  - [ ] Check performance metrics

---

## Quick Reference - Files to Create/Modify

### Backend Files
| File | Description |
|------|-------------|
| `GymSales.Core/Entities/*.cs` | All entity classes |
| `GymSales.Core/DTOs/*.cs` | All DTO classes |
| `GymSales.Core/Interfaces/*.cs` | Service interfaces |
| `GymSales.Infrastructure/Data/ApplicationDbContext.cs` | Database context |
| `GymSales.Infrastructure/Services/*.cs` | Service implementations |
| `GymSales.API/Controllers/*.cs` | API controllers |
| `GymSales.API/Program.cs` | Application startup |

### Frontend Files
| File | Description |
|------|-------------|
| `src/app/core/services/auth.service.ts` | Authentication service |
| `src/app/core/services/lead.service.ts` | Lead service |
| `src/app/core/interceptors/*.ts` | HTTP interceptors |
| `src/app/core/guards/*.ts` | Route guards |
| `src/app/pages/login/*` | Login page |
| `src/app/pages/people/*` | Lead list updates |
| `src/app/pages/profile-detail/*` | Lead profile updates |

---

**Last Review Date:** 2025-12-14
**Status:** Ready for implementation
