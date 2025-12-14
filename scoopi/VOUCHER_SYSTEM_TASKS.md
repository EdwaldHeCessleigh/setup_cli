# Voucher System - Implementation Tasks

**Last Updated:** 2025-11-28
**PRD Reference:** `/Users/edwaldhe/Documents/project/scoopi-cms/PRD_Voucher_System.md`

## Overview

This document provides actionable implementation tasks for the Voucher System, which introduces:
- Voucher Products (templates) for Session and Party vouchers
- Voucher Purchase flow on Scoopi website
- Voucher Redemption during online booking and in-venue orders
- CMS management interface for vouchers
- Email notifications for purchase and gifting

## Current State
- No voucher/gift card system exists
- Order entity has basic `PromoCode` and `DiscountAmount` fields (unused)
- No pre-paid purchase options for customers
- Customers must pay at booking time

---

## Phase 1: Database Schema & Core Entities

### Backend Implementation

- [ ] **1.1.0** Create new database entities

  - [ ] Create `VoucherType` enum
    ```csharp
    public enum VoucherType
    {
        Session = 1,
        Party = 2
    }
    ```

  - [ ] Create `VoucherStatus` enum
    ```csharp
    public enum VoucherStatus
    {
        Active = 1,
        PartiallyRedeemed = 2,
        FullyRedeemed = 3,
        Expired = 4,
        Cancelled = 5
    }
    ```

  - [ ] Create `RedemptionChannel` enum
    ```csharp
    public enum RedemptionChannel
    {
        Online = 1,
        InVenue = 2
    }
    ```

  - [ ] Create `VoucherProduct` entity
    ```csharp
    public class VoucherProduct : BaseEntity
    {
        public Guid Id { get; set; }
        public string Name { get; set; }                    // "1-Hour Session Voucher (10-Pack)"
        public string? Description { get; set; }
        public VoucherType Type { get; set; }               // Session, Party
        public decimal Price { get; set; }                  // Purchase price
        public decimal Value { get; set; }                  // Redemption value

        // Session Voucher specific
        public int? SessionDurationMinutes { get; set; }    // 60, 120
        public int? UsageLimit { get; set; }                // Number of uses
        public int? ParticipantsPerUse { get; set; }        // Participants per redemption

        // Party Voucher specific
        public Guid? PartyPackageId { get; set; }           // Specific package or null
        public PartyPackage? PartyPackage { get; set; }

        // Validity
        public int ValidityDays { get; set; }               // Days until expiry

        // Location restrictions
        public bool AllLocations { get; set; }

        // Status
        public bool IsActive { get; set; }
        public int? MaxPurchaseQuantity { get; set; }

        // Audit
        public DateTime CreatedAt { get; set; }
        public Guid? CreatedByStaffId { get; set; }
        public User? CreatedByStaff { get; set; }
        public DateTime? UpdatedAt { get; set; }
        public Guid? UpdatedByStaffId { get; set; }

        // Navigation
        public ICollection<VoucherProductLocation> Locations { get; set; }
        public ICollection<Voucher> Vouchers { get; set; }
    }
    ```

  - [ ] Create `VoucherProductLocation` entity (junction)
    ```csharp
    public class VoucherProductLocation : BaseEntity
    {
        public Guid Id { get; set; }
        public Guid VoucherProductId { get; set; }
        public VoucherProduct VoucherProduct { get; set; }
        public Guid LocationId { get; set; }
        public Location Location { get; set; }
    }
    ```

  - [ ] Create `Voucher` entity
    ```csharp
    public class Voucher : BaseEntity
    {
        public Guid Id { get; set; }
        public Guid VoucherProductId { get; set; }
        public VoucherProduct VoucherProduct { get; set; }

        // Voucher Code
        public string Code { get; set; }                    // "SCP-XXXX-XXXX"

        // Purchase Info
        public Guid? PurchasedByCustomerId { get; set; }
        public Customer? PurchasedByCustomer { get; set; }
        public string? PurchaserEmail { get; set; }
        public string? PurchaserName { get; set; }
        public string? RecipientEmail { get; set; }
        public string? RecipientName { get; set; }
        public string? GiftMessage { get; set; }

        // Payment
        public decimal PurchasePrice { get; set; }
        public string? StripePaymentIntentId { get; set; }
        public DateTime PurchasedAt { get; set; }

        // Value & Usage
        public decimal OriginalValue { get; set; }
        public decimal RemainingValue { get; set; }
        public int? OriginalUsageLimit { get; set; }
        public int UsageCount { get; set; }

        // Validity
        public DateTime ExpiresAt { get; set; }
        public VoucherStatus Status { get; set; }

        // Audit
        public DateTime CreatedAt { get; set; }
        public DateTime? UpdatedAt { get; set; }

        // Navigation
        public ICollection<VoucherRedemption> Redemptions { get; set; }
    }
    ```

  - [ ] Create `VoucherRedemption` entity
    ```csharp
    public class VoucherRedemption : BaseEntity
    {
        public Guid Id { get; set; }
        public Guid VoucherId { get; set; }
        public Voucher Voucher { get; set; }

        // What was redeemed
        public Guid? OrderId { get; set; }
        public Order? Order { get; set; }
        public Guid? BookingId { get; set; }
        public Booking? Booking { get; set; }
        public Guid? PartyBookingId { get; set; }
        public PartyBooking? PartyBooking { get; set; }

        // Redemption details
        public decimal AmountRedeemed { get; set; }
        public int? UsesConsumed { get; set; }
        public int? ParticipantsRedeemed { get; set; }

        // Location
        public Guid LocationId { get; set; }
        public Location Location { get; set; }

        // Who processed
        public Guid? RedeemedByCustomerId { get; set; }
        public Customer? RedeemedByCustomer { get; set; }
        public Guid? ProcessedByStaffId { get; set; }
        public User? ProcessedByStaff { get; set; }

        // Channel
        public RedemptionChannel Channel { get; set; }

        // Audit
        public DateTime RedeemedAt { get; set; }
        public string? Notes { get; set; }
    }
    ```

- [ ] **1.1.1** Modify existing entities

  - [ ] Add to `Order` entity:
    ```csharp
    public Guid? VoucherId { get; set; }
    public Voucher? Voucher { get; set; }
    public decimal? VoucherAmountApplied { get; set; }
    ```

  - [ ] Add to `Booking` entity:
    ```csharp
    public Guid? VoucherId { get; set; }
    public Voucher? Voucher { get; set; }
    public decimal? VoucherAmountApplied { get; set; }
    ```

  - [ ] Add navigation to `Location` entity:
    ```csharp
    public ICollection<VoucherProductLocation> VoucherProductLocations { get; set; }
    ```

  - [ ] Add navigation to `PartyPackage` entity:
    ```csharp
    public ICollection<VoucherProduct> VoucherProducts { get; set; }
    ```

  - [ ] Add navigation to `Customer` entity:
    ```csharp
    public ICollection<Voucher> PurchasedVouchers { get; set; }
    public ICollection<VoucherRedemption> VoucherRedemptions { get; set; }
    ```

