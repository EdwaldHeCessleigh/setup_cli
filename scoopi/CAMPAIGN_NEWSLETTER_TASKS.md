# Campaign & Newsletter System - Implementation Tasks

**Last Updated:** 2025-12-05
**PRD Reference:** `/Users/edwaldhe/Documents/project/scoopi-cms/PRD-campaign-newsletter-system.md`

## Overview

This document provides actionable implementation tasks for the Campaign & Newsletter Management System, which introduces:
- Newsletter subscription management via the website StayUpdated form
- Subscriber groups (default, condition-based, merged)
- Campaign creation with Beefree email editor
- Campaign sending and tracking via SendGrid
- Unsubscribe handling with secure tokens

## Current State
- StayUpdated component exists in scoopi-website but is not connected to backend
- Email template system with Beefree editor exists for transactional emails
- SendGrid integration exists for transactional emails
- No marketing campaign system exists
- No newsletter subscriber management

---

## Phase 1: Database Schema & Core Entities

### 1.1 Backend - Newsletter Subscriber Entity

- [x] **1.1.0** Create NewsletterSubscriber entity

  - [x] Create `NewsletterSubscriber.cs` in `Scoopi.Core/Entities`
    ```csharp
    public class NewsletterSubscriber
    {
        public Guid Id { get; set; }
        public string Email { get; set; }  // unique, required
        public string FirstName { get; set; }
        public string? LastName { get; set; }
        public string? Message { get; set; }

        // Subscription status
        public bool IsActive { get; set; } = true;
        public bool IsConfirmed { get; set; } = false;
        public DateTime? ConfirmedAt { get; set; }
        public DateTime SubscribedAt { get; set; }
        public DateTime? UnsubscribedAt { get; set; }

        // Tracking
        public string Source { get; set; }  // website_stay_updated, booking_checkout, manual
        public string? UnsubscribeToken { get; set; }
        public string? ConfirmationToken { get; set; }
        public Guid? CustomerId { get; set; }
        public Guid? PreferredLocationId { get; set; }

        // Timestamps
        public DateTime CreatedAt { get; set; }
        public DateTime UpdatedAt { get; set; }

        // Navigation
        public Customer? Customer { get; set; }
        public Location? PreferredLocation { get; set; }
        public ICollection<SubscriberGroupMembership> GroupMemberships { get; set; }
    }
    ```

- [x] **1.1.1** Create `NewsletterSubscriberConfiguration.cs` in `Scoopi.Infrastructure/Data/Configurations`
  ```csharp
  public class NewsletterSubscriberConfiguration : IEntityTypeConfiguration<NewsletterSubscriber>
  {
      public void Configure(EntityTypeBuilder<NewsletterSubscriber> builder)
      {
          builder.ToTable("NewsletterSubscribers");
          builder.HasKey(x => x.Id);
          builder.Property(x => x.Email).IsRequired().HasMaxLength(255);
          builder.HasIndex(x => x.Email).IsUnique();
          builder.Property(x => x.FirstName).IsRequired().HasMaxLength(100);
          builder.Property(x => x.LastName).HasMaxLength(100);
          builder.Property(x => x.Source).IsRequired().HasMaxLength(50);
          builder.Property(x => x.UnsubscribeToken).HasMaxLength(100);
          builder.HasIndex(x => x.UnsubscribeToken).IsUnique();
          builder.Property(x => x.ConfirmationToken).HasMaxLength(100);

          builder.HasOne(x => x.Customer)
              .WithMany()
              .HasForeignKey(x => x.CustomerId)
              .OnDelete(DeleteBehavior.SetNull);

          builder.HasOne(x => x.PreferredLocation)
              .WithMany()
              .HasForeignKey(x => x.PreferredLocationId)
              .OnDelete(DeleteBehavior.SetNull);

          builder.HasIndex(x => new { x.IsActive, x.IsConfirmed });
      }
  }
  ```

### 1.2 Backend - Subscriber Group Entities

- [x] **1.2.0** Create SubscriberGroupType enum
  ```csharp
  public enum SubscriberGroupType
  {
      Default = 0,      // Default newsletter group
      Condition = 1,    // Dynamic condition-based
      Merged = 2,       // Merged from multiple groups
      Manual = 3        // Manually curated list
  }
  ```

- [x] **1.2.1** Create `SubscriberGroup.cs` entity
  ```csharp
  public class SubscriberGroup
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public string Slug { get; set; }  // unique, auto-generated
      public string? Description { get; set; }

      // Group type
      public SubscriberGroupType Type { get; set; }
      public bool IsSystem { get; set; } = false;

      // For condition-based groups
      public string? ConditionJson { get; set; }

      // For merged groups
      public string? SourceGroupIdsJson { get; set; }  // JSON array of Guids

      // Stats (cached)
      public int SubscriberCount { get; set; }
      public DateTime? LastCalculatedAt { get; set; }

      // Timestamps
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
      public Guid CreatedByStaffId { get; set; }

      // Navigation
      public User CreatedByStaff { get; set; }
      public ICollection<SubscriberGroupMembership> Memberships { get; set; }
      public ICollection<Campaign> Campaigns { get; set; }
  }
  ```

- [x] **1.2.2** Create `SubscriberGroupMembership.cs` entity
  ```csharp
  public class SubscriberGroupMembership
  {
      public Guid Id { get; set; }
      public Guid SubscriberGroupId { get; set; }
      public Guid? NewsletterSubscriberId { get; set; }
      public Guid? CustomerId { get; set; }
      public DateTime AddedAt { get; set; }

      // Navigation
      public SubscriberGroup Group { get; set; }
      public NewsletterSubscriber? Subscriber { get; set; }
      public Customer? Customer { get; set; }
  }
  ```

- [x] **1.2.3** Create `SubscriberGroupConfiguration.cs`
- [x] **1.2.4** Create `SubscriberGroupMembershipConfiguration.cs`

### 1.3 Backend - Campaign Entities

- [x] **1.3.0** Create CampaignStatus enum
  ```csharp
  public enum CampaignStatus
  {
      Draft = 0,
      Scheduled = 1,
      Sending = 2,
      Sent = 3,
      Paused = 4,
      Cancelled = 5,
      Failed = 6
  }
  ```

- [x] **1.3.1** Create CampaignRecipientStatus enum
  ```csharp
  public enum CampaignRecipientStatus
  {
      Pending = 0,
      Sent = 1,
      Delivered = 2,
      Opened = 3,
      Clicked = 4,
      Bounced = 5,
      Failed = 6,
      Unsubscribed = 7,
      SpamComplaint = 8
  }
  ```

- [x] **1.3.2** Create `Campaign.cs` entity
  ```csharp
  public class Campaign
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public string Slug { get; set; }
      public string? Description { get; set; }

      // Email content
      public string Subject { get; set; }
      public string? PreviewText { get; set; }
      public string HtmlBody { get; set; }
      public string? TextBody { get; set; }
      public string? BeeDesignJson { get; set; }

      // Template reference
      public Guid? EmailTemplateId { get; set; }

      // Target audience
      public Guid SubscriberGroupId { get; set; }

      // Status and scheduling
      public CampaignStatus Status { get; set; }
      public DateTime? ScheduledAt { get; set; }
      public DateTime? StartedAt { get; set; }
      public DateTime? CompletedAt { get; set; }

      // Sender info
      public string? FromName { get; set; }
      public string? ReplyTo { get; set; }

      // Tracking
      public bool TrackOpens { get; set; } = true;
      public bool TrackClicks { get; set; } = true;

      // Timestamps
      public DateTime CreatedAt { get; set; }
      public DateTime UpdatedAt { get; set; }
      public Guid CreatedByStaffId { get; set; }

      // Navigation
      public EmailTemplate? EmailTemplate { get; set; }
      public SubscriberGroup SubscriberGroup { get; set; }
      public User CreatedByStaff { get; set; }
      public CampaignMetrics? Metrics { get; set; }
      public ICollection<CampaignRecipient> Recipients { get; set; }
  }
  ```

- [x] **1.3.3** Create `CampaignMetrics.cs` entity
  ```csharp
  public class CampaignMetrics
  {
      public Guid Id { get; set; }
      public Guid CampaignId { get; set; }

      // Counts
      public int TotalRecipients { get; set; }
      public int EmailsSent { get; set; }
      public int EmailsDelivered { get; set; }
      public int EmailsBounced { get; set; }
      public int EmailsOpened { get; set; }
      public int UniqueOpens { get; set; }
      public int EmailsClicked { get; set; }
      public int UniqueClicks { get; set; }
      public int Unsubscribes { get; set; }
      public int SpamComplaints { get; set; }

      // Rates
      public decimal DeliveryRate { get; set; }
      public decimal OpenRate { get; set; }
      public decimal ClickRate { get; set; }
      public decimal UnsubscribeRate { get; set; }

      public DateTime LastUpdatedAt { get; set; }

      // Navigation
      public Campaign Campaign { get; set; }
  }
  ```

- [x] **1.3.4** Create `CampaignRecipient.cs` entity
  ```csharp
  public class CampaignRecipient
  {
      public Guid Id { get; set; }
      public Guid CampaignId { get; set; }
      public string Email { get; set; }
      public Guid? NewsletterSubscriberId { get; set; }
      public Guid? CustomerId { get; set; }

      // Status tracking
      public CampaignRecipientStatus Status { get; set; }
      public DateTime? SentAt { get; set; }
      public DateTime? DeliveredAt { get; set; }
      public DateTime? OpenedAt { get; set; }
      public DateTime? ClickedAt { get; set; }
      public DateTime? UnsubscribedAt { get; set; }
      public DateTime? BouncedAt { get; set; }

      // Tracking
      public int OpenCount { get; set; }
      public int ClickCount { get; set; }
      public string? ErrorMessage { get; set; }

      // Unsubscribe token for this email
      public string UnsubscribeToken { get; set; }

      // Navigation
      public Campaign Campaign { get; set; }
      public NewsletterSubscriber? Subscriber { get; set; }
      public Customer? Customer { get; set; }
  }
  ```

- [x] **1.3.5** Create `CampaignConfiguration.cs`
- [x] **1.3.6** Create `CampaignMetricsConfiguration.cs`
- [x] **1.3.7** Create `CampaignRecipientConfiguration.cs`

### 1.4 Database Migration

- [x] **1.4.0** Add DbSets to `ApplicationDbContext`
  ```csharp
  public DbSet<NewsletterSubscriber> NewsletterSubscribers { get; set; }
  public DbSet<SubscriberGroup> SubscriberGroups { get; set; }
  public DbSet<SubscriberGroupMembership> SubscriberGroupMemberships { get; set; }
  public DbSet<Campaign> Campaigns { get; set; }
  public DbSet<CampaignMetrics> CampaignMetrics { get; set; }
  public DbSet<CampaignRecipient> CampaignRecipients { get; set; }
  ```

- [x] **1.4.1** Create EF Core migration
  ```bash
  dotnet ef migrations add AddCampaignNewsletterSystem
  dotnet ef database update
  ```

- [x] **1.4.2** Add database indexes for performance
  - `NewsletterSubscribers.Email` (unique)
  - `NewsletterSubscribers.UnsubscribeToken` (unique)
  - `NewsletterSubscribers.IsActive, IsConfirmed`
  - `SubscriberGroups.Slug` (unique)
  - `Campaigns.Slug` (unique)
  - `Campaigns.Status`
  - `CampaignRecipients.CampaignId`
  - `CampaignRecipients.UnsubscribeToken` (unique)
  - `CampaignRecipients.Email`

- [x] **1.4.3** Seed default newsletter group
  ```sql
  INSERT INTO "SubscriberGroups" ("Id", "Name", "Slug", "Description", "Type", "IsSystem", "CreatedByStaffId", "CreatedAt", "UpdatedAt")
  VALUES (
      '00000000-0000-0000-0000-000000000100',
      'Newsletter Subscribers',
      'default-newsletter',
      'Default group for all newsletter subscribers from the website',
      0,
      true,
      '11111111-1111-1111-1111-111111111111',
      CURRENT_TIMESTAMP,
      CURRENT_TIMESTAMP
  );
  ```

---

## Phase 2: Core Backend Services

### 2.1 Newsletter Subscriber Service

- [x] **2.1.0** Create DTOs in `Scoopi.Core/DTOs/NewsletterDtos.cs`
  ```csharp
  public class NewsletterSubscribeRequest
  {
      public string Email { get; set; }
      public string FirstName { get; set; }
      public string? LastName { get; set; }
      public string? Message { get; set; }
      public string Source { get; set; } = "website_stay_updated";
  }

  public class NewsletterSubscribeResponse
  {
      public bool Success { get; set; }
      public string Message { get; set; }
      public bool RequiresConfirmation { get; set; }
  }

  public class NewsletterSubscriberResponse
  {
      public Guid Id { get; set; }
      public string Email { get; set; }
      public string FirstName { get; set; }
      public string? LastName { get; set; }
      public bool IsActive { get; set; }
      public bool IsConfirmed { get; set; }
      public DateTime? ConfirmedAt { get; set; }
      public DateTime SubscribedAt { get; set; }
      public string Source { get; set; }
      public Guid? CustomerId { get; set; }
  }

  public class UpdateSubscriberRequest
  {
      public string? FirstName { get; set; }
      public string? LastName { get; set; }
      public bool? IsActive { get; set; }
      public Guid? PreferredLocationId { get; set; }
  }

  public class SubscriberQueryParams
  {
      public string? Search { get; set; }
      public bool? IsActive { get; set; }
      public bool? IsConfirmed { get; set; }
      public string? Source { get; set; }
      public int Page { get; set; } = 1;
      public int PageSize { get; set; } = 20;
  }
  ```

- [x] **2.1.1** Create `INewsletterService` interface in `Scoopi.Core/Interfaces`
  ```csharp
  public interface INewsletterService
  {
      Task<NewsletterSubscribeResponse> SubscribeAsync(NewsletterSubscribeRequest request);
      Task<bool> ConfirmSubscriptionAsync(string token);
      Task<bool> UnsubscribeAsync(string token);
      Task<NewsletterSubscriberResponse?> GetByEmailAsync(string email);
      Task<NewsletterSubscriberResponse?> GetByIdAsync(Guid id);
      Task<PagedResult<NewsletterSubscriberResponse>> GetAllAsync(SubscriberQueryParams query);
      Task<NewsletterSubscriberResponse> CreateAsync(NewsletterSubscribeRequest request, Guid staffId);
      Task<NewsletterSubscriberResponse> UpdateAsync(Guid id, UpdateSubscriberRequest request);
      Task DeleteAsync(Guid id);
      Task<byte[]> ExportToCsvAsync(SubscriberQueryParams query);
  }
  ```

- [x] **2.1.2** Implement `NewsletterService` in `Scoopi.Infrastructure/Services`
  - [x] `SubscribeAsync`:
    - Check if email already exists
    - If exists and unsubscribed: reactivate with new confirmation
    - If exists and active: return already subscribed
    - Generate unique confirmation token
    - Create subscriber with IsConfirmed = false
    - Add to default newsletter group
    - Send confirmation email
  - [x] `ConfirmSubscriptionAsync`:
    - Find by confirmation token
    - Validate token not expired (24 hours)
    - Set IsConfirmed = true, ConfirmedAt = now
    - Clear confirmation token
  - [x] `UnsubscribeAsync`:
    - Find by unsubscribe token
    - Set IsActive = false, UnsubscribedAt = now

- [x] **2.1.3** Create token generator utility
  ```csharp
  public static class TokenGenerator
  {
      public static string GenerateSecureToken(int length = 32)
      {
          var bytes = new byte[length];
          using (var rng = RandomNumberGenerator.Create())
          {
              rng.GetBytes(bytes);
          }
          return Convert.ToBase64String(bytes)
              .Replace("+", "-")
              .Replace("/", "_")
              .Replace("=", "");
      }
  }
  ```

### 2.2 Subscriber Group Service

- [x] **2.2.0** Create DTOs in `Scoopi.Core/DTOs/SubscriberGroupDtos.cs`
  ```csharp
  public class CreateSubscriberGroupRequest
  {
      public string Name { get; set; }
      public string? Description { get; set; }
      public SubscriberGroupType Type { get; set; }
      public string? ConditionJson { get; set; }
      public List<Guid>? SourceGroupIds { get; set; }
  }

  public class UpdateSubscriberGroupRequest
  {
      public string? Name { get; set; }
      public string? Description { get; set; }
      public string? ConditionJson { get; set; }
  }

  public class SubscriberGroupResponse
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public string Slug { get; set; }
      public string? Description { get; set; }
      public SubscriberGroupType Type { get; set; }
      public bool IsSystem { get; set; }
      public int SubscriberCount { get; set; }
      public DateTime? LastCalculatedAt { get; set; }
      public DateTime CreatedAt { get; set; }
  }

  public class GroupMemberResponse
  {
      public Guid Id { get; set; }
      public string Email { get; set; }
      public string FirstName { get; set; }
      public string? LastName { get; set; }
      public DateTime AddedAt { get; set; }
      public bool IsFromCustomer { get; set; }
  }

  public class MergeGroupsRequest
  {
      public string Name { get; set; }
      public string? Description { get; set; }
      public List<Guid> GroupIds { get; set; }
  }
  ```