- [ ] **1.1.2** Create EF Core configurations

  - [ ] Create `VoucherProductConfiguration.cs`
    ```csharp
    public class VoucherProductConfiguration : IEntityTypeConfiguration<VoucherProduct>
    {
        public void Configure(EntityTypeBuilder<VoucherProduct> builder)
        {
            builder.ToTable("VoucherProducts");
            builder.HasKey(x => x.Id);
            builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
            builder.Property(x => x.Description).HasMaxLength(1000);
            builder.Property(x => x.Price).HasPrecision(18, 2);
            builder.Property(x => x.Value).HasPrecision(18, 2);

            builder.HasOne(x => x.PartyPackage)
                .WithMany(x => x.VoucherProducts)
                .HasForeignKey(x => x.PartyPackageId)
                .OnDelete(DeleteBehavior.SetNull);

            builder.HasOne(x => x.CreatedByStaff)
                .WithMany()
                .HasForeignKey(x => x.CreatedByStaffId)
                .OnDelete(DeleteBehavior.SetNull);
        }
    }
    ```

  - [ ] Create `VoucherProductLocationConfiguration.cs`
  - [ ] Create `VoucherConfiguration.cs`
    - [ ] Add unique index on `Code`
  - [ ] Create `VoucherRedemptionConfiguration.cs`

- [ ] **1.1.3** Add DbSets to `ScoopiDbContext`
  ```csharp
  public DbSet<VoucherProduct> VoucherProducts { get; set; }
  public DbSet<VoucherProductLocation> VoucherProductLocations { get; set; }
  public DbSet<Voucher> Vouchers { get; set; }
  public DbSet<VoucherRedemption> VoucherRedemptions { get; set; }
  ```

- [ ] **1.1.4** Create and run EF Core migration
  ```bash
  dotnet ef migrations add AddVoucherSystem
  dotnet ef database update
  ```

- [ ] **1.1.5** Create database indexes for performance
  - [ ] `Vouchers.Code` (unique)
  - [ ] `Vouchers.Status`
  - [ ] `Vouchers.ExpiresAt`
  - [ ] `Vouchers.PurchasedByCustomerId`
  - [ ] `Vouchers.RecipientEmail`
  - [ ] `VoucherProducts.Type`
  - [ ] `VoucherProducts.IsActive`
  - [ ] `VoucherRedemptions.VoucherId`
  - [ ] `VoucherRedemptions.RedeemedAt`

---

## Phase 2: Core Backend Services

### Voucher Code Generator

- [ ] **2.1.0** Create `IVoucherCodeGenerator` interface and implementation
  ```csharp
  public interface IVoucherCodeGenerator
  {
      string GenerateCode();
      Task<string> GenerateUniqueCodeAsync();
  }
  ```

  - [ ] Implement code format: `SCP-XXXX-XXXX`
  - [ ] Use uppercase letters and digits only
  - [ ] Exclude ambiguous characters: 0, O, I, L, 1
  - [ ] Validate uniqueness against database
  - [ ] Retry up to 10 times if collision detected

### Voucher Product Service

- [ ] **2.2.0** Create `IVoucherProductService` interface
  ```csharp
  public interface IVoucherProductService
  {
      Task<VoucherProductResponse> CreateAsync(CreateVoucherProductRequest request, Guid staffId);
      Task<VoucherProductResponse?> GetByIdAsync(Guid id);
      Task<IEnumerable<VoucherProductResponse>> GetAllAsync(VoucherProductQueryRequest query);
      Task<IEnumerable<VoucherProductResponse>> GetActiveAsync(Guid? locationId = null);
      Task<VoucherProductResponse> UpdateAsync(Guid id, UpdateVoucherProductRequest request, Guid staffId);
      Task<bool> DeleteAsync(Guid id);
  }
  ```

- [ ] **2.2.1** Implement `VoucherProductService`
  - [ ] `CreateAsync`:
    - [ ] Validate Name is unique
    - [ ] Validate SessionDurationMinutes for Session type
    - [ ] Validate PartyPackageId exists for Party type (if specified)
    - [ ] Create VoucherProductLocation records if not AllLocations
    - [ ] Set audit fields
  - [ ] `GetActiveAsync`:
    - [ ] Filter by IsActive = true
    - [ ] Include location restrictions
    - [ ] Optionally filter by locationId
  - [ ] `UpdateAsync`:
    - [ ] Update fields
    - [ ] Handle location changes (delete old, create new)
    - [ ] Set UpdatedAt and UpdatedByStaffId
  - [ ] `DeleteAsync`:
    - [ ] Soft delete (set IsActive = false) if vouchers exist
    - [ ] Hard delete if no vouchers purchased

- [ ] **2.2.2** Create Voucher Product DTOs
  - [ ] `CreateVoucherProductRequest`
    ```csharp
    public class CreateVoucherProductRequest
    {
        public string Name { get; set; }
        public string? Description { get; set; }
        public VoucherType Type { get; set; }
        public decimal Price { get; set; }
        public decimal Value { get; set; }
        public int? SessionDurationMinutes { get; set; }
        public int? UsageLimit { get; set; }
        public int? ParticipantsPerUse { get; set; }
        public Guid? PartyPackageId { get; set; }
        public int ValidityDays { get; set; }
        public bool AllLocations { get; set; }
        public List<Guid>? LocationIds { get; set; }
        public int? MaxPurchaseQuantity { get; set; }
    }
    ```
  - [ ] `UpdateVoucherProductRequest`
  - [ ] `VoucherProductResponse`
  - [ ] `VoucherProductQueryRequest` (Type?, IsActive?, LocationId?, Search?)

### Voucher Service

- [ ] **2.3.0** Create `IVoucherService` interface
  ```csharp
  public interface IVoucherService
  {
      // Purchase
      Task<VoucherPurchaseResponse> PurchaseAsync(PurchaseVoucherRequest request);
      Task<string> CreatePaymentIntentAsync(CreateVoucherPaymentIntentRequest request);

      // Query
      Task<VoucherResponse?> GetByIdAsync(Guid id);
      Task<VoucherResponse?> GetByCodeAsync(string code);
      Task<IEnumerable<VoucherResponse>> GetAllAsync(VoucherQueryRequest query);
      Task<IEnumerable<VoucherRedemptionResponse>> GetRedemptionsAsync(Guid voucherId);

      // Validation & Redemption
      Task<VoucherValidationResult> ValidateAsync(ValidateVoucherRequest request);
      Task<VoucherRedemptionResponse> RedeemAsync(RedeemVoucherRequest request);

      // Management
      Task<bool> CancelAsync(Guid id, string reason, Guid staffId);
      Task ExpireOverdueVouchersAsync(); // Background job
  }
  ```