- [x] **2.2.1** Create `ISubscriberGroupService` interface
  ```csharp
  public interface ISubscriberGroupService
  {
      Task<SubscriberGroupResponse> CreateAsync(CreateSubscriberGroupRequest request, Guid staffId);
      Task<SubscriberGroupResponse> UpdateAsync(Guid id, UpdateSubscriberGroupRequest request);
      Task DeleteAsync(Guid id);
      Task<SubscriberGroupResponse?> GetByIdAsync(Guid id);
      Task<List<SubscriberGroupResponse>> GetAllAsync();
      Task<PagedResult<GroupMemberResponse>> GetMembersAsync(Guid groupId, int page, int pageSize);
      Task AddMemberAsync(Guid groupId, Guid? subscriberId, Guid? customerId);
      Task RemoveMemberAsync(Guid groupId, Guid membershipId);
      Task<SubscriberGroupResponse> MergeGroupsAsync(MergeGroupsRequest request, Guid staffId);
      Task RefreshConditionGroupAsync(Guid groupId);
      Task<int> PreviewConditionAsync(string conditionJson);
  }
  ```

- [x] **2.2.2** Implement `SubscriberGroupService`
  - [x] `CreateAsync`:
    - Generate unique slug from name
    - For Condition groups: validate JSON schema
    - For Merged groups: deduplicate members from source groups
    - Calculate initial subscriber count
  - [x] `MergeGroupsAsync`:
    - Collect all members from source groups
    - Deduplicate by email
    - Create new Merged type group
    - Store source group IDs in SourceGroupIdsJson
  - [x] `RefreshConditionGroupAsync`:
    - Re-evaluate condition query
    - Update memberships
    - Update SubscriberCount and LastCalculatedAt
  - [x] `PreviewConditionAsync`:
    - Execute condition query without saving
    - Return matching count

- [x] **2.2.3** Implement condition evaluator
  ```csharp
  public interface IConditionEvaluator
  {
      IQueryable<GroupMemberResult> BuildQuery(string conditionJson);
  }
  ```
  - Parse condition JSON
  - Build dynamic LINQ query
  - Support AND/OR grouping
  - Support nested conditions

### 2.3 Campaign Service

- [x] **2.3.0** Create DTOs in `Scoopi.Core/DTOs/CampaignDtos.cs`
  ```csharp
  public class CreateCampaignRequest
  {
      public string Name { get; set; }
      public string? Description { get; set; }
      public Guid SubscriberGroupId { get; set; }
      public Guid? EmailTemplateId { get; set; }
      public string Subject { get; set; }
      public string? PreviewText { get; set; }
      public string HtmlBody { get; set; }
      public string? TextBody { get; set; }
      public string? BeeDesignJson { get; set; }
      public string? FromName { get; set; }
      public string? ReplyTo { get; set; }
      public bool TrackOpens { get; set; } = true;
      public bool TrackClicks { get; set; } = true;
  }

  public class UpdateCampaignRequest
  {
      public string? Name { get; set; }
      public string? Description { get; set; }
      public Guid? SubscriberGroupId { get; set; }
      public string? Subject { get; set; }
      public string? PreviewText { get; set; }
      public string? HtmlBody { get; set; }
      public string? TextBody { get; set; }
      public string? BeeDesignJson { get; set; }
      public string? FromName { get; set; }
      public string? ReplyTo { get; set; }
  }

  public class CampaignResponse
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public string Slug { get; set; }
      public string? Description { get; set; }
      public string Subject { get; set; }
      public CampaignStatus Status { get; set; }
      public DateTime? ScheduledAt { get; set; }
      public DateTime? SentAt { get; set; }
      public int RecipientCount { get; set; }
      public CampaignMetricsResponse? Metrics { get; set; }
      public SubscriberGroupResponse? SubscriberGroup { get; set; }
      public DateTime CreatedAt { get; set; }
  }

  public class CampaignDetailResponse : CampaignResponse
  {
      public string? PreviewText { get; set; }
      public string HtmlBody { get; set; }
      public string? BeeDesignJson { get; set; }
      public string? FromName { get; set; }
      public string? ReplyTo { get; set; }
      public bool TrackOpens { get; set; }
      public bool TrackClicks { get; set; }
  }

  public class CampaignMetricsResponse
  {
      public int TotalRecipients { get; set; }
      public int EmailsSent { get; set; }
      public int EmailsDelivered { get; set; }
      public int EmailsBounced { get; set; }
      public int UniqueOpens { get; set; }
      public int UniqueClicks { get; set; }
      public int Unsubscribes { get; set; }
      public decimal OpenRate { get; set; }
      public decimal ClickRate { get; set; }
      public decimal UnsubscribeRate { get; set; }
  }

  public class CampaignRecipientResponse
  {
      public Guid Id { get; set; }
      public string Email { get; set; }
      public CampaignRecipientStatus Status { get; set; }
      public DateTime? SentAt { get; set; }
      public DateTime? OpenedAt { get; set; }
      public DateTime? ClickedAt { get; set; }
      public int OpenCount { get; set; }
      public int ClickCount { get; set; }
  }

  public class ScheduleCampaignRequest
  {
      public DateTime ScheduledAt { get; set; }
  }

  public class SendTestEmailRequest
  {
      public string TestEmail { get; set; }
  }

  public class CampaignQueryParams
  {
      public CampaignStatus? Status { get; set; }
      public string? Search { get; set; }
      public DateTime? DateFrom { get; set; }
      public DateTime? DateTo { get; set; }
      public int Page { get; set; } = 1;
      public int PageSize { get; set; } = 20;
  }
  ```

- [x] **2.3.1** Create `ICampaignService` interface
  ```csharp
  public interface ICampaignService
  {
      Task<CampaignResponse> CreateAsync(CreateCampaignRequest request, Guid staffId);
      Task<CampaignDetailResponse> UpdateAsync(Guid id, UpdateCampaignRequest request);
      Task DeleteAsync(Guid id);
      Task<CampaignDetailResponse?> GetByIdAsync(Guid id);
      Task<PagedResult<CampaignResponse>> GetAllAsync(CampaignQueryParams query);
      Task<CampaignResponse> SendAsync(Guid id);
      Task ScheduleAsync(Guid id, DateTime scheduledAt);
      Task PauseAsync(Guid id);
      Task ResumeAsync(Guid id);
      Task CancelAsync(Guid id);
      Task<bool> SendTestAsync(Guid id, string testEmail);
      Task<CampaignMetricsResponse> GetMetricsAsync(Guid id);
      Task<PagedResult<CampaignRecipientResponse>> GetRecipientsAsync(Guid id, int page, int pageSize);
      Task<byte[]> ExportRecipientsAsync(Guid id);
      Task UpdateMetricsFromWebhookAsync(Guid campaignId, string eventType, string email);
  }
  ```

- [x] **2.3.2** Implement `CampaignService`
  - [x] `CreateAsync`:
    - Generate unique slug
    - Validate subscriber group exists
    - Set Status = Draft
    - Create CampaignMetrics record
  - [x] `SendAsync`:
    - Validate Status = Draft or Scheduled
    - Set Status = Sending, StartedAt = now
    - Populate CampaignRecipients from subscriber group
    - Generate unique unsubscribe token per recipient
    - Queue emails for sending (use background job)
  - [x] `SendTestAsync`:
    - Send single email to test address
    - Use campaign content with placeholder merge tags
  - [x] `UpdateMetricsFromWebhookAsync`:
    - Update recipient status
    - Recalculate campaign metrics

### 2.4 Campaign Email Sender

- [x] **2.4.0** Create `ICampaignEmailSender` interface
  ```csharp
  public interface ICampaignEmailSender
  {
      Task<bool> SendCampaignEmailAsync(Campaign campaign, CampaignRecipient recipient);
      Task SendBatchAsync(Campaign campaign, List<CampaignRecipient> recipients);
  }
  ```

- [x] **2.4.1** Implement `CampaignEmailSender`
  - [x] Replace merge tags in HTML body:
    - `{{firstName}}` → recipient first name
    - `{{lastName}}` → recipient last name
    - `{{email}}` → recipient email
    - `{{unsubscribeUrl}}` → unique unsubscribe URL
    - `{{viewInBrowserUrl}}` → view in browser URL
  - [x] Add tracking pixel for opens (if enabled)
  - [x] Wrap links for click tracking (if enabled)
  - [x] Send via SendGrid with custom headers for tracking
  - [x] Handle SendGrid rate limits (100 emails/second)

---

## Phase 3: API Controllers

### 3.1 Newsletter Subscriber Controller (Admin)

- [x] **3.1.0** Create `NewsletterSubscribersController`
  ```csharp
  [ApiController]
  [Route("api/newsletter-subscribers")]
  [Authorize]
  public class NewsletterSubscribersController : ControllerBase
  ```

  - [x] `GET /api/newsletter-subscribers` - List all subscribers
    - Query params: search, isActive, isConfirmed, source, page, pageSize
    - Requires: `communications.campaign.subscribers` permission
  - [x] `GET /api/newsletter-subscribers/{id}` - Get subscriber details
  - [x] `POST /api/newsletter-subscribers` - Create subscriber (manual)
  - [x] `PUT /api/newsletter-subscribers/{id}` - Update subscriber
  - [x] `DELETE /api/newsletter-subscribers/{id}` - Delete subscriber
  - [x] `GET /api/newsletter-subscribers/export` - Export to CSV

### 3.2 Public Newsletter Controller

- [x] **3.2.0** Create `PublicNewsletterController`
  ```csharp
  [ApiController]
  [Route("api/public/newsletters")]
  public class PublicNewsletterController : ControllerBase
  ```

  - [x] `POST /api/public/newsletters/subscribe` - Public subscription
    - No authentication required
    - Rate limit: 5 requests per IP per hour
    - Body: NewsletterSubscribeRequest
    - Returns: NewsletterSubscribeResponse
  - [x] `GET /api/public/newsletters/confirm` - Confirm subscription
    - Query param: token
    - Redirects to success/error page
  - [x] `GET /api/public/newsletters/unsubscribe` - Unsubscribe
    - Query param: token
    - Redirects to unsubscribe confirmation page

### 3.3 Subscriber Groups Controller

- [x] **3.3.0** Create `SubscriberGroupsController`
  ```csharp
  [ApiController]
  [Route("api/subscriber-groups")]
  [Authorize]
  public class SubscriberGroupsController : ControllerBase
  ```

  - [x] `GET /api/subscriber-groups` - List all groups
  - [x] `GET /api/subscriber-groups/{id}` - Get group details
  - [x] `POST /api/subscriber-groups` - Create group
  - [x] `PUT /api/subscriber-groups/{id}` - Update group
  - [x] `DELETE /api/subscriber-groups/{id}` - Delete group (non-system only)
  - [x] `GET /api/subscriber-groups/{id}/members` - Get group members
    - Query params: page, pageSize
  - [x] `POST /api/subscriber-groups/{id}/members` - Add member
    - Body: { subscriberId?, customerId? }
  - [x] `DELETE /api/subscriber-groups/{id}/members/{membershipId}` - Remove member
  - [x] `POST /api/subscriber-groups/merge` - Merge multiple groups
    - Body: MergeGroupsRequest
  - [x] `POST /api/subscriber-groups/{id}/refresh` - Refresh condition group
  - [x] `POST /api/subscriber-groups/preview-condition` - Preview condition count
    - Body: { conditionJson }
    - Returns: { count }

### 3.4 Campaigns Controller

- [x] **3.4.0** Create `CampaignsController`
  ```csharp
  [ApiController]
  [Route("api/campaigns")]
  [Authorize]
  public class CampaignsController : ControllerBase
  ```

  - [x] `GET /api/campaigns` - List all campaigns
    - Query params: status, search, dateFrom, dateTo, page, pageSize
  - [x] `GET /api/campaigns/{id}` - Get campaign details
  - [x] `POST /api/campaigns` - Create campaign
  - [x] `PUT /api/campaigns/{id}` - Update campaign (Draft only)
  - [x] `DELETE /api/campaigns/{id}` - Delete campaign (Draft only)
  - [x] `POST /api/campaigns/{id}/send` - Send immediately
  - [x] `POST /api/campaigns/{id}/schedule` - Schedule campaign
    - Body: ScheduleCampaignRequest
  - [x] `POST /api/campaigns/{id}/pause` - Pause sending
  - [x] `POST /api/campaigns/{id}/resume` - Resume sending
  - [x] `POST /api/campaigns/{id}/cancel` - Cancel campaign
  - [x] `POST /api/campaigns/{id}/test` - Send test email
    - Body: SendTestEmailRequest
  - [x] `GET /api/campaigns/{id}/metrics` - Get campaign metrics
  - [x] `GET /api/campaigns/{id}/recipients` - Get recipient list
    - Query params: page, pageSize, status
  - [x] `GET /api/campaigns/{id}/recipients/export` - Export recipients CSV

### 3.5 Campaign Analytics Controller

- [x] **3.5.0** Create analytics endpoints in `CampaignsController`
  ```csharp
  // GET /api/campaigns/analytics/summary
  [HttpGet("analytics/summary")]
  public async Task<ActionResult<AnalyticsSummaryResponse>> GetAnalyticsSummary(
      [FromQuery] DateTime? dateFrom,
      [FromQuery] DateTime? dateTo,
      [FromQuery] Guid? locationId)
  ```

  - [x] `GET /api/campaigns/analytics/summary` - Get overall analytics summary
    - Returns: totalCampaignsSent, totalEmailsSent, averageOpenRate, etc.
    - Compare with previous period for trends
  - [x] `GET /api/campaigns/analytics/performance` - Get email performance over time
    - Query params: dateFrom, dateTo, groupBy (day/week/month)
    - Returns: array of { date, sent, delivered, opened, clicked }
  - [x] `GET /api/campaigns/analytics/subscriber-growth` - Get subscriber growth data
    - Returns: array of { date, newSubscribers, unsubscribes, netGrowth }
  - [x] `GET /api/campaigns/analytics/top-campaigns` - Get top performing campaigns
    - Query params: limit (default 10), sortBy (openRate/clickRate)
    - Returns: array of top campaigns with metrics
  - [x] `GET /api/campaigns/analytics/engagement-heatmap` - Get engagement by day/time
    - Returns: heatmap data for best send times
  - [x] `GET /api/campaigns/analytics/export` - Export analytics report to CSV

- [x] **3.5.1** Create analytics DTOs
  ```csharp
  public class AnalyticsQueryParams
  {
      public DateTime? DateFrom { get; set; }
      public DateTime? DateTo { get; set; }
      public Guid? LocationId { get; set; }
      public string GroupBy { get; set; } = "day"; // day, week, month
  }

  public class AnalyticsSummaryResponse
  {
      public int TotalCampaignsSent { get; set; }
      public int TotalEmailsSent { get; set; }
      public int TotalEmailsDelivered { get; set; }
      public int TotalEmailsOpened { get; set; }
      public int TotalEmailsClicked { get; set; }
      public decimal AverageOpenRate { get; set; }
      public decimal AverageClickRate { get; set; }
      public decimal AverageBounceRate { get; set; }
      public int TotalSubscribers { get; set; }
      public int ActiveSubscribers { get; set; }
      public int NewSubscribersInPeriod { get; set; }
      public int UnsubscribesInPeriod { get; set; }
      public int NetSubscriberGrowth { get; set; }
      // Trends (percentage change vs previous period)
      public decimal CampaignsTrend { get; set; }
      public decimal EmailsSentTrend { get; set; }
      public decimal OpenRateTrend { get; set; }
      public decimal ClickRateTrend { get; set; }
  }

  public class PerformanceDataPoint
  {
      public DateTime Date { get; set; }
      public int Sent { get; set; }
      public int Delivered { get; set; }
      public int Opened { get; set; }
      public int Clicked { get; set; }
  }

  public class SubscriberGrowthPoint
  {
      public DateTime Date { get; set; }
      public int NewSubscribers { get; set; }
      public int Unsubscribes { get; set; }
      public int NetGrowth { get; set; }
      public int TotalSubscribers { get; set; }
  }

  public class TopCampaignResponse
  {
      public Guid Id { get; set; }
      public string Name { get; set; }
      public DateTime SentAt { get; set; }
      public int Recipients { get; set; }
      public decimal OpenRate { get; set; }
      public decimal ClickRate { get; set; }
  }
  ```