- [ ] **2.3.1** Implement `VoucherService` - Purchase Flow
  - [ ] `CreatePaymentIntentAsync`:
    - [ ] Validate VoucherProductId exists and is active
    - [ ] Calculate total: Price × Quantity
    - [ ] Create Stripe PaymentIntent
    - [ ] Return client secret
  - [ ] `PurchaseAsync`:
    - [ ] Validate PaymentIntentId is successful
    - [ ] For each quantity:
      - [ ] Generate unique voucher code
      - [ ] Create Voucher record
      - [ ] Set ExpiresAt = PurchasedAt + ValidityDays
      - [ ] Set Status = Active
    - [ ] Send purchase confirmation email
    - [ ] If gift: Send gift notification email to recipient
    - [ ] Return list of voucher codes

- [ ] **2.3.2** Implement `VoucherService` - Validation
  - [ ] `ValidateAsync`:
    - [ ] Find voucher by code (case-insensitive)
    - [ ] Check Status is Active or PartiallyRedeemed
    - [ ] Check ExpiresAt > DateTime.UtcNow
    - [ ] Check VoucherType matches request context (Session/Party)
    - [ ] For Session vouchers:
      - [ ] Check SessionDurationMinutes matches or exceeds requested
      - [ ] Check remaining uses > 0
    - [ ] For Party vouchers:
      - [ ] If specific package: Check PartyPackageId matches
    - [ ] Check location is valid (AllLocations or in VoucherProductLocations)
    - [ ] Return validation result with applicable value

- [ ] **2.3.3** Implement `VoucherService` - Redemption
  - [ ] `RedeemAsync`:
    - [ ] Re-validate voucher (call ValidateAsync)
    - [ ] Create VoucherRedemption record
    - [ ] Update Voucher:
      - [ ] Decrement RemainingValue by AmountRedeemed
      - [ ] Increment UsageCount
      - [ ] Update Status if fully used
    - [ ] Return redemption details

- [ ] **2.3.4** Implement `VoucherService` - Management
  - [ ] `CancelAsync`:
    - [ ] Set Status = Cancelled
    - [ ] Log cancellation with reason
    - [ ] Notify customer via email (optional)
  - [ ] `ExpireOverdueVouchersAsync`:
    - [ ] Find vouchers where ExpiresAt < DateTime.UtcNow AND Status = Active
    - [ ] Set Status = Expired
    - [ ] Run as background job (daily)

- [ ] **2.3.5** Create Voucher DTOs
  - [ ] `PurchaseVoucherRequest`
    ```csharp
    public class PurchaseVoucherRequest
    {
        public Guid VoucherProductId { get; set; }
        public int Quantity { get; set; }
        public string PurchaserEmail { get; set; }
        public string PurchaserName { get; set; }
        public string StripePaymentIntentId { get; set; }
        public bool IsGift { get; set; }
        public string? RecipientEmail { get; set; }
        public string? RecipientName { get; set; }
        public string? GiftMessage { get; set; }
    }
    ```
  - [ ] `VoucherPurchaseResponse` (list of codes + voucher details)
  - [ ] `CreateVoucherPaymentIntentRequest`
  - [ ] `ValidateVoucherRequest`
    ```csharp
    public class ValidateVoucherRequest
    {
        public string Code { get; set; }
        public Guid LocationId { get; set; }
        public VoucherType? ExpectedType { get; set; }
        public int? SessionDurationMinutes { get; set; }
        public Guid? PartyPackageId { get; set; }
        public decimal? BookingAmount { get; set; }
    }
    ```
  - [ ] `VoucherValidationResult`
    ```csharp
    public class VoucherValidationResult
    {
        public bool IsValid { get; set; }
        public string? ErrorCode { get; set; }
        public string? ErrorMessage { get; set; }
        public VoucherResponse? Voucher { get; set; }
        public decimal ApplicableValue { get; set; }
        public int? RemainingUses { get; set; }
    }
    ```
  - [ ] `RedeemVoucherRequest`
  - [ ] `VoucherRedemptionResponse`
  - [ ] `VoucherResponse`
  - [ ] `VoucherQueryRequest` (Status?, Type?, DateRange?, Search?)

### Update Order Service

- [ ] **2.4.0** Modify `OrderService.CreateOrderAsync`
  - [ ] Accept `VoucherCode` in CreateOrderRequest
  - [ ] If VoucherCode provided:
    - [ ] Call `VoucherService.ValidateAsync`
    - [ ] If invalid: Throw exception with error message
    - [ ] Calculate discount: min(ApplicableValue, OrderTotal)
    - [ ] Set Order.VoucherId
    - [ ] Set Order.VoucherAmountApplied
    - [ ] Adjust Order.BalanceDue
    - [ ] Call `VoucherService.RedeemAsync`

- [ ] **2.4.1** Update Order DTOs
  - [ ] Add to `CreateOrderRequest`:
    ```csharp
    public string? VoucherCode { get; set; }
    ```
  - [ ] Add to `OrderResponse`:
    ```csharp
    public Guid? VoucherId { get; set; }
    public string? VoucherCode { get; set; }
    public decimal? VoucherAmountApplied { get; set; }
    ```

### Update Booking Service (Website Flow)

- [ ] **2.5.0** Modify `BookingService.CreateAsync`
  - [ ] Accept `VoucherCode` in CreateBookingRequest
  - [ ] If VoucherCode provided:
    - [ ] Validate voucher
    - [ ] Apply discount
    - [ ] If fully covered: Skip Stripe payment
    - [ ] Redeem voucher

---

## Phase 3: API Controllers

### Voucher Products Controller (Admin)

- [ ] **3.1.0** Create `VoucherProductsController`
  ```csharp
  [ApiController]
  [Route("api/voucher-products")]
  [Authorize]
  public class VoucherProductsController : ControllerBase
  ```

  - [ ] `GET /api/voucher-products` - List all voucher products
    - [ ] Query params: type, isActive, locationId, search, page, pageSize
    - [ ] Requires: `vouchers.products` permission
  - [ ] `GET /api/voucher-products/{id}` - Get voucher product details
  - [ ] `POST /api/voucher-products` - Create voucher product
    - [ ] Requires: `vouchers.products.create` permission
  - [ ] `PUT /api/voucher-products/{id}` - Update voucher product
    - [ ] Requires: `vouchers.products.edit` permission
  - [ ] `DELETE /api/voucher-products/{id}` - Delete/deactivate voucher product
    - [ ] Requires: `vouchers.products.delete` permission