- [x] **3.5.2** Implement analytics service methods
  ```csharp
  public interface ICampaignAnalyticsService
  {
      Task<AnalyticsSummaryResponse> GetSummaryAsync(AnalyticsQueryParams query);
      Task<List<PerformanceDataPoint>> GetPerformanceDataAsync(AnalyticsQueryParams query);
      Task<List<SubscriberGrowthPoint>> GetSubscriberGrowthAsync(AnalyticsQueryParams query);
      Task<List<TopCampaignResponse>> GetTopCampaignsAsync(AnalyticsQueryParams query, int limit = 10);
      Task<byte[]> ExportAnalyticsAsync(AnalyticsQueryParams query);
  }
  ```

### 3.6 SendGrid Webhook Controller

- [x] **3.6.0** Extend existing webhook handler for campaign events
  ```csharp
  [HttpPost("api/webhooks/sendgrid/campaign")]
  public async Task<IActionResult> HandleCampaignEvent([FromBody] List<SendGridEvent> events)
  ```

  - [x] Process event types:
    - `delivered` → Update recipient status, increment delivered count
    - `open` → Update recipient status, increment open count
    - `click` → Update recipient status, increment click count
    - `bounce` → Update recipient status, increment bounce count
    - `spamreport` → Update recipient status, increment spam count
    - `unsubscribe` → Trigger unsubscribe flow

---

## Phase 4: CMS Frontend - Navigation & Routes

### 4.1 Navigation

- [x] **4.1.0** Update sidebar navigation in `dashboard.component.ts`
  - [x] Add "Campaign" section under COMMUNICATIONS menu with submenu:
    ```typescript
    {
      label: 'Campaign',
      icon: 'pi pi-megaphone',
      menuKey: 'communications.campaign',
      isExpanded: false,
      children: [
        {
          label: 'All Campaigns',
          icon: 'pi pi-list',
          route: '/dashboard/communications/campaign',
          menuKey: 'communications.campaign.all'
        },
        {
          label: 'Subscriber Groups',
          icon: 'pi pi-users',
          route: '/dashboard/communications/campaign/groups',
          menuKey: 'communications.campaign.groups'
        },
        {
          label: 'Subscribers',
          icon: 'pi pi-user',
          route: '/dashboard/communications/campaign/subscribers',
          menuKey: 'communications.campaign.subscribers'
        },
        {
          label: 'Analytics',
          icon: 'pi pi-chart-bar',
          route: '/dashboard/communications/campaign/analytics',
          menuKey: 'communications.campaign.analytics'
        }
      ]
    }
    ```
  - [x] Position before "Email Templates"

### 4.2 Routes

- [x] **4.2.0** Create campaign routes in `app.routes.ts`
  ```typescript
  {
    path: 'dashboard/communications/campaign',
    children: [
      {
        path: '',
        loadComponent: () => import('./features/campaign/campaign-list/campaign-list.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign' }
      },
      {
        path: 'new',
        loadComponent: () => import('./features/campaign/campaign-form/campaign-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign' }
      },
      {
        path: ':id',
        loadComponent: () => import('./features/campaign/campaign-detail/campaign-detail.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign' }
      },
      {
        path: ':id/edit',
        loadComponent: () => import('./features/campaign/campaign-form/campaign-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign' }
      },
      {
        path: 'groups',
        loadComponent: () => import('./features/campaign/subscriber-group-list/subscriber-group-list.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign.groups' }
      },
      {
        path: 'groups/new',
        loadComponent: () => import('./features/campaign/subscriber-group-form/subscriber-group-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign.groups' }
      },
      {
        path: 'groups/:id',
        loadComponent: () => import('./features/campaign/subscriber-group-form/subscriber-group-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign.groups' }
      },
      {
        path: 'subscribers',
        loadComponent: () => import('./features/campaign/subscriber-list/subscriber-list.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign.subscribers' }
      },
      {
        path: 'analytics',
        loadComponent: () => import('./features/campaign/campaign-analytics/campaign-analytics.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'communications.campaign.analytics' }
      }
    ]
  }
  ```

### 4.3 Menu Access Permissions

Based on the existing permission architecture, we need to add menu permissions properly.

**Understanding the System:**
- `MenuPermission` entity stores hierarchical menu keys (e.g., "campaigns", "campaigns.view")
- `StaffMenuPermission` is a junction table that assigns permissions to staff
- Super Admin/Store Manager always have full access (checked in frontend guard)
- Staff role requires explicit menu permissions
- Frontend reads `allowedMenuKeys` from JWT token claims

- [x] **4.3.0** Create EF Core migration to add campaign menu permissions

  Create file: `Scoopi.Infrastructure/Migrations/[Timestamp]_AddCampaignMenuPermissions.cs`

  ```csharp
  using Microsoft.EntityFrameworkCore.Migrations;
  using System;

  namespace Scoopi.Infrastructure.Migrations
  {
      public partial class AddCampaignMenuPermissions : Migration
      {
          protected override void Up(MigrationBuilder migrationBuilder)
          {
              // Note: SortOrder should be after existing communications items
              // Current communications items end around SortOrder ~35
              // Use 36+ for campaign submenu items

              migrationBuilder.InsertData(
                  table: "MenuPermissions",
                  columns: new[] { "Id", "MenuKey", "Label", "Icon", "ParentMenuKey", "SortOrder" },
                  values: new object[,]
                  {
                      // Campaign parent menu (under communications)
                      { Guid.Parse("18000000-0000-0000-0001-000000000000"), "communications.campaign", "Campaign", "📢", "communications", 36 },

                      // Campaign children
                      { Guid.Parse("18000000-0000-0000-0002-000000000000"), "communications.campaign.all", "All Campaigns", "📋", "communications.campaign", 37 },
                      { Guid.Parse("18000000-0000-0000-0003-000000000000"), "communications.campaign.groups", "Subscriber Groups", "👥", "communications.campaign", 38 },
                      { Guid.Parse("18000000-0000-0000-0004-000000000000"), "communications.campaign.subscribers", "Subscribers", "📧", "communications.campaign", 39 },
                      { Guid.Parse("18000000-0000-0000-0005-000000000000"), "communications.campaign.analytics", "Analytics", "📊", "communications.campaign", 40 },

                      // Granular action permissions (for Staff role restrictions)
                      { Guid.Parse("18000000-0000-0000-0006-000000000000"), "communications.campaign.create", "Create Campaign", null, "communications.campaign.all", 41 },
                      { Guid.Parse("18000000-0000-0000-0007-000000000000"), "communications.campaign.edit", "Edit Campaign", null, "communications.campaign.all", 42 },
                      { Guid.Parse("18000000-0000-0000-0008-000000000000"), "communications.campaign.delete", "Delete Campaign", null, "communications.campaign.all", 43 },
                      { Guid.Parse("18000000-0000-0000-0009-000000000000"), "communications.campaign.send", "Send Campaign", null, "communications.campaign.all", 44 },
                  });
          }

          protected override void Down(MigrationBuilder migrationBuilder)
          {
              var guidsToDelete = new[]
              {
                  "18000000-0000-0000-0001-000000000000",
                  "18000000-0000-0000-0002-000000000000",
                  "18000000-0000-0000-0003-000000000000",
                  "18000000-0000-0000-0004-000000000000",
                  "18000000-0000-0000-0005-000000000000",
                  "18000000-0000-0000-0006-000000000000",
                  "18000000-0000-0000-0007-000000000000",
                  "18000000-0000-0000-0008-000000000000",
                  "18000000-0000-0000-0009-000000000000",
              };

              foreach (var guid in guidsToDelete)
              {
                  migrationBuilder.DeleteData(
                      table: "MenuPermissions",
                      keyColumn: "Id",
                      keyValue: Guid.Parse(guid));
              }
          }
      }
  }
  ```

- [x] **4.3.1** Run the migration
  ```bash
  cd cms-backend
  dotnet ef migrations add AddCampaignMenuPermissions --project Scoopi.Infrastructure --startup-project Scoopi.API
  dotnet ef database update --project Scoopi.Infrastructure --startup-project Scoopi.API
  ```