### Vouchers Controller (Admin)

- [ ] **3.2.0** Create `VouchersController`
  ```csharp
  [ApiController]
  [Route("api/vouchers")]
  [Authorize]
  public class VouchersController : ControllerBase
  ```

  - [ ] `GET /api/vouchers` - List all vouchers
    - [ ] Query params: status, type, productId, dateFrom, dateTo, search, page, pageSize
    - [ ] Search by: code, purchaser email, recipient email
    - [ ] Requires: `vouchers.all` permission
  - [ ] `GET /api/vouchers/{id}` - Get voucher details
  - [ ] `GET /api/vouchers/code/{code}` - Look up voucher by code
  - [ ] `GET /api/vouchers/{id}/redemptions` - Get redemption history
  - [ ] `POST /api/vouchers/{id}/cancel` - Cancel voucher
    - [ ] Body: { reason }
    - [ ] Requires: `vouchers.cancel` permission

### Vouchers Validation Controller (Internal)

- [ ] **3.3.0** Add validation endpoint to `VouchersController`
  - [ ] `POST /api/vouchers/validate` - Validate voucher code
    - [ ] Used by CMS order creation flow
    - [ ] Returns validation result with applicable value

### Public Vouchers Controller (Website)

- [ ] **3.4.0** Create `PublicVouchersController`
  ```csharp
  [ApiController]
  [Route("api/public/vouchers")]
  public class PublicVouchersController : ControllerBase
  ```

  - [ ] `GET /api/public/vouchers` - List purchasable voucher products
    - [ ] Filter by locationId (optional)
    - [ ] Only return IsActive = true
    - [ ] No authentication required
  - [ ] `POST /api/public/vouchers/payment-intent` - Create payment intent
    - [ ] Body: { voucherProductId, quantity }
    - [ ] Returns: { clientSecret, amount }
  - [ ] `POST /api/public/vouchers/purchase` - Complete purchase
    - [ ] Body: PurchaseVoucherRequest
    - [ ] Returns: VoucherPurchaseResponse with codes
  - [ ] `POST /api/public/vouchers/validate` - Validate for booking
    - [ ] Body: ValidateVoucherRequest
    - [ ] Returns: VoucherValidationResult

### Voucher Analytics Controller (Admin)

- [ ] **3.5.0** Create voucher analytics endpoints
  - [ ] `GET /api/vouchers/analytics/summary` - Get summary stats
    - [ ] Returns: totalSold, totalRedeemed, activeCount, expiredCount, outstandingValue
  - [ ] `GET /api/vouchers/analytics/sales` - Get sales over time
    - [ ] Query params: dateFrom, dateTo, groupBy (day/week/month)
  - [ ] `GET /api/vouchers/analytics/redemptions` - Get redemption stats
  - [ ] Requires: `vouchers.analytics` permission

---

## Phase 4: CMS Frontend - Navigation & Routes

### Navigation

- [ ] **4.1.0** Update sidebar navigation in `dashboard.component.ts`
  - [ ] Add new "VOUCHERS" menu group:
    ```typescript
    {
      label: 'VOUCHERS',
      icon: 'pi pi-ticket',
      menuKey: 'vouchers',
      isExpanded: false,
      children: [
        {
          label: 'Voucher Products',
          icon: 'pi pi-box',
          route: '/dashboard/vouchers/products',
          menuKey: 'vouchers.products'
        },
        {
          label: 'All Vouchers',
          icon: 'pi pi-list',
          route: '/dashboard/vouchers/all',
          menuKey: 'vouchers.all'
        },
        {
          label: 'Analytics',
          icon: 'pi pi-chart-bar',
          route: '/dashboard/vouchers/analytics',
          menuKey: 'vouchers.analytics'
        }
      ]
    }
    ```
  - [ ] Position after "ADD-ONS" section

### Routes

- [ ] **4.1.1** Create routes in `app.routes.ts`
  ```typescript
  {
    path: 'dashboard/vouchers',
    children: [
      { path: '', redirectTo: 'products', pathMatch: 'full' },
      {
        path: 'products',
        loadComponent: () => import('./features/vouchers/voucher-products-list/voucher-products-list.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.products' }
      },
      {
        path: 'products/new',
        loadComponent: () => import('./features/vouchers/voucher-product-form/voucher-product-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.products.create' }
      },
      {
        path: 'products/:id',
        loadComponent: () => import('./features/vouchers/voucher-product-detail/voucher-product-detail.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.products' }
      },
      {
        path: 'products/:id/edit',
        loadComponent: () => import('./features/vouchers/voucher-product-form/voucher-product-form.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.products.edit' }
      },
      {
        path: 'all',
        loadComponent: () => import('./features/vouchers/vouchers-list/vouchers-list.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.all' }
      },
      {
        path: 'all/:id',
        loadComponent: () => import('./features/vouchers/voucher-detail/voucher-detail.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.all' }
      },
      {
        path: 'analytics',
        loadComponent: () => import('./features/vouchers/voucher-analytics/voucher-analytics.component'),
        canActivate: [menuAccessGuard],
        data: { menuKey: 'vouchers.analytics' }
      }
    ]
  }
  ```

### Permissions

- [ ] **4.1.2** Add menu permission keys to database (migration)
  ```sql
  INSERT INTO "MenuPermissions" ("Key", "Name", "Description") VALUES
  ('vouchers', 'Vouchers', 'Access vouchers section'),
  ('vouchers.products', 'Voucher Products', 'View voucher products'),
  ('vouchers.products.create', 'Create Voucher Products', 'Create new voucher products'),
  ('vouchers.products.edit', 'Edit Voucher Products', 'Edit voucher products'),
  ('vouchers.products.delete', 'Delete Voucher Products', 'Delete voucher products'),
  ('vouchers.all', 'All Vouchers', 'View all vouchers'),
  ('vouchers.cancel', 'Cancel Vouchers', 'Cancel vouchers'),
  ('vouchers.analytics', 'Voucher Analytics', 'View voucher analytics');
  ```

- [ ] **4.1.3** Update role permissions
  - [ ] Super Admin: All voucher permissions
  - [ ] Store Manager: All voucher permissions
  - [ ] Staff: vouchers, vouchers.all (view only)

---

## Phase 5: CMS Frontend - Components

### Voucher Products List

- [ ] **5.1.0** Create `voucher-products-list` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/voucher-products-list/voucher-products-list.component.ts`
  - [ ] Page title: "Voucher Products"
  - [ ] "Create New" button (links to /vouchers/products/new)
  - [ ] Filters:
    - [ ] Type dropdown: All / Session / Party
    - [ ] Status dropdown: All / Active / Inactive
    - [ ] Search input
  - [ ] Data table columns:
    - [ ] NAME (clickable link to detail)
    - [ ] TYPE (badge: Session / Party)
    - [ ] PRICE (formatted currency)
    - [ ] VALUE (formatted currency)
    - [ ] DURATION/PACKAGE (session duration or party package name)
    - [ ] USAGE LIMIT (number or "Unlimited")
    - [ ] VALIDITY (X days)
    - [ ] STATUS (Active/Inactive badge)
    - [ ] ACTIONS (Edit, Delete buttons)
  - [ ] Pagination
  - [ ] Empty state
  - [ ] Loading skeleton

### Voucher Product Form

- [ ] **5.1.1** Create `voucher-product-form` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/voucher-product-form/voucher-product-form.component.ts`
  - [ ] Mode: Create / Edit (based on route param)
  - [ ] Form sections:

  **Basic Information:**
  - [ ] Name (required, max 200 chars)
  - [ ] Description (optional, max 1000 chars)
  - [ ] Type dropdown: Session / Party (required)

  **Session Voucher Fields** (shown when Type = Session):
  - [ ] Session Duration dropdown: 60 min / 120 min (required)
  - [ ] Usage Limit input (number, optional - blank = 1)
  - [ ] Participants per Use input (number, default 1)

  **Party Voucher Fields** (shown when Type = Party):
  - [ ] Party Package dropdown (optional, populated from API)
  - [ ] Shows "Any Package" if not selected
  - [ ] Usage Limit input (number, default 1)

  **Pricing:**
  - [ ] Price input (currency, required)
  - [ ] Value input (currency, required, defaults to Price)
  - [ ] Helper text: "Value can differ from price for promotional offers"

  **Validity:**
  - [ ] Validity Period input (number, required, default 365)
  - [ ] Helper text: "Days from purchase until expiry"

  **Location:**
  - [ ] All Locations checkbox (default checked)
  - [ ] Specific Locations multi-select (shown if unchecked)

  **Settings:**
  - [ ] Active toggle (default on)
  - [ ] Max Purchase Quantity input (optional)

  **Actions:**
  - [ ] Save button
  - [ ] Cancel button (navigates back)

  - [ ] Validation:
    - [ ] Name required
    - [ ] Price > 0
    - [ ] Value > 0
    - [ ] ValidityDays > 0
    - [ ] SessionDurationMinutes required for Session type
    - [ ] At least one location if not AllLocations

### Voucher Product Detail

- [ ] **5.1.2** Create `voucher-product-detail` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/voucher-product-detail/voucher-product-detail.component.ts`
  - [ ] Display all product information
  - [ ] Edit button (links to edit form)
  - [ ] Deactivate/Activate button
  - [ ] Statistics card:
    - [ ] Total Sold
    - [ ] Total Redeemed
    - [ ] Active Vouchers
    - [ ] Revenue Generated

### Vouchers List

- [ ] **5.2.0** Create `vouchers-list` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/vouchers-list/vouchers-list.component.ts`
  - [ ] Page title: "All Vouchers"
  - [ ] Filters:
    - [ ] Search input (code, purchaser email, recipient email)
    - [ ] Status dropdown: All / Active / Partially Redeemed / Fully Redeemed / Expired / Cancelled
    - [ ] Type dropdown: All / Session / Party
    - [ ] Date range picker (Purchase Date)
  - [ ] Data table columns:
    - [ ] CODE (clickable, monospace font)
    - [ ] PRODUCT (voucher product name)
    - [ ] TYPE (badge)
    - [ ] PURCHASER (name + email)
    - [ ] RECIPIENT (name + email, or "Self")
    - [ ] PURCHASED (date)
    - [ ] EXPIRES (date)
    - [ ] STATUS (colored badge)
    - [ ] REMAINING (value or uses)
    - [ ] ACTIONS (View, Cancel)
  - [ ] Pagination
  - [ ] Export to CSV button

### Voucher Detail

- [ ] **5.2.1** Create `voucher-detail` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/voucher-detail/voucher-detail.component.ts`
  - [ ] Voucher header:
    - [ ] Code (large, monospace)
    - [ ] Status badge
    - [ ] Cancel button (if active)

  **Voucher Information Card:**
  - [ ] Product Name
  - [ ] Type
  - [ ] Original Value
  - [ ] Remaining Value
  - [ ] Usage Limit / Usage Count
  - [ ] Purchased At
  - [ ] Expires At
  - [ ] Stripe Payment Intent ID (link to Stripe dashboard)

  **Purchaser Information Card:**
  - [ ] Name
  - [ ] Email
  - [ ] Customer profile link (if exists)

  **Recipient Information Card** (if gift):
  - [ ] Recipient Name
  - [ ] Recipient Email
  - [ ] Gift Message

  **Redemption History Table:**
  - [ ] DATE
  - [ ] ORDER/BOOKING
  - [ ] AMOUNT
  - [ ] LOCATION
  - [ ] CHANNEL (Online/In-Venue)
  - [ ] PROCESSED BY

### Voucher Analytics

- [ ] **5.3.0** Create `voucher-analytics` component
  - [ ] File: `cms-frontend/src/app/features/vouchers/voucher-analytics/voucher-analytics.component.ts`
  - [ ] Date range filter
  - [ ] Location filter (optional)

  **Summary Cards:**
  - [ ] Total Vouchers Sold (count)
  - [ ] Total Revenue (sum of purchase prices)
  - [ ] Total Redeemed Value
  - [ ] Active Vouchers (count)
  - [ ] Outstanding Liability (sum of remaining values)
  - [ ] Expired Unused (count + value)

  **Charts:**
  - [ ] Voucher Sales Over Time (line chart)
  - [ ] Redemption Rate by Product (bar chart)
  - [ ] Sales by Type (pie chart: Session vs Party)
  - [ ] Top Selling Products (horizontal bar)

  - [ ] Use Chart.js or similar library

### Cancel Voucher Modal

- [ ] **5.4.0** Create `cancel-voucher-modal` component
  - [ ] Confirmation dialog
  - [ ] Reason input (required)
  - [ ] Warning: "This action cannot be undone"
  - [ ] Cancel / Confirm buttons

---

## Phase 6: CMS Frontend - Order Flow Updates

### Order Form Voucher Integration

- [ ] **6.1.0** Update `step-payment` component (Create Order wizard)
  - [ ] Add "Voucher Code" section before payment buttons:
    ```html
    <div class="voucher-section">
      <h4>Apply Voucher</h4>
      <div class="voucher-input">
        <input pInputText [(ngModel)]="voucherCode" placeholder="Enter voucher code" />
        <button pButton label="Apply" (click)="applyVoucher()" [loading]="validatingVoucher"></button>
      </div>

      <!-- Voucher Applied Display -->
      <div *ngIf="appliedVoucher" class="voucher-applied">
        <div class="voucher-info">
          <span class="voucher-code">{{ appliedVoucher.code }}</span>
          <span class="voucher-product">{{ appliedVoucher.productName }}</span>
          <span class="voucher-discount">-{{ appliedVoucher.discountAmount | currency }}</span>
        </div>
        <button pButton icon="pi pi-times" (click)="removeVoucher()"></button>
      </div>

      <!-- Error Display -->
      <small *ngIf="voucherError" class="p-error">{{ voucherError }}</small>
    </div>
    ```

- [ ] **6.1.1** Implement voucher validation logic
  ```typescript
  applyVoucher(): void {
    this.validatingVoucher = true;
    this.voucherError = null;

    const request: ValidateVoucherRequest = {
      code: this.voucherCode,
      locationId: this.selectedLocation.id,
      expectedType: this.getOrderVoucherType(),
      sessionDurationMinutes: this.getSessionDuration(),
      partyPackageId: this.getPartyPackageId(),
      bookingAmount: this.orderTotal
    };

    this.voucherService.validate(request).subscribe({
      next: (result) => {
        if (result.isValid) {
          this.appliedVoucher = {
            code: result.voucher.code,
            productName: result.voucher.productName,
            discountAmount: result.applicableValue
          };
          this.recalculateTotal();
        } else {
          this.voucherError = result.errorMessage;
        }
        this.validatingVoucher = false;
      },
      error: () => {
        this.voucherError = 'Failed to validate voucher';
        this.validatingVoucher = false;
      }
    });
  }
  ```

- [ ] **6.1.2** Update order summary sidebar
  - [ ] Show voucher discount line if applied:
    ```
    Subtotal:        $50.00
    Tax Included:     $4.55
    Voucher (SCP-XXXX-XXXX): -$25.00
    ----------------------------
    Payable Now:     $25.00
    ```

- [ ] **6.1.3** Update order creation
  - [ ] Include `voucherCode` in CreateOrderRequest
  - [ ] Handle case where voucher covers full amount:
    - [ ] Allow "Complete Order" without payment
    - [ ] Set order status to Confirmed

---

## Phase 7: CMS Frontend - Services

- [ ] **7.1.0** Create `VoucherProductService`
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class VoucherProductService {
    private apiUrl = `${environment.apiUrl}/voucher-products`;

    getAll(query?: VoucherProductQuery): Observable<PaginatedResponse<VoucherProduct>>;
    getById(id: string): Observable<VoucherProduct>;
    getActive(locationId?: string): Observable<VoucherProduct[]>;
    create(request: CreateVoucherProductRequest): Observable<VoucherProduct>;
    update(id: string, request: UpdateVoucherProductRequest): Observable<VoucherProduct>;
    delete(id: string): Observable<void>;
  }
  ```