- [x] **4.3.2** Update `StaffManagementSeeds.cs` for fresh database setups (optional)

  Add to `/Scoopi.Infrastructure/Data/StaffManagementSeeds.cs` in `SeedMenuPermissions()`:
  ```csharp
  // CAMPAIGNS (under Communications)
  var campaignKey = "communications.campaign";
  menuPermissions.Add(new MenuPermission
  {
      Id = Guid.Parse("18000000-0000-0000-0001-000000000000"),
      MenuKey = campaignKey,
      Label = "Campaign",
      Icon = "📢",
      ParentMenuKey = "communications",
      SortOrder = sortOrder++
  });

  menuPermissions.Add(new MenuPermission
  {
      Id = Guid.Parse("18000000-0000-0000-0002-000000000000"),
      MenuKey = "communications.campaign.all",
      Label = "All Campaigns",
      Icon = "📋",
      ParentMenuKey = campaignKey,
      SortOrder = sortOrder++
  });

  // ... add remaining menu items
  ```

- [x] **4.3.3** Update dashboard.component.ts menu items

  In `/cms-frontend/src/app/shared/layout/dashboard/dashboard.component.ts`, add to `allMenuItems` array under COMMUNICATIONS section:

  ```typescript
  // Find the COMMUNICATIONS menu item and add Campaign as first child
  {
    label: 'Campaign',
    icon: 'pi pi-megaphone',  // or use emoji '📢'
    menuKey: 'communications.campaign',
    isExpanded: false,
    children: [
      {
        label: 'All Campaigns',
        icon: 'pi pi-list',
        route: '/dashboard/communications/campaign',
        menuKey: 'communications.campaign.all'
      },
      {
        label: 'Subscriber Groups',
        icon: 'pi pi-users',
        route: '/dashboard/communications/campaign/groups',
        menuKey: 'communications.campaign.groups'
      },
      {
        label: 'Subscribers',
        icon: 'pi pi-user',
        route: '/dashboard/communications/campaign/subscribers',
        menuKey: 'communications.campaign.subscribers'
      },
      {
        label: 'Analytics',
        icon: 'pi pi-chart-bar',
        route: '/dashboard/communications/campaign/analytics',
        menuKey: 'communications.campaign.analytics'
      }
    ]
  }
  ```

- [x] **4.3.4** Role permissions behavior (no code needed)
  - **Super Admin**: Full access (hardcoded bypass in `menuAccessGuard`)
  - **Store Manager**: Full access (hardcoded bypass in `menuAccessGuard`)
  - **Staff**: Must have explicit `StaffMenuPermission` records
    - Assigned via System > Staff management UI
    - Backend auto-includes parent menu when child is selected

- [x] **4.3.5** Verify JWT token includes menu keys

  The `AuthService.GenerateJwtToken()` already includes `allowedMenuKeys` claim.
  Verify in `Scoopi.Infrastructure/Services/AuthService.cs`:
  ```csharp
  // Should already have this in token generation
  new Claim("allowedMenuKey", menuKey)  // for each assigned menu
  ```

- [x] **4.3.6** Test permission flow
  - [x] Super Admin can see all campaign menu items
  - [x] Store Manager can see all campaign menu items
  - [x] Staff without campaign permissions cannot see menu
  - [x] Staff with `communications.campaign.all` can view campaigns
  - [x] Staff with `communications.campaign.analytics` can view analytics
  - [x] Route guard redirects unauthorized users to `/forbidden`

---

## Phase 5: CMS Frontend - Components

### 5.1 Campaign List Component

- [x] **5.1.0** Create campaign-list component
  - [x] File: `cms-frontend/src/app/features/campaign/campaign-list/campaign-list.component.ts`
  - [x] Page title: "Campaigns"
  - [x] "Create Campaign" button
  - [x] Tabs: All | Drafts | Scheduled | Sent
  - [x] Filters:
    - Search by name
    - Date range picker
  - [x] Data table columns:
    - NAME (clickable link)
    - STATUS (colored badge)
    - AUDIENCE (group name + count)
    - SCHEDULED/SENT (date)
    - OPEN RATE (percentage + bar)
    - CLICK RATE (percentage + bar)
    - ACTIONS (Edit, Duplicate, Delete, View Metrics)
  - [x] Pagination
  - [x] Empty state

### 5.2 Campaign Form Component

- [x] **5.2.0** Create campaign-form component (wizard)
  - [x] File: `cms-frontend/src/app/features/campaign/campaign-form/campaign-form.component.ts`
  - [x] Step indicator: Basic Info → Audience → Content → Settings → Review

  **Step 1: Basic Info**
  - [x] Name input (required)
  - [x] Description textarea (optional)

  **Step 2: Audience**
  - [x] Subscriber group dropdown (required)
  - [x] Show selected group details (name, subscriber count)
  - [x] "Create New Group" link

  **Step 3: Content**
  - [x] Template selector:
    - "Use Template" option → dropdown of existing templates
    - "Start from Scratch" option
  - [x] Subject line input (required)
  - [x] Preview text input (optional)
  - [x] Beefree editor integration
    - Load from template or blank
    - Save design JSON on change

  **Step 4: Settings**
  - [x] From Name input (optional, show default if blank)
  - [x] Reply-To email input (optional)
  - [x] Track Opens checkbox (default checked)
  - [x] Track Clicks checkbox (default checked)

  **Step 5: Review**
  - [x] Summary of all settings
  - [x] "Send Test Email" button with email input
  - [x] Preview of email
  - [x] Action buttons:
    - "Save as Draft"
    - "Schedule" → date/time picker modal
    - "Send Now" → confirmation modal

- [x] **5.2.1** Integrate Beefree editor
  - [x] Use existing `BeefreeEditorComponent`
  - [x] Pass template JSON if using template
  - [x] Capture onChange for auto-save
  - [x] Generate HTML on save

### 5.3 Campaign Detail Component

- [x] **5.3.0** Create campaign-detail component
  - [x] File: `cms-frontend/src/app/features/campaign/campaign-detail/campaign-detail.component.ts`

  **Header Section:**
  - [x] Campaign name
  - [x] Status badge
  - [x] Action buttons (Edit, Pause, Cancel - based on status)

  **Metrics Cards:**
  - [x] Sent (count + percentage)
  - [x] Delivered (count + percentage)
  - [x] Opened (count + rate)
  - [x] Clicked (count + rate)
  - [x] Unsubscribed (count + rate)
  - [x] Bounced (count + rate)

  **Email Preview Section:**
  - [x] Subject line
  - [x] Preview text
  - [x] HTML preview in iframe

  **Recipients Table:**
  - [x] Email column
  - [x] Status (colored badge)
  - [x] Sent At
  - [x] Opened At
  - [x] Clicked At
  - [x] Pagination
  - [x] Export button

### 5.4 Subscriber Group Components

- [x] **5.4.0** Create subscriber-group-list component
  - [x] File: `cms-frontend/src/app/features/campaign/subscriber-group-list/subscriber-group-list.component.ts`
  - [x] "Create Group" button
  - [x] Data table:
    - NAME
    - TYPE (badge: Default, Condition, Merged, Manual)
    - SUBSCRIBERS (count)
    - LAST UPDATED
    - ACTIONS (Edit, Delete, Refresh)
  - [x] System groups not deletable

- [x] **5.4.1** Create subscriber-group-form component
  - [x] Group type selector (Manual, Condition, Merged)
  - [x] Name input
  - [x] Description textarea

  **For Manual groups:**
  - [x] Search and add subscribers/customers
  - [x] Member list with remove buttons

  **For Condition groups:**
  - [x] Condition builder component
  - [x] Preview count button

  **For Merged groups:**
  - [x] Multi-select existing groups
  - [x] Preview merged count (with deduplication note)

### 5.5 Condition Builder Component

- [x] **5.5.0** Create condition-builder component
  - [x] File: `cms-frontend/src/app/features/campaign/condition-builder/condition-builder.component.ts`
  - [x] Root operator: AND/OR toggle
  - [x] Condition rows:
    - Field dropdown (Total Spend, Booking Count, Location, Last Booking Days, Birthday Month, etc.)
    - Operator dropdown (based on field type)
    - Value input (number, text, dropdown, date)
    - Remove button
  - [x] "Add Rule" button
  - [x] "Add Group" button (nested AND/OR)
  - [x] Preview count with "Refresh" button

### 5.6 Subscriber List Component

- [x] **5.6.0** Create subscriber-list component
  - [x] File: `cms-frontend/src/app/features/campaign/subscriber-list/subscriber-list.component.ts`
  - [x] Filters:
    - Search (email, name)
    - Status (Active/Inactive)
    - Confirmed (Yes/No)
    - Source dropdown
  - [x] Data table:
    - EMAIL
    - NAME
    - SOURCE
    - SUBSCRIBED (date)
    - STATUS (Active/Unsubscribed badge)
    - CONFIRMED (Yes/No badge)
    - ACTIONS (View, Edit, Delete)
  - [x] Bulk actions:
    - Delete selected
    - Export selected
  - [x] Pagination
  - [x] Export all button