- [ ] **7.2.0** Create `VoucherService`
  ```typescript
  @Injectable({ providedIn: 'root' })
  export class VoucherService {
    private apiUrl = `${environment.apiUrl}/vouchers`;

    getAll(query?: VoucherQuery): Observable<PaginatedResponse<Voucher>>;
    getById(id: string): Observable<Voucher>;
    getByCode(code: string): Observable<Voucher>;
    getRedemptions(id: string): Observable<VoucherRedemption[]>;
    validate(request: ValidateVoucherRequest): Observable<VoucherValidationResult>;
    cancel(id: string, reason: string): Observable<void>;
    getAnalyticsSummary(query?: AnalyticsQuery): Observable<VoucherAnalyticsSummary>;
    getSalesAnalytics(query?: AnalyticsQuery): Observable<VoucherSalesData[]>;
  }
  ```

- [ ] **7.3.0** Create models
  - [ ] `cms-frontend/src/app/features/vouchers/models/voucher-product.model.ts`
  - [ ] `cms-frontend/src/app/features/vouchers/models/voucher.model.ts`
  - [ ] `cms-frontend/src/app/features/vouchers/models/voucher-redemption.model.ts`
  - [ ] `cms-frontend/src/app/features/vouchers/models/voucher-analytics.model.ts`

---

## Phase 8: Website - Voucher Purchase

### Voucher Products Page

- [ ] **8.1.0** Create `/vouchers` page
  - [ ] File: `scoopi-website/app/vouchers/page.tsx`
  - [ ] Hero section:
    - [ ] Title: "Gift Vouchers"
    - [ ] Description: "Give the gift of fun! Purchase a Scoopi voucher for yourself or someone special."
  - [ ] Location selector (if multiple locations)
  - [ ] Voucher products grid:
    - [ ] Fetch from `GET /api/public/vouchers`
    - [ ] Card for each product:
      - [ ] Type badge (Session / Party)
      - [ ] Name
      - [ ] Description
      - [ ] Price
      - [ ] Validity period
      - [ ] "Buy Now" button

- [ ] **8.1.1** Create voucher product card component
  ```tsx
  interface VoucherProductCardProps {
    product: VoucherProduct;
    onSelect: (product: VoucherProduct) => void;
  }

  export function VoucherProductCard({ product, onSelect }: VoucherProductCardProps) {
    return (
      <div className="voucher-card">
        <div className="voucher-type-badge">{product.type}</div>
        <h3>{product.name}</h3>
        <p>{product.description}</p>
        <div className="voucher-details">
          {product.type === 'Session' && (
            <span>{product.sessionDurationMinutes} min session</span>
          )}
          {product.type === 'Party' && product.partyPackageName && (
            <span>{product.partyPackageName}</span>
          )}
          <span>Valid for {product.validityDays} days</span>
        </div>
        <div className="voucher-price">${product.price}</div>
        <button onClick={() => onSelect(product)}>Buy Now</button>
      </div>
    );
  }
  ```

### Purchase Flow

- [ ] **8.2.0** Create `/vouchers/purchase` page
  - [ ] File: `scoopi-website/app/vouchers/purchase/page.tsx`
  - [ ] Multi-step form:

  **Step 1: Details**
  - [ ] Selected product summary
  - [ ] Quantity selector (1-10, respect maxPurchaseQuantity)
  - [ ] "Is this a gift?" checkbox
  - [ ] Purchaser details:
    - [ ] Name (required)
    - [ ] Email (required)
  - [ ] Gift recipient details (if gift):
    - [ ] Recipient Name (required)
    - [ ] Recipient Email (required)
    - [ ] Gift Message (optional, max 200 chars)

  **Step 2: Payment**
  - [ ] Order summary:
    - [ ] Product name × quantity
    - [ ] Total price
  - [ ] Stripe Elements payment form
  - [ ] "Pay Now" button

  **Step 3: Confirmation**
  - [ ] Success message
  - [ ] Voucher code(s) displayed prominently
  - [ ] Instructions for use
  - [ ] "Buy Another" button
  - [ ] "Start Booking" button (link to /book)