### 5.7 Campaign Analytics Component

- [x] **5.7.0** Create campaign-analytics component
  - [x] File: `cms-frontend/src/app/features/campaign/campaign-analytics/campaign-analytics.component.ts`
  - [x] Date range filter:
    - Preset options: Last 7 days, Last 30 days, Last 90 days, Custom
    - Custom date picker
  - [x] Export CSV button

  **Summary Cards (top row):**
  - [x] Total Campaigns Sent (count + comparison to previous period)
  - [x] Total Emails Sent (count + percentage change)
  - [x] Average Open Rate (percentage + trend)
  - [x] Average Click Rate (percentage + trend)

  **Summary Cards (second row):**
  - [x] Total Active Subscribers
  - [x] New Subscribers (in period)
  - [x] Unsubscribes (in period)
  - [x] Average Bounce Rate

  **Charts Section:**
  - [x] Email Performance Over Time (line chart)
    - Lines: Sent, Delivered, Opened, Clicked
    - X-axis: Date
    - Use Chart.js or ngx-charts
  - [x] Top Performing Campaigns (horizontal bar chart)
    - Ranked by open rate
    - Show campaign name and percentage
  - [x] Subscriber Growth (area chart)
    - New subscribers vs unsubscribes
    - Net growth trend line

  **Data Table:**
  - [x] Recent campaigns with metrics
  - [x] Columns: Name, Sent Date, Recipients, Delivered, Open Rate, Click Rate
  - [x] Sortable columns
  - [x] Link to campaign detail

- [x] **5.7.1** Create analytics service methods
  ```typescript
  // Add to CampaignService
  getAnalyticsSummary(query: AnalyticsQuery): Observable<AnalyticsSummary>;
  getPerformanceData(query: AnalyticsQuery): Observable<PerformanceDataPoint[]>;
  getSubscriberGrowthData(query: AnalyticsQuery): Observable<SubscriberGrowthPoint[]>;
  getTopCampaigns(query: AnalyticsQuery): Observable<TopCampaign[]>;
  exportAnalytics(query: AnalyticsQuery): Observable<Blob>;
  ```

- [x] **5.7.2** Create analytics models
  ```typescript
  interface AnalyticsQuery {
    dateFrom: Date;
    dateTo: Date;
    locationId?: string;
    groupBy: 'day' | 'week' | 'month';
  }

  interface AnalyticsSummary {
    totalCampaignsSent: number;
    totalEmailsSent: number;
    totalEmailsDelivered: number;
    totalEmailsOpened: number;
    totalEmailsClicked: number;
    averageOpenRate: number;
    averageClickRate: number;
    averageBounceRate: number;
    totalSubscribers: number;
    activeSubscribers: number;
    newSubscribersInPeriod: number;
    unsubscribesInPeriod: number;
    netSubscriberGrowth: number;
    // Comparison to previous period
    campaignsTrend: number;
    emailsSentTrend: number;
    openRateTrend: number;
    clickRateTrend: number;
  }

  interface PerformanceDataPoint {
    date: Date;
    sent: number;
    delivered: number;
    opened: number;
    clicked: number;
  }

  interface SubscriberGrowthPoint {
    date: Date;
    newSubscribers: number;
    unsubscribes: number;
    netGrowth: number;
    totalSubscribers: number;
  }

  interface TopCampaign {
    id: string;
    name: string;
    sentAt: Date;
    recipients: number;
    openRate: number;
    clickRate: number;
  }
  ```

---

## Phase 6: CMS Frontend - Services & Models

### 6.1 Models

- [x] **6.1.0** Create models in `cms-frontend/src/app/features/campaign/models/`
  - [x] `newsletter-subscriber.model.ts` (in subscriber.model.ts)
  - [x] `subscriber-group.model.ts` (in subscriber.model.ts)
  - [x] `campaign.model.ts`
  - [x] `campaign-metrics.model.ts` (in campaign.model.ts)
  - [x] `campaign-recipient.model.ts` (in campaign.model.ts)
  - [x] `campaign-analytics.model.ts` (analytics.model.ts)

### 6.2 Services

- [x] **6.2.0** Create `NewsletterSubscriberService` (subscriber.service.ts)
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class NewsletterSubscriberService {
    private apiUrl = `${environment.apiUrl}/newsletter-subscribers`;

    getAll(query?: SubscriberQuery): Observable<PaginatedResponse<NewsletterSubscriber>>;
    getById(id: string): Observable<NewsletterSubscriber>;
    create(request: CreateSubscriberRequest): Observable<NewsletterSubscriber>;
    update(id: string, request: UpdateSubscriberRequest): Observable<NewsletterSubscriber>;
    delete(id: string): Observable<void>;
    export(query?: SubscriberQuery): Observable<Blob>;
  }
  ```

- [x] **6.2.1** Create `SubscriberGroupService` (subscriber-group.service.ts)
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class SubscriberGroupService {
    private apiUrl = `${environment.apiUrl}/subscriber-groups`;

    getAll(): Observable<SubscriberGroup[]>;
    getById(id: string): Observable<SubscriberGroup>;
    getMembers(id: string, page: number, pageSize: number): Observable<PaginatedResponse<GroupMember>>;
    create(request: CreateGroupRequest): Observable<SubscriberGroup>;
    update(id: string, request: UpdateGroupRequest): Observable<SubscriberGroup>;
    delete(id: string): Observable<void>;
    addMember(groupId: string, request: AddMemberRequest): Observable<void>;
    removeMember(groupId: string, membershipId: string): Observable<void>;
    merge(request: MergeGroupsRequest): Observable<SubscriberGroup>;
    refresh(id: string): Observable<SubscriberGroup>;
    previewCondition(conditionJson: string): Observable<{ count: number }>;
  }
  ```