- [ ] **8.2.1** Implement purchase flow state management
  ```tsx
  interface PurchaseState {
    product: VoucherProduct | null;
    quantity: number;
    isGift: boolean;
    purchaserName: string;
    purchaserEmail: string;
    recipientName: string;
    recipientEmail: string;
    giftMessage: string;
    step: 'details' | 'payment' | 'confirmation';
    purchasedVouchers: Voucher[];
  }
  ```

- [ ] **8.2.2** Implement Stripe payment integration
  - [ ] Create payment intent on entering payment step
  - [ ] Use existing PaymentForm component
  - [ ] On success: Call purchase API
  - [ ] Handle errors gracefully

### Confirmation Page

- [ ] **8.3.0** Create `/vouchers/confirmation` page
  - [ ] File: `scoopi-website/app/vouchers/confirmation/page.tsx`
  - [ ] Display purchased voucher codes
  - [ ] Show each code in a copyable box
  - [ ] Print-friendly layout
  - [ ] Email confirmation sent message

---

## Phase 9: Website - Booking Flow Updates

### Session Booking Voucher Integration

- [ ] **9.1.0** Update `BookSessionPage.tsx` - Add voucher input in payment step
  - [ ] Add "Have a voucher?" expandable section
  - [ ] Voucher code input with "Apply" button
  - [ ] Validation feedback (valid/invalid with reason)

- [ ] **9.1.1** Implement voucher validation
  ```tsx
  const [voucherCode, setVoucherCode] = useState('');
  const [voucherResult, setVoucherResult] = useState<VoucherValidationResult | null>(null);
  const [validatingVoucher, setValidatingVoucher] = useState(false);

  const applyVoucher = async () => {
    setValidatingVoucher(true);
    try {
      const result = await vouchersApi.validate({
        code: voucherCode,
        locationId: selectedLocation.id,
        expectedType: 'Session',
        sessionDurationMinutes: selectedSessionType.durationMinutes,
        bookingAmount: totalPrice
      });
      setVoucherResult(result);
    } catch (error) {
      setVoucherResult({ isValid: false, errorMessage: 'Failed to validate voucher' });
    }
    setValidatingVoucher(false);
  };
  ```

- [ ] **9.1.2** Update price display when voucher applied
  ```tsx
  const discountedPrice = voucherResult?.isValid
    ? Math.max(0, totalPrice - voucherResult.applicableValue)
    : totalPrice;
  ```

- [ ] **9.1.3** Handle full coverage (no payment required)
  - [ ] If voucher covers full amount:
    - [ ] Show "Complete Booking" button instead of payment form
    - [ ] Skip Stripe payment intent
    - [ ] Submit booking with voucher code only

- [ ] **9.1.4** Handle partial coverage
  - [ ] Show remaining amount to pay
  - [ ] Create payment intent for remaining amount
  - [ ] Include voucher code in booking request

### Party Booking Voucher Integration

- [ ] **9.2.0** Update party booking flow with same pattern
  - [ ] Add voucher input in payment step
  - [ ] Validate against party package
  - [ ] Handle full/partial coverage

### Update Booking API Client

- [ ] **9.3.0** Add voucher to booking API
  ```typescript
  // scoopi-website/lib/api/bookings.ts
  interface CreateBookingRequest {
    // ... existing fields
    voucherCode?: string;
  }
  ```

---

## Phase 10: Email Templates

### Voucher Purchase Confirmation

- [ ] **10.1.0** Create `voucher-purchase-confirmation` email template
  - [ ] Insert into EmailTemplates table
  - [ ] Subject: "Your Scoopi Voucher - {{voucherProductName}}"
  - [ ] Template variables:
    ```
    {{customerName}}
    {{customerEmail}}
    {{voucherCode}}
    {{voucherProductName}}
    {{voucherType}}
    {{voucherValue}}
    {{expiryDate}}
    {{purchaseDate}}
    {{quantity}}
    ```
  - [ ] Content:
    - [ ] Thank you message
    - [ ] Voucher code (prominently displayed, large font)
    - [ ] Product details
    - [ ] Expiry date
    - [ ] How to use instructions
    - [ ] Terms and conditions link

- [ ] **10.1.1** Implement email sending in VoucherService
  ```csharp
  private async Task SendPurchaseConfirmationEmailAsync(Voucher voucher)
  {
      await _emailService.SendVoucherPurchaseConfirmationAsync(voucher);
  }
  ```

### Voucher Gift Notification

- [ ] **10.2.0** Create `voucher-gift-notification` email template
  - [ ] Subject: "You've received a Scoopi Gift Voucher from {{senderName}}!"
  - [ ] Template variables:
    ```
    {{recipientName}}
    {{senderName}}
    {{giftMessage}}
    {{voucherCode}}
    {{voucherProductName}}
    {{voucherValue}}
    {{expiryDate}}
    ```
  - [ ] Content:
    - [ ] Gift announcement
    - [ ] Sender's message (if provided)
    - [ ] Voucher code
    - [ ] How to redeem instructions
    - [ ] Book now CTA button

### Voucher Expiry Reminder

- [ ] **10.3.0** Create `voucher-expiry-reminder` email template
  - [ ] Subject: "Your Scoopi Voucher expires in {{daysUntilExpiry}} days"
  - [ ] Template variables:
    ```
    {{customerName}}
    {{voucherCode}}
    {{voucherProductName}}
    {{remainingValue}}
    {{expiryDate}}
    {{daysUntilExpiry}}
    ```

- [ ] **10.3.1** Create background job for expiry reminders
  - [ ] Run daily
  - [ ] Find vouchers expiring in 30, 7, and 1 days
  - [ ] Send reminder email for each
  - [ ] Track reminder sent to avoid duplicates

---

## Phase 11: Background Jobs

- [ ] **11.1.0** Create `VoucherExpiryJob`
  - [ ] Run daily at midnight
  - [ ] Find vouchers where:
    - [ ] Status = Active or PartiallyRedeemed
    - [ ] ExpiresAt < DateTime.UtcNow
  - [ ] Update Status = Expired
  - [ ] Log expired voucher count

- [ ] **11.2.0** Create `VoucherReminderJob`
  - [ ] Run daily at 9 AM
  - [ ] Send reminders for vouchers expiring in 30, 7, 1 days
  - [ ] Add `LastReminderSentAt` field to Voucher entity
  - [ ] Prevent duplicate reminders

- [ ] **11.3.0** Register background jobs
  ```csharp
  // In Program.cs or Startup.cs
  services.AddHostedService<VoucherExpiryBackgroundService>();
  services.AddHostedService<VoucherReminderBackgroundService>();
  ```

---

## Phase 12: Testing