- [x] **6.2.2** Create `CampaignService` (campaign.service.ts)
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class CampaignService {
    private apiUrl = `${environment.apiUrl}/campaigns`;

    getAll(query?: CampaignQuery): Observable<PaginatedResponse<Campaign>>;
    getById(id: string): Observable<CampaignDetail>;
    create(request: CreateCampaignRequest): Observable<Campaign>;
    update(id: string, request: UpdateCampaignRequest): Observable<Campaign>;
    delete(id: string): Observable<void>;
    send(id: string): Observable<Campaign>;
    schedule(id: string, scheduledAt: Date): Observable<Campaign>;
    pause(id: string): Observable<Campaign>;
    resume(id: string): Observable<Campaign>;
    cancel(id: string): Observable<Campaign>;
    sendTest(id: string, email: string): Observable<{ success: boolean }>;
    getMetrics(id: string): Observable<CampaignMetrics>;
    getRecipients(id: string, page: number, pageSize: number): Observable<PaginatedResponse<CampaignRecipient>>;
    exportRecipients(id: string): Observable<Blob>;

    // Analytics methods
    getAnalyticsSummary(query: AnalyticsQuery): Observable<AnalyticsSummary>;
    getPerformanceData(query: AnalyticsQuery): Observable<PerformanceDataPoint[]>;
    getSubscriberGrowthData(query: AnalyticsQuery): Observable<SubscriberGrowthPoint[]>;
    getTopCampaigns(query: AnalyticsQuery): Observable<TopCampaign[]>;
    exportAnalytics(query: AnalyticsQuery): Observable<Blob>;
  }
  ```

---

## Phase 7: Website - StayUpdated Integration

### 7.1 Connect StayUpdated Form

- [x] **7.1.0** Update `StayUpdated.tsx` component
  - [x] Add form submission handler
  - [x] Call `POST /api/public/newsletters/subscribe`
  - [x] Handle success:
    - Show "Check your email to confirm" message
    - Reset form
  - [x] Handle errors:
    - "Already subscribed" → Show friendly message
    - Validation errors → Show field errors
    - Network error → Show retry message

- [x] **7.1.1** Add confirmation page
  - [x] Create `/newsletter/confirmed/page.tsx` (backend redirects to /confirmed)
  - [x] Read token from query params
  - [x] Call confirm API (handled by backend redirect)
  - [x] Show success/error message
  - [x] Link to booking page

- [x] **7.1.2** Add unsubscribe page
  - [x] Create `/newsletter/unsubscribed/page.tsx` (backend redirects to /unsubscribed)
  - [x] Read token from query params
  - [x] Call unsubscribe API (handled by backend redirect)
  - [x] Show confirmation message
  - [x] Option to re-subscribe

---

## Phase 8: Email Templates

### 8.1 Newsletter Confirmation Template

- [x] **8.1.0** Create `newsletter-subscription-confirmation` email template
  - [x] Insert into EmailTemplates table
  - [x] Subject: "Confirm your Scoopi newsletter subscription"
  - [x] Beefree design with:
    - Scoopi logo
    - Welcome message
    - Confirmation button ({{confirmationUrl}})
    - What to expect section
    - Footer with unsubscribe link

### 8.2 Campaign Default Template

- [x] **8.2.0** Create `marketing-campaign-default` email template
  - [x] Basic marketing email layout
  - [x] Placeholder content areas
  - [x] Standard footer with:
    - Company address
    - Unsubscribe link
    - View in browser link

---

## Phase 9: Background Jobs

### 9.1 Campaign Scheduler Job

- [x] **9.1.0** Create `CampaignSchedulerBackgroundService`
  - [x] Run every minute
  - [x] Find campaigns where:
    - Status = Scheduled
    - ScheduledAt <= DateTime.UtcNow
  - [x] Start sending process for each

### 9.2 Campaign Sender Job

- [x] **9.2.0** Create `CampaignSenderBackgroundService`
  - [x] Process sending campaigns
  - [x] Batch send: 50 emails per batch
  - [x] Rate limit: 100 emails/second (SendGrid limit)
  - [x] Update recipient statuses
  - [x] Update campaign status when complete

### 9.3 Metrics Aggregation Job

- [x] **9.3.0** Create `CampaignMetricsBackgroundService`
  - [x] Run every 5 minutes
  - [x] Aggregate recipient statuses for active campaigns
  - [x] Calculate rates (open, click, unsubscribe)
  - [x] Update CampaignMetrics table

### 9.4 Condition Group Refresh Job

- [x] **9.4.0** Create `ConditionGroupRefreshBackgroundService`
  - [x] Run daily at midnight
  - [x] Re-evaluate all condition-based groups
  - [x] Update member counts

### 9.5 Register Background Services

- [x] **9.5.0** Add to `Program.cs`
  ```csharp
  services.AddHostedService<CampaignSchedulerBackgroundService>();
  services.AddHostedService<CampaignSenderBackgroundService>();
  services.AddHostedService<CampaignMetricsBackgroundService>();
  services.AddHostedService<ConditionGroupRefreshBackgroundService>();
  ```

---

## Phase 10: Testing

### 10.1 Unit Tests

- [x] **10.1.0** Backend unit tests
  - [x] `NewsletterServiceTests`:
    - SubscribeAsync_CreatesSubscriber_WhenNewEmail
    - SubscribeAsync_ReactivatesSubscriber_WhenPreviouslyUnsubscribed
    - SubscribeAsync_ReturnsAlreadySubscribed_WhenActive
    - ConfirmSubscriptionAsync_ConfirmsSubscriber
    - UnsubscribeAsync_DeactivatesSubscriber
  - [x] `SubscriberGroupServiceTests`:
    - CreateAsync_CreatesGroup_WithValidRequest
    - MergeGroupsAsync_DeduplicatesMembers
    - RefreshConditionGroupAsync_UpdatesMembership
    - PreviewConditionAsync_ReturnsCount
  - [x] `CampaignServiceTests`:
    - CreateAsync_CreatesDraftCampaign
    - SendAsync_PopulatesRecipients
    - SendAsync_FailsIfNotDraft
    - UpdateMetricsFromWebhookAsync_UpdatesRecipientStatus

- [x] **10.1.1** Frontend unit tests
  - [x] Condition builder validation
  - [x] Campaign form wizard navigation
  - [x] Merge preview count calculation

### 10.2 Integration Tests

- [x] **10.2.0** API integration tests
  - [x] Newsletter subscription flow
  - [x] Confirmation flow
  - [x] Unsubscribe flow
  - [x] Create subscriber group
  - [x] Create campaign
  - [x] Send campaign

### 10.3 E2E Tests

- [ ] **10.3.0** Website E2E tests
  - [ ] StayUpdated form → subscription → confirmation email
  - [ ] Unsubscribe via email link

- [ ] **10.3.1** CMS E2E tests
  - [ ] Create manual subscriber group
  - [ ] Create condition-based group
  - [ ] Merge groups
  - [ ] Create campaign with template
  - [ ] Create campaign from scratch
  - [ ] Schedule campaign
  - [ ] View campaign metrics

---

## Phase 11: Deployment & Rollout

### 11.1 Staging Deployment

- [ ] **11.1.0** Deploy to staging
  - [ ] Run database migrations
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Deploy website
  - [ ] Insert email templates
  - [ ] Configure SendGrid webhook for campaign events

### 11.2 Staging Testing Checklist

- [ ] **11.2.0** Test all flows
  - [ ] Subscribe via StayUpdated form
  - [ ] Verify confirmation email received
  - [ ] Click confirmation link
  - [ ] Create subscriber group (all types)
  - [ ] Create campaign with template
  - [ ] Send test email
  - [ ] Schedule campaign
  - [ ] Verify campaign sent
  - [ ] Check metrics update
  - [ ] Test unsubscribe link

### 11.3 Production Deployment

- [ ] **11.3.0** Deploy to production
  - [ ] Create database backup
  - [ ] Run database migrations
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Deploy website
  - [ ] Insert email templates
  - [ ] Configure SendGrid webhook
  - [ ] Verify all functionality
  - [ ] Monitor for errors

---

## Phase 12: Documentation

- [ ] **12.1.0** User documentation
  - [ ] Staff guide: Creating campaigns
  - [ ] Staff guide: Managing subscriber groups
  - [ ] Staff guide: Understanding campaign metrics
  - [ ] Customer help: Newsletter subscription FAQ

- [ ] **12.2.0** Developer documentation
  - [ ] API documentation updates
  - [ ] Condition JSON schema documentation
  - [ ] Webhook event handling documentation

---

## Appendix: Condition Field Reference

| Field | Type | Operators | Values |
|-------|------|-----------|--------|
| `totalSpend` | currency | `>`, `<`, `=`, `>=`, `<=` | number |
| `bookingCount` | number | `>`, `<`, `=`, `>=`, `<=` | number |
| `locationId` | uuid | `equals`, `in` | location dropdown |
| `hasWaiver` | boolean | `equals` | true/false |
| `lastBookingDays` | number | `<`, `>`, `<=`, `>=` | number (days ago) |
| `birthdayMonth` | number | `equals` | 1-12 |
| `registrationDays` | number | `<`, `>`, `<=`, `>=` | number (days ago) |
| `source` | string | `equals` | website_stay_updated, booking_checkout, manual |
| `isConfirmed` | boolean | `equals` | true/false |

---

## Appendix: Campaign Status Flow

```
         ┌──────────┐
         │  Draft   │
         └────┬─────┘
              │
    ┌─────────┴─────────┐
    ▼                   ▼
┌────────┐        ┌──────────┐
│  Send  │        │ Schedule │
└────┬───┘        └────┬─────┘
     │                 │
     │      ┌──────────┘
     ▼      ▼
┌──────────────┐
│   Sending    │◄────┐
└──────┬───────┘     │
       │             │
┌──────┴───────┐ ┌───┴────┐
│    Sent      │ │ Paused │
└──────────────┘ └────────┘
```

---

## Appendix: API Error Codes

| Code | Message | User-Facing Text |
|------|---------|------------------|
| `EMAIL_ALREADY_SUBSCRIBED` | Email already subscribed | "This email is already subscribed" |
| `INVALID_CONFIRMATION_TOKEN` | Token invalid or expired | "This confirmation link is invalid or expired" |
| `INVALID_UNSUBSCRIBE_TOKEN` | Token not found | "Unable to process unsubscribe request" |
| `CAMPAIGN_NOT_DRAFT` | Campaign must be draft | "Campaign cannot be edited in current status" |
| `CAMPAIGN_ALREADY_SENT` | Campaign already sent | "This campaign has already been sent" |
| `GROUP_IS_SYSTEM` | Cannot delete system group | "System groups cannot be deleted" |
| `GROUP_HAS_CAMPAIGNS` | Group has active campaigns | "Cannot delete group with active campaigns" |

---

**Last Review Date:** 2025-12-04
**Status:** Ready for implementation