### Unit Tests

- [ ] **12.1.0** Backend unit tests
  - [ ] `VoucherCodeGeneratorTests`:
    - [ ] GenerateCode_ReturnsCorrectFormat
    - [ ] GenerateCode_ExcludesAmbiguousCharacters
    - [ ] GenerateUniqueCode_RetriesOnCollision
  - [ ] `VoucherProductServiceTests`:
    - [ ] CreateAsync_WithValidRequest_CreatesProduct
    - [ ] CreateAsync_WithSessionType_RequiresDuration
    - [ ] UpdateAsync_UpdatesFieldsCorrectly
    - [ ] DeleteAsync_SoftDeletesIfVouchersExist
  - [ ] `VoucherServiceTests`:
    - [ ] PurchaseAsync_CreatesVouchersAndSendsEmail
    - [ ] ValidateAsync_ReturnsValid_WhenAllChecksPass
    - [ ] ValidateAsync_ReturnsInvalid_WhenExpired
    - [ ] ValidateAsync_ReturnsInvalid_WhenWrongType
    - [ ] ValidateAsync_ReturnsInvalid_WhenWrongLocation
    - [ ] RedeemAsync_UpdatesVoucherCorrectly
    - [ ] RedeemAsync_SetsStatusFullyRedeemed_WhenExhausted
    - [ ] CancelAsync_SetsStatusCancelled

- [ ] **12.1.1** Frontend unit tests
  - [ ] Voucher product form validation
  - [ ] Voucher code input validation
  - [ ] Price calculation with voucher discount
  - [ ] Analytics chart data transformation

### Integration Tests

- [ ] **12.2.0** API integration tests
  - [ ] Create voucher product
  - [ ] Purchase voucher (with Stripe mock)
  - [ ] Validate voucher code
  - [ ] Redeem voucher in order
  - [ ] Cancel voucher
  - [ ] Voucher expiry job

### E2E Tests (Playwright)

- [ ] **12.3.0** CMS E2E tests
  - [ ] Staff creates session voucher product
  - [ ] Staff creates party voucher product
  - [ ] Staff views voucher list
  - [ ] Staff cancels voucher
  - [ ] Staff creates order with voucher

- [ ] **12.3.1** Website E2E tests
  - [ ] Customer purchases voucher
  - [ ] Customer purchases party voucher
  - [ ] Customer redeems voucher in session booking
  - [ ] Customer redeems voucher in party booking
  - [ ] Customer with voucher covering full amount completes without payment

---

## Phase 13: Deployment & Rollout

### Staging Deployment

- [ ] **13.1.0** Deploy to staging
  - [ ] Run database migrations
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Deploy website
  - [ ] Configure Stripe webhook for voucher payments
  - [ ] Insert email templates

### Testing

- [ ] **13.1.1** Staging testing checklist
  - [ ] Create all types of voucher products
  - [ ] Purchase voucher (test Stripe)
  - [ ] Verify purchase confirmation email
  - [ ] Purchase gift voucher
  - [ ] Verify gift notification email
  - [ ] Redeem voucher online (session)
  - [ ] Redeem voucher online (party)
  - [ ] Redeem voucher in CMS order
  - [ ] Cancel voucher
  - [ ] Verify analytics
  - [ ] Test expiry job manually

### Production Deployment

- [ ] **13.2.0** Deploy to production
  - [ ] Create database backup
  - [ ] Run database migrations
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Deploy website
  - [ ] Insert email templates
  - [ ] Configure Stripe webhook
  - [ ] Verify all functionality
  - [ ] Monitor for errors

### Rollback Plan

- [ ] **13.3.0** Document rollback steps
  - [ ] Revert database migration (if needed)
  - [ ] Redeploy previous backend version
  - [ ] Redeploy previous frontend versions
  - [ ] Note: Purchased vouchers would remain in database

---

## Phase 14: Documentation

- [ ] **14.1.0** User documentation
  - [ ] Staff guide: Creating voucher products
  - [ ] Staff guide: Managing vouchers
  - [ ] Staff guide: Applying vouchers to orders
  - [ ] Customer help: Purchasing vouchers
  - [ ] Customer help: Redeeming vouchers

- [ ] **14.2.0** Developer documentation
  - [ ] API documentation (Swagger)
  - [ ] Database schema documentation
  - [ ] Voucher code format specification

---

## Appendix: Error Messages

| Code | Message | User-Facing Text |
|------|---------|------------------|
| `VOUCHER_NOT_FOUND` | Voucher code not found | "This voucher code is not valid" |
| `VOUCHER_EXPIRED` | Voucher has expired | "This voucher has expired" |
| `VOUCHER_ALREADY_USED` | Voucher fully redeemed | "This voucher has already been used" |
| `VOUCHER_CANCELLED` | Voucher was cancelled | "This voucher is no longer valid" |
| `VOUCHER_WRONG_TYPE` | Voucher type mismatch | "This voucher cannot be used for this booking type" |
| `VOUCHER_WRONG_LOCATION` | Location not valid | "This voucher cannot be used at this location" |
| `VOUCHER_WRONG_DURATION` | Duration mismatch | "This voucher is for a different session duration" |
| `VOUCHER_WRONG_PACKAGE` | Package mismatch | "This voucher is for a different party package" |
| `VOUCHER_NO_USES_REMAINING` | No uses remaining | "This voucher has no uses remaining" |

---

## Appendix: Sample Voucher Products

| Name | Type | Price | Value | Duration/Package | Usage | Validity |
|------|------|-------|-------|------------------|-------|----------|
| 1-Hour Session Voucher | Session | $25 | $25 | 60 min | 1 use | 365 days |
| 1-Hour Session 10-Pack | Session | $220 | $250 | 60 min | 10 uses | 365 days |
| 2-Hour Session Voucher | Session | $40 | $40 | 120 min | 1 use | 365 days |
| 2-Hour Session 5-Pack | Session | $180 | $200 | 120 min | 5 uses | 365 days |
| Basic Party Package | Party | $299 | $299 | Basic Party | 1 use | 365 days |
| Premium Party Package | Party | $449 | $449 | Premium Party | 1 use | 365 days |
| $200 Party Credit | Party | $200 | $200 | Any | 1 use | 365 days |

---

## Appendix: Voucher Code Format

**Format:** `SCP-XXXX-XXXX`
- Prefix: `SCP` (Scoopi)
- Two groups of 4 characters
- Characters: A-Z (excluding I, O), 2-9 (excluding 0, 1)
- Total combinations: 32^8 = 1,099,511,627,776

**Examples:**
- `SCP-A7B2-K9M4`
- `SCP-X3Y8-P2Q7`
- `SCP-H5J6-N4R9`

---

**Last Review Date:** 2025-11-28
**Status:** Ready for implementation
