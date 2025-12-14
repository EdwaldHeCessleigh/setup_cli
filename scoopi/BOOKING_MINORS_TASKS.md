# Booking Minors Management - Implementation Tasks

**Last Updated:** 2025-12-03
**PRD Reference:** `/Users/edwaldhe/Documents/project/scoopi-cms/PRD-booking-minors-management.md`

## Overview

This document provides actionable implementation tasks for the Booking Minors Management feature, which introduces:
- Display of minors associated with bookings on the booking detail page
- Waiver status visibility for each minor (Signed/Pending)
- Ability to add minors from customer's signed waiver history
- Ability to remove minors from bookings
- Check-in validation requiring at least one minor with a signed waiver

## Current State
- Booking detail page shows customer information but no minor details
- Waivers exist in the system with minor information (IsMinor flag, guardian details)
- No link between bookings and specific minors/waivers
- Check-in does not validate waiver compliance for minors

---

## Phase 1: Database Schema & Core Entities

### Backend Implementation

- [x] **1.1.0** Create new database entity

  - [x] Create `BookingMinor` entity
    ```csharp
    // Scoopi.Core/Entities/BookingMinor.cs
    public class BookingMinor : BaseEntity
    {
        public Guid Id { get; set; }
        public Guid BookingId { get; set; }
        public Booking Booking { get; set; } = null!;
        public Guid WaiverId { get; set; }
        public Waiver Waiver { get; set; } = null!;
        public DateTime AddedAt { get; set; }
        public Guid? AddedByStaffId { get; set; }
        public User? AddedByStaff { get; set; }
    }
    ```

- [x] **1.1.1** Create EF Core configuration (implemented inline in ApplicationDbContext.OnModelCreating)

  - [x] Create `BookingMinorConfiguration.cs` (inline implementation)
    ```csharp
    // Scoopi.Infrastructure/Data/Configurations/BookingMinorConfiguration.cs
    public class BookingMinorConfiguration : IEntityTypeConfiguration<BookingMinor>
    {
        public void Configure(EntityTypeBuilder<BookingMinor> builder)
        {
            builder.ToTable("BookingMinors");
            builder.HasKey(x => x.Id);

            builder.HasOne(x => x.Booking)
                .WithMany(x => x.BookingMinors)
                .HasForeignKey(x => x.BookingId)
                .OnDelete(DeleteBehavior.Cascade);

            builder.HasOne(x => x.Waiver)
                .WithMany(x => x.BookingMinors)
                .HasForeignKey(x => x.WaiverId)
                .OnDelete(DeleteBehavior.Cascade);

            builder.HasOne(x => x.AddedByStaff)
                .WithMany()
                .HasForeignKey(x => x.AddedByStaffId)
                .OnDelete(DeleteBehavior.SetNull);

            // Composite unique index to prevent duplicate minor-booking associations
            builder.HasIndex(x => new { x.BookingId, x.WaiverId }).IsUnique();

            // Individual indexes for query performance
            builder.HasIndex(x => x.BookingId);
            builder.HasIndex(x => x.WaiverId);
        }
    }
    ```

- [x] **1.1.2** Modify existing entities

  - [x] Add navigation to `Booking` entity:
    ```csharp
    // In Scoopi.Core/Entities/Booking.cs
    public ICollection<BookingMinor> BookingMinors { get; set; } = new List<BookingMinor>();
    ```

  - [x] Add navigation to `Waiver` entity:
    ```csharp
    // In Scoopi.Core/Entities/Waiver.cs
    public ICollection<BookingMinor> BookingMinors { get; set; } = new List<BookingMinor>();
    ```

- [x] **1.1.3** Add DbSet to `ApplicationDbContext`
  ```csharp
  // In Scoopi.Infrastructure/Data/ApplicationDbContext.cs
  public DbSet<BookingMinor> BookingMinors { get; set; } = null!;
  ```

- [x] **1.1.4** Register configuration in DbContext (inline in OnModelCreating)
  ```csharp
  // In ApplicationDbContext.OnModelCreating - inline configuration
  modelBuilder.Entity<BookingMinor>(entity => { ... });
  ```

- [x] **1.1.5** Create and run EF Core migration
  ```bash
  cd cms-backend
  dotnet ef migrations add AddBookingMinors --project Scoopi.Infrastructure --startup-project Scoopi.API --context ApplicationDbContext
  dotnet ef database update --project Scoopi.Infrastructure --startup-project Scoopi.API --context ApplicationDbContext
  ```
  **Completed:** Migration `20251203002529_AddBookingMinors.cs` created and applied successfully.

---

## Phase 2: DTOs and Request/Response Models

### Create DTOs

- [x] **2.1.0** Create Booking Minor DTOs
  **Completed:** Created `Scoopi.Core/DTOs/BookingMinorDtos.cs`
  ```csharp
  // Scoopi.Core/DTOs/BookingMinorDtos.cs

  /// <summary>
  /// Response DTO for a minor associated with a booking
  /// </summary>
  public class BookingMinorResponse
  {
      public Guid WaiverId { get; set; }
      public string MinorName { get; set; } = string.Empty;
      public DateTime? DateOfBirth { get; set; }
      public DateTime? WaiverSignedAt { get; set; }
      public bool HasValidWaiver { get; set; }
      public bool HasPdf { get; set; }
      public DateTime AddedAt { get; set; }
      public string? AddedByStaffName { get; set; }
  }

  /// <summary>
  /// Request DTO for adding minors to a booking
  /// </summary>
  public class AddBookingMinorsRequest
  {
      [Required]
      public List<Guid> WaiverIds { get; set; } = new();
  }

  /// <summary>
  /// Response DTO for available minors that can be added to a booking
  /// </summary>
  public class AvailableMinorWaiverResponse
  {
      public Guid WaiverId { get; set; }
      public string MinorName { get; set; } = string.Empty;
      public DateTime? DateOfBirth { get; set; }
      public DateTime SignedAt { get; set; }
      public DateTime? ExpiresAt { get; set; }
      public bool IsExpired { get; set; }
      public bool HasPdf { get; set; }
  }

  /// <summary>
  /// Query parameters for searching available minor waivers
  /// </summary>
  public class AvailableMinorWaiversQuery
  {
      public string? Search { get; set; }
  }
  ```

- [x] **2.1.1** Update BookingResponse to include minors
  **Completed:** Added to `Scoopi.Core/DTOs/BookingDtos.cs`
  ```csharp
  // In Scoopi.Core/DTOs/BookingDtos.cs - BookingResponse class

  // Add to existing BookingResponse:
  public List<BookingMinorResponse> Minors { get; set; } = new();
  public bool HasMinorWithValidWaiver { get; set; }
  public int MinorCount { get; set; }
  ```

---

## Phase 3: Core Backend Service

### Booking Minor Service

- [x] **3.1.0** Create `IBookingMinorService` interface
  **Completed:** Created `Scoopi.Core/Interfaces/IBookingMinorService.cs`
  ```csharp
  // Scoopi.Core/Interfaces/IBookingMinorService.cs
  public interface IBookingMinorService
  {
      /// <summary>
      /// Get all minors associated with a booking
      /// </summary>
      Task<IEnumerable<BookingMinorResponse>> GetMinorsByBookingIdAsync(Guid bookingId);

      /// <summary>
      /// Add minors to a booking
      /// </summary>
      Task<IEnumerable<BookingMinorResponse>> AddMinorsAsync(Guid bookingId, AddBookingMinorsRequest request, Guid? staffId = null);

      /// <summary>
      /// Remove a minor from a booking
      /// </summary>
      Task<bool> RemoveMinorAsync(Guid bookingId, Guid waiverId);

      /// <summary>
      /// Get available minor waivers for a customer that can be added to a booking
      /// </summary>
      Task<IEnumerable<AvailableMinorWaiverResponse>> GetAvailableMinorWaiversAsync(Guid customerId, Guid bookingId, AvailableMinorWaiversQuery? query = null);

      /// <summary>
      /// Check if booking has at least one minor with a valid signed waiver
      /// </summary>
      Task<bool> HasMinorWithValidWaiverAsync(Guid bookingId);
  }
  ```

- [x] **3.1.1** Implement `BookingMinorService`
  **Completed:** Created `Scoopi.Infrastructure/Services/BookingMinorService.cs`
  ```csharp
  // Scoopi.Infrastructure/Services/BookingMinorService.cs
  public class BookingMinorService : IBookingMinorService
  {
      private readonly ScoopiDbContext _context;
      private readonly ILogger<BookingMinorService> _logger;

      public BookingMinorService(ScoopiDbContext context, ILogger<BookingMinorService> logger)
      {
          _context = context;
          _logger = logger;
      }

      public async Task<IEnumerable<BookingMinorResponse>> GetMinorsByBookingIdAsync(Guid bookingId)
      {
          var minors = await _context.BookingMinors
              .Include(bm => bm.Waiver)
              .Include(bm => bm.AddedByStaff)
              .Where(bm => bm.BookingId == bookingId)
              .OrderBy(bm => bm.AddedAt)
              .Select(bm => new BookingMinorResponse
              {
                  WaiverId = bm.WaiverId,
                  MinorName = bm.Waiver.SignerName,
                  DateOfBirth = bm.Waiver.ParticipantDateOfBirth,
                  WaiverSignedAt = bm.Waiver.SignedAt,
                  HasValidWaiver = bm.Waiver.IsValid && (bm.Waiver.ExpiresAt == null || bm.Waiver.ExpiresAt > DateTime.UtcNow),
                  HasPdf = !string.IsNullOrEmpty(bm.Waiver.S3Key),
                  AddedAt = bm.AddedAt,
                  AddedByStaffName = bm.AddedByStaff != null ? $"{bm.AddedByStaff.FirstName} {bm.AddedByStaff.LastName}" : null
              })
              .ToListAsync();

          return minors;
      }

      public async Task<IEnumerable<BookingMinorResponse>> AddMinorsAsync(Guid bookingId, AddBookingMinorsRequest request, Guid? staffId = null)
      {
          // Verify booking exists
          var booking = await _context.Bookings.FindAsync(bookingId);
          if (booking == null)
          {
              throw new KeyNotFoundException($"Booking with ID {bookingId} not found");
          }

          // Verify all waivers exist and are for minors
          var waivers = await _context.Waivers
              .Where(w => request.WaiverIds.Contains(w.Id) && w.IsMinor)
              .ToListAsync();

          if (waivers.Count != request.WaiverIds.Count)
          {
              throw new InvalidOperationException("One or more waiver IDs are invalid or not for minors");
          }

          // Check for existing associations
          var existingWaiverIds = await _context.BookingMinors
              .Where(bm => bm.BookingId == bookingId && request.WaiverIds.Contains(bm.WaiverId))
              .Select(bm => bm.WaiverId)
              .ToListAsync();

          var newWaiverIds = request.WaiverIds.Except(existingWaiverIds).ToList();

          // Create new associations
          var bookingMinors = newWaiverIds.Select(waiverId => new BookingMinor
          {
              Id = Guid.NewGuid(),
              BookingId = bookingId,
              WaiverId = waiverId,
              AddedAt = DateTime.UtcNow,
              AddedByStaffId = staffId
          }).ToList();

          _context.BookingMinors.AddRange(bookingMinors);
          await _context.SaveChangesAsync();

          _logger.LogInformation("Added {Count} minors to booking {BookingId}", bookingMinors.Count, bookingId);

          return await GetMinorsByBookingIdAsync(bookingId);
      }

      public async Task<bool> RemoveMinorAsync(Guid bookingId, Guid waiverId)
      {
          var bookingMinor = await _context.BookingMinors
              .FirstOrDefaultAsync(bm => bm.BookingId == bookingId && bm.WaiverId == waiverId);

          if (bookingMinor == null)
          {
              return false;
          }

          _context.BookingMinors.Remove(bookingMinor);
          await _context.SaveChangesAsync();

          _logger.LogInformation("Removed minor (waiver {WaiverId}) from booking {BookingId}", waiverId, bookingId);

          return true;
      }

      public async Task<IEnumerable<AvailableMinorWaiverResponse>> GetAvailableMinorWaiversAsync(
          Guid customerId,
          Guid bookingId,
          AvailableMinorWaiversQuery? query = null)
      {
          // Get customer email to find waivers by guardian email
          var customer = await _context.Customers.FindAsync(customerId);
          if (customer == null)
          {
              throw new KeyNotFoundException($"Customer with ID {customerId} not found");
          }

          // Get waiver IDs already associated with this booking
          var existingWaiverIds = await _context.BookingMinors
              .Where(bm => bm.BookingId == bookingId)
              .Select(bm => bm.WaiverId)
              .ToListAsync();

          // Find minor waivers signed by this customer (by email) that are not already added
          var waiversQuery = _context.Waivers
              .Where(w => w.IsMinor && w.IsValid)
              .Where(w => w.GuardianEmail == customer.Email || w.SignerEmail == customer.Email)
              .Where(w => !existingWaiverIds.Contains(w.Id));

          // Apply search filter if provided
          if (!string.IsNullOrWhiteSpace(query?.Search))
          {
              var searchLower = query.Search.ToLower();
              waiversQuery = waiversQuery.Where(w =>
                  w.SignerName.ToLower().Contains(searchLower));
          }

          var waivers = await waiversQuery
              .OrderByDescending(w => w.SignedAt)
              .Select(w => new AvailableMinorWaiverResponse
              {
                  WaiverId = w.Id,
                  MinorName = w.SignerName,
                  DateOfBirth = w.ParticipantDateOfBirth,
                  SignedAt = w.SignedAt,
                  ExpiresAt = w.ExpiresAt,
                  IsExpired = w.ExpiresAt.HasValue && w.ExpiresAt.Value < DateTime.UtcNow,
                  HasPdf = !string.IsNullOrEmpty(w.S3Key)
              })
              .ToListAsync();

          return waivers;
      }

      public async Task<bool> HasMinorWithValidWaiverAsync(Guid bookingId)
      {
          return await _context.BookingMinors
              .Include(bm => bm.Waiver)
              .AnyAsync(bm =>
                  bm.BookingId == bookingId &&
                  bm.Waiver.IsValid &&
                  (bm.Waiver.ExpiresAt == null || bm.Waiver.ExpiresAt > DateTime.UtcNow));
      }
  }
  ```

- [x] **3.1.2** Register service in DI container
  **Completed:** Added to `Scoopi.API/Program.cs` (line 281)
  ```csharp
  // In Scoopi.API/Program.cs
  builder.Services.AddScoped<IBookingMinorService, BookingMinorService>();
  ```

---

## Phase 4: API Controller

### Update Bookings Controller

- [x] **4.1.0** Add minor management endpoints to `BookingsController`
  **Completed:** Added to `Scoopi.API/Controllers/BookingsController.cs`
  - Added `IBookingMinorService` injection
  - Added `GET {id}/minors` - Get minors for a booking
  - Added `POST {id}/minors` - Add minors to a booking
  - Added `DELETE {id}/minors/{waiverId}` - Remove a minor
  - Added `GET {id}/available-minors` - Get available minor waivers
  - Added `GET {id}/minors/validate` - Validate minor waiver status
  ```csharp
  // Add to Scoopi.API/Controllers/BookingsController.cs

  private readonly IBookingMinorService _bookingMinorService;

  // Update constructor to inject IBookingMinorService

  /// <summary>
  /// Get all minors associated with a booking
  /// </summary>
  [HttpGet("{id}/minors")]
  [Authorize(Roles = "Super Admin,Store Manager,Staff")]
  [ProducesResponseType(typeof(IEnumerable<BookingMinorResponse>), StatusCodes.Status200OK)]
  [ProducesResponseType(StatusCodes.Status404NotFound)]
  public async Task<ActionResult<IEnumerable<BookingMinorResponse>>> GetMinors(Guid id)
  {
      var booking = await _bookingService.GetByIdAsync(id);
      if (booking == null)
      {
          return NotFound(new { message = $"Booking with ID {id} not found" });
      }

      var minors = await _bookingMinorService.GetMinorsByBookingIdAsync(id);
      return Ok(minors);
  }

  /// <summary>
  /// Add minors to a booking
  /// </summary>
  [HttpPost("{id}/minors")]
  [Authorize(Roles = "Super Admin,Store Manager,Staff")]
  [ProducesResponseType(typeof(IEnumerable<BookingMinorResponse>), StatusCodes.Status200OK)]
  [ProducesResponseType(StatusCodes.Status404NotFound)]
  [ProducesResponseType(StatusCodes.Status400BadRequest)]
  public async Task<ActionResult<IEnumerable<BookingMinorResponse>>> AddMinors(Guid id, [FromBody] AddBookingMinorsRequest request)
  {
      try
      {
          var staffId = GetCurrentStaffId();
          var minors = await _bookingMinorService.AddMinorsAsync(id, request, staffId);
          return Ok(minors);
      }
      catch (KeyNotFoundException ex)
      {
          return NotFound(new { message = ex.Message });
      }
      catch (InvalidOperationException ex)
      {
          return BadRequest(new { message = ex.Message });
      }
  }

  /// <summary>
  /// Remove a minor from a booking
  /// </summary>
  [HttpDelete("{id}/minors/{waiverId}")]
  [Authorize(Roles = "Super Admin,Store Manager,Staff")]
  [ProducesResponseType(StatusCodes.Status204NoContent)]
  [ProducesResponseType(StatusCodes.Status404NotFound)]
  public async Task<IActionResult> RemoveMinor(Guid id, Guid waiverId)
  {
      var result = await _bookingMinorService.RemoveMinorAsync(id, waiverId);
      if (!result)
      {
          return NotFound(new { message = "Minor not found in this booking" });
      }
      return NoContent();
  }

  /// <summary>
  /// Get available minor waivers for a customer that can be added to a booking
  /// </summary>
  [HttpGet("{id}/available-minors")]
  [Authorize(Roles = "Super Admin,Store Manager,Staff")]
  [ProducesResponseType(typeof(IEnumerable<AvailableMinorWaiverResponse>), StatusCodes.Status200OK)]
  [ProducesResponseType(StatusCodes.Status404NotFound)]
  public async Task<ActionResult<IEnumerable<AvailableMinorWaiverResponse>>> GetAvailableMinors(
      Guid id,
      [FromQuery] AvailableMinorWaiversQuery? query = null)
  {
      var booking = await _bookingService.GetByIdAsync(id);
      if (booking == null)
      {
          return NotFound(new { message = $"Booking with ID {id} not found" });
      }

      var availableMinors = await _bookingMinorService.GetAvailableMinorWaiversAsync(
          booking.CustomerId, id, query);
      return Ok(availableMinors);
  }

  /// <summary>
  /// Check if booking has a minor with valid waiver (for check-in validation)
  /// </summary>
  [HttpGet("{id}/minors/validate")]
  [Authorize(Roles = "Super Admin,Store Manager,Staff")]
  [ProducesResponseType(typeof(object), StatusCodes.Status200OK)]
  public async Task<ActionResult> ValidateMinorWaiver(Guid id)
  {
      var hasValidWaiver = await _bookingMinorService.HasMinorWithValidWaiverAsync(id);
      return Ok(new { hasMinorWithValidWaiver = hasValidWaiver });
  }

  // Helper method to get current staff ID from claims
  private Guid? GetCurrentStaffId()
  {
      var staffIdClaim = User.FindFirst("staffId")?.Value;
      return Guid.TryParse(staffIdClaim, out var staffId) ? staffId : null;
  }
  ```

---

## Phase 5: Update Booking Service

### Include Minors in Booking Response

- [x] **5.1.0** Update `BookingService.GetByIdAsync` to include minors
  **Completed:** Updated `Scoopi.Infrastructure/Services/BookingService.cs`:
  - Added `BookingMinors` includes with `ThenInclude` for Waiver and AddedByStaff in `GetByIdAsync` and `GetByReferenceNumberAsync`
  - Updated `MapToResponse` to populate Minors, MinorCount, and HasMinorWithValidWaiver
  ```csharp
  // In Scoopi.Core/Services/BookingService.cs

  // When mapping Booking to BookingResponse, include minors:

  public async Task<BookingResponse?> GetByIdAsync(Guid id)
  {
      var booking = await _context.Bookings
          .Include(b => b.Customer)
          .Include(b => b.Session)
              .ThenInclude(s => s.SessionType)
          .Include(b => b.Session)
              .ThenInclude(s => s.Location)
          .Include(b => b.BookingMinors)
              .ThenInclude(bm => bm.Waiver)
          .Include(b => b.BookingMinors)
              .ThenInclude(bm => bm.AddedByStaff)
          .FirstOrDefaultAsync(b => b.Id == id);

      if (booking == null)
      {
          return null;
      }

      var response = MapToResponse(booking);

      // Add minors to response
      response.Minors = booking.BookingMinors.Select(bm => new BookingMinorResponse
      {
          WaiverId = bm.WaiverId,
          MinorName = bm.Waiver.SignerName,
          DateOfBirth = bm.Waiver.ParticipantDateOfBirth,
          WaiverSignedAt = bm.Waiver.SignedAt,
          HasValidWaiver = bm.Waiver.IsValid && (bm.Waiver.ExpiresAt == null || bm.Waiver.ExpiresAt > DateTime.UtcNow),
          HasPdf = !string.IsNullOrEmpty(bm.Waiver.S3Key),
          AddedAt = bm.AddedAt,
          AddedByStaffName = bm.AddedByStaff != null ? $"{bm.AddedByStaff.FirstName} {bm.AddedByStaff.LastName}" : null
      }).ToList();

      response.MinorCount = response.Minors.Count;
      response.HasMinorWithValidWaiver = response.Minors.Any(m => m.HasValidWaiver);

      return response;
  }
  ```

### Update Check-in Validation

- [x] **5.2.0** Update check-in logic to validate minors
  **Completed:** Updated `CheckInAsync` in `Scoopi.Infrastructure/Services/BookingService.cs`:
  - Added `BookingMinors` include with `ThenInclude` for Waiver in the check-in query
  - Added logic to check for minors with valid waivers: `hasMinors` and `hasMinorWithValidWaiver`
  - Updated waiver requirement to allow either customer waiver OR at least one minor with valid waiver
  - Updated error message to be context-aware (minors vs non-minors booking)
  ```csharp
  // In the check-in endpoint or service method

  public async Task<CheckInResult> CheckInAsync(Guid bookingId, CheckInRequest request)
  {
      var booking = await _context.Bookings
          .Include(b => b.BookingMinors)
              .ThenInclude(bm => bm.Waiver)
          .FirstOrDefaultAsync(b => b.Id == bookingId);

      if (booking == null)
      {
          return new CheckInResult { Success = false, Error = "Booking not found" };
      }

      // Check for minors with valid waivers (unless override is provided)
      if (!request.WaiverOverride)
      {
          var hasValidWaiver = booking.BookingMinors.Any(bm =>
              bm.Waiver.IsValid &&
              (bm.Waiver.ExpiresAt == null || bm.Waiver.ExpiresAt > DateTime.UtcNow));

          if (!hasValidWaiver && booking.BookingMinors.Count == 0)
          {
              // For bookings without minors, check the existing waiver validation logic
              // This maintains backward compatibility
          }
          else if (!hasValidWaiver)
          {
              return new CheckInResult
              {
                  Success = false,
                  Error = "At least one minor with a signed waiver is required for check-in",
                  RequiresWaiverOverride = true
              };
          }
      }

      // Continue with existing check-in logic...
  }
  ```

---

## Phase 6: CMS Frontend - TypeScript Models

### Create Models

- [x] **6.1.0** Create booking minor models
  **Completed:** Created `cms-frontend/src/app/core/models/booking-minor.models.ts` with:
  - `BookingMinor` interface
  - `AddBookingMinorsRequest` interface
  - `AvailableMinorWaiver` interface
  - `AvailableMinorWaiversQuery` interface
  ```typescript
  // cms-frontend/src/app/features/bookings/models/booking-minor.model.ts

  export interface BookingMinor {
    waiverId: string;
    minorName: string;
    dateOfBirth: string | null;
    waiverSignedAt: string | null;
    hasValidWaiver: boolean;
    hasPdf: boolean;
    addedAt: string;
    addedByStaffName: string | null;
  }

  export interface AddBookingMinorsRequest {
    waiverIds: string[];
  }

  export interface AvailableMinorWaiver {
    waiverId: string;
    minorName: string;
    dateOfBirth: string | null;
    signedAt: string;
    expiresAt: string | null;
    isExpired: boolean;
    hasPdf: boolean;
  }

  export interface AvailableMinorWaiversQuery {
    search?: string;
  }
  ```

- [x] **6.1.1** Update Booking model to include minors
  **Completed:** Updated `cms-frontend/src/app/core/models/booking.models.ts`:
  - Added import for `BookingMinor` from `./booking-minor.models`
  - Added `minors?: BookingMinor[]` property
  - Added `hasMinorWithValidWaiver?: boolean` property
  - Added `minorCount?: number` property
  ```typescript
  // In cms-frontend/src/app/core/models/booking.models.ts

  // Add to Booking interface:
  minors: BookingMinor[];
  hasMinorWithValidWaiver: boolean;
  minorCount: number;
  ```

---

## Phase 7: CMS Frontend - Service

### Create/Update Booking Minor Service

- [x] **7.1.0** Add minor methods to BookingService
  **Completed:** Updated `cms-frontend/src/app/core/services/booking.service.ts`:
  - Added imports for `BookingMinor`, `AddBookingMinorsRequest`, `AvailableMinorWaiver`, `AvailableMinorWaiversQuery`
  - Added `getMinors(bookingId: string)` method
  - Added `addMinors(bookingId: string, request: AddBookingMinorsRequest)` method
  - Added `removeMinor(bookingId: string, waiverId: string)` method
  - Added `getAvailableMinors(bookingId: string, query?)` method
  - Added `validateMinorWaiver(bookingId: string)` method
  ```typescript
  // cms-frontend/src/app/features/bookings/services/booking.service.ts

  // Add these methods to the existing BookingService:

  getMinors(bookingId: string): Observable<BookingMinor[]> {
    return this.http.get<BookingMinor[]>(`${this.apiUrl}/${bookingId}/minors`);
  }

  addMinors(bookingId: string, request: AddBookingMinorsRequest): Observable<BookingMinor[]> {
    return this.http.post<BookingMinor[]>(`${this.apiUrl}/${bookingId}/minors`, request);
  }

  removeMinor(bookingId: string, waiverId: string): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${bookingId}/minors/${waiverId}`);
  }

  getAvailableMinors(bookingId: string, query?: AvailableMinorWaiversQuery): Observable<AvailableMinorWaiver[]> {
    let params = new HttpParams();
    if (query?.search) {
      params = params.set('search', query.search);
    }
    return this.http.get<AvailableMinorWaiver[]>(`${this.apiUrl}/${bookingId}/available-minors`, { params });
  }

  validateMinorWaiver(bookingId: string): Observable<{ hasMinorWithValidWaiver: boolean }> {
    return this.http.get<{ hasMinorWithValidWaiver: boolean }>(`${this.apiUrl}/${bookingId}/minors/validate`);
  }
  ```

---

## Phase 8: CMS Frontend - Components

### Minors List Component

- [x] **8.1.0** Create `booking-minors-list` component
  **Completed:** Created standalone component at `cms-frontend/src/app/features/bookings/components/booking-minors-list/`
  ```bash
  cd cms-frontend
  ng generate component features/bookings/components/booking-minors-list --standalone
  ```

- [x] **8.1.1** Implement `booking-minors-list.component.ts`
  **Completed:** Implemented with signals, BookingService, and WaiverService integration
  ```typescript
  // cms-frontend/src/app/features/bookings/components/booking-minors-list/booking-minors-list.component.ts

  import { Component, Input, Output, EventEmitter, OnInit } from '@angular/core';
  import { CommonModule } from '@angular/common';
  import { ButtonModule } from 'primeng/button';
  import { TagModule } from 'primeng/tag';
  import { TooltipModule } from 'primeng/tooltip';
  import { ConfirmDialogModule } from 'primeng/confirmdialog';
  import { ConfirmationService, MessageService } from 'primeng/api';
  import { BookingMinor } from '../../models/booking-minor.model';
  import { BookingService } from '../../services/booking.service';
  import { WaiverService } from '../../../waivers/services/waiver.service';

  @Component({
    selector: 'app-booking-minors-list',
    standalone: true,
    imports: [
      CommonModule,
      ButtonModule,
      TagModule,
      TooltipModule,
      ConfirmDialogModule
    ],
    templateUrl: './booking-minors-list.component.html',
    styleUrls: ['./booking-minors-list.component.scss']
  })
  export class BookingMinorsListComponent implements OnInit {
    @Input() bookingId!: string;
    @Input() minors: BookingMinor[] = [];
    @Output() minorsChanged = new EventEmitter<void>();
    @Output() addMinorClick = new EventEmitter<void>();

    loading = false;

    constructor(
      private bookingService: BookingService,
      private waiverService: WaiverService,
      private confirmationService: ConfirmationService,
      private messageService: MessageService
    ) {}

    ngOnInit(): void {}

    viewWaiver(minor: BookingMinor): void {
      if (minor.hasPdf) {
        this.waiverService.getDownloadUrl(minor.waiverId).subscribe({
          next: (response) => {
            window.open(response.downloadUrl, '_blank');
          },
          error: () => {
            this.messageService.add({
              severity: 'error',
              summary: 'Error',
              detail: 'Failed to get waiver PDF'
            });
          }
        });
      }
    }

    confirmRemove(minor: BookingMinor): void {
      this.confirmationService.confirm({
        message: `Are you sure you want to remove ${minor.minorName} from this booking?`,
        header: 'Remove Minor',
        icon: 'pi pi-exclamation-triangle',
        acceptButtonStyleClass: 'p-button-danger',
        accept: () => {
          this.removeMinor(minor);
        }
      });
    }

    private removeMinor(minor: BookingMinor): void {
      this.loading = true;
      this.bookingService.removeMinor(this.bookingId, minor.waiverId).subscribe({
        next: () => {
          this.messageService.add({
            severity: 'success',
            summary: 'Success',
            detail: `${minor.minorName} removed from booking`
          });
          this.minorsChanged.emit();
        },
        error: () => {
          this.messageService.add({
            severity: 'error',
            summary: 'Error',
            detail: 'Failed to remove minor'
          });
        },
        complete: () => {
          this.loading = false;
        }
      });
    }

    formatDate(dateString: string | null): string {
      if (!dateString) return 'N/A';
      return new Date(dateString).toLocaleDateString('en-AU', {
        day: '2-digit',
        month: 'short',
        year: 'numeric'
      });
    }
  }
  ```

- [x] **8.1.2** Implement `booking-minors-list.component.html`
  **Completed:** Implemented with Angular 17+ @if/@for control flow syntax
  ```html
  <!-- cms-frontend/src/app/features/bookings/components/booking-minors-list/booking-minors-list.component.html -->

  <div class="minors-section">
    <div class="section-header">
      <h4><i class="pi pi-users"></i> Minors</h4>
    </div>

    <div class="minors-list" *ngIf="minors.length > 0; else noMinors">
      <div class="minor-card" *ngFor="let minor of minors">
        <div class="minor-info">
          <div class="minor-name">{{ minor.minorName }}</div>
          <div class="minor-dob" *ngIf="minor.dateOfBirth">
            DOB: {{ formatDate(minor.dateOfBirth) }}
          </div>
        </div>

        <div class="minor-status">
          <p-tag
            *ngIf="minor.hasValidWaiver"
            severity="success"
            value="Waiver Signed"
            icon="pi pi-check">
          </p-tag>
          <p-tag
            *ngIf="!minor.hasValidWaiver"
            severity="warning"
            value="Waiver Pending"
            icon="pi pi-exclamation-triangle">
          </p-tag>
        </div>

        <div class="minor-actions">
          <button
            pButton
            type="button"
            icon="pi pi-eye"
            class="p-button-text p-button-sm"
            pTooltip="View Waiver"
            tooltipPosition="top"
            *ngIf="minor.hasPdf"
            (click)="viewWaiver(minor)"
            [disabled]="loading">
          </button>
          <button
            pButton
            type="button"
            icon="pi pi-trash"
            class="p-button-text p-button-danger p-button-sm"
            pTooltip="Remove Minor"
            tooltipPosition="top"
            (click)="confirmRemove(minor)"
            [disabled]="loading">
          </button>
        </div>
      </div>
    </div>

    <ng-template #noMinors>
      <div class="no-minors">
        <p>No minors added to this booking</p>
      </div>
    </ng-template>

    <div class="add-minor-button">
      <button
        pButton
        type="button"
        label="Add Minor"
        icon="pi pi-plus"
        class="p-button-outlined p-button-sm"
        (click)="addMinorClick.emit()"
        [disabled]="loading">
      </button>
    </div>
  </div>

  <p-confirmDialog></p-confirmDialog>
  ```

- [x] **8.1.3** Implement `booking-minors-list.component.css`
  **Completed:** Implemented using CSS (not SCSS) following project conventions
  ```scss
  // cms-frontend/src/app/features/bookings/components/booking-minors-list/booking-minors-list.component.scss

  .minors-section {
    margin-top: 1rem;
    padding: 1rem;
    background-color: var(--surface-ground);
    border-radius: 6px;

    .section-header {
      margin-bottom: 1rem;

      h4 {
        margin: 0;
        display: flex;
        align-items: center;
        gap: 0.5rem;
        font-size: 1rem;
        color: var(--text-color);
      }
    }

    .minors-list {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
    }

    .minor-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.75rem 1rem;
      background-color: var(--surface-card);
      border-radius: 4px;
      border: 1px solid var(--surface-border);

      .minor-info {
        flex: 1;

        .minor-name {
          font-weight: 600;
          color: var(--text-color);
        }

        .minor-dob {
          font-size: 0.875rem;
          color: var(--text-color-secondary);
        }
      }

      .minor-status {
        margin: 0 1rem;
      }

      .minor-actions {
        display: flex;
        gap: 0.25rem;
      }
    }

    .no-minors {
      padding: 1rem;
      text-align: center;
      color: var(--text-color-secondary);

      p {
        margin: 0;
      }
    }

    .add-minor-button {
      margin-top: 1rem;
      display: flex;
      justify-content: center;
    }
  }
  ```

### Add Minor Modal Component

- [x] **8.2.0** Create `add-minor-modal` component
  **Completed:** Created standalone component at `cms-frontend/src/app/features/bookings/components/add-minor-modal/`
  ```bash
  ng generate component features/bookings/components/add-minor-modal --standalone
  ```

- [x] **8.2.1** Implement `add-minor-modal.component.ts`
  **Completed:** Implemented with signals, debounced search, and BookingService integration
  ```typescript
  // cms-frontend/src/app/features/bookings/components/add-minor-modal/add-minor-modal.component.ts

  import { Component, EventEmitter, Input, OnInit, Output } from '@angular/core';
  import { CommonModule } from '@angular/common';
  import { FormsModule } from '@angular/forms';
  import { DialogModule } from 'primeng/dialog';
  import { ButtonModule } from 'primeng/button';
  import { InputTextModule } from 'primeng/inputtext';
  import { CheckboxModule } from 'primeng/checkbox';
  import { TagModule } from 'primeng/tag';
  import { ProgressSpinnerModule } from 'primeng/progressspinner';
  import { MessageService } from 'primeng/api';
  import { debounceTime, Subject } from 'rxjs';
  import { AvailableMinorWaiver } from '../../models/booking-minor.model';
  import { BookingService } from '../../services/booking.service';

  @Component({
    selector: 'app-add-minor-modal',
    standalone: true,
    imports: [
      CommonModule,
      FormsModule,
      DialogModule,
      ButtonModule,
      InputTextModule,
      CheckboxModule,
      TagModule,
      ProgressSpinnerModule
    ],
    templateUrl: './add-minor-modal.component.html',
    styleUrls: ['./add-minor-modal.component.scss']
  })
  export class AddMinorModalComponent implements OnInit {
    @Input() visible = false;
    @Input() bookingId!: string;
    @Output() visibleChange = new EventEmitter<boolean>();
    @Output() minorsAdded = new EventEmitter<void>();

    availableMinors: AvailableMinorWaiver[] = [];
    selectedWaiverIds: string[] = [];
    searchTerm = '';
    loading = false;
    adding = false;

    private searchSubject = new Subject<string>();

    constructor(
      private bookingService: BookingService,
      private messageService: MessageService
    ) {}

    ngOnInit(): void {
      this.searchSubject.pipe(debounceTime(300)).subscribe((search) => {
        this.loadAvailableMinors(search);
      });
    }

    onShow(): void {
      this.selectedWaiverIds = [];
      this.searchTerm = '';
      this.loadAvailableMinors();
    }

    onHide(): void {
      this.visibleChange.emit(false);
    }

    onSearchChange(): void {
      this.searchSubject.next(this.searchTerm);
    }

    loadAvailableMinors(search?: string): void {
      this.loading = true;
      this.bookingService.getAvailableMinors(this.bookingId, { search }).subscribe({
        next: (minors) => {
          this.availableMinors = minors;
        },
        error: () => {
          this.messageService.add({
            severity: 'error',
            summary: 'Error',
            detail: 'Failed to load available minors'
          });
        },
        complete: () => {
          this.loading = false;
        }
      });
    }

    isSelected(waiverId: string): boolean {
      return this.selectedWaiverIds.includes(waiverId);
    }

    toggleSelection(waiverId: string): void {
      const index = this.selectedWaiverIds.indexOf(waiverId);
      if (index === -1) {
        this.selectedWaiverIds.push(waiverId);
      } else {
        this.selectedWaiverIds.splice(index, 1);
      }
    }

    addSelected(): void {
      if (this.selectedWaiverIds.length === 0) return;

      this.adding = true;
      this.bookingService.addMinors(this.bookingId, { waiverIds: this.selectedWaiverIds }).subscribe({
        next: () => {
          this.messageService.add({
            severity: 'success',
            summary: 'Success',
            detail: `Added ${this.selectedWaiverIds.length} minor(s) to booking`
          });
          this.minorsAdded.emit();
          this.onHide();
        },
        error: () => {
          this.messageService.add({
            severity: 'error',
            summary: 'Error',
            detail: 'Failed to add minors'
          });
        },
        complete: () => {
          this.adding = false;
        }
      });
    }

    formatDate(dateString: string | null): string {
      if (!dateString) return 'N/A';
      return new Date(dateString).toLocaleDateString('en-AU', {
        day: '2-digit',
        month: 'short',
        year: 'numeric'
      });
    }
  }
  ```

- [x] **8.2.2** Implement `add-minor-modal.component.html`
  **Completed:** Implemented with Angular 17+ @if/@for control flow syntax and custom modal styling
  ```html
  <!-- cms-frontend/src/app/features/bookings/components/add-minor-modal/add-minor-modal.component.html -->

  <p-dialog
    header="Add Minors to Booking"
    [(visible)]="visible"
    [modal]="true"
    [style]="{ width: '500px' }"
    [closable]="true"
    (onShow)="onShow()"
    (onHide)="onHide()">

    <div class="add-minor-content">
      <!-- Search Input -->
      <div class="search-section">
        <span class="p-input-icon-left w-full">
          <i class="pi pi-search"></i>
          <input
            type="text"
            pInputText
            [(ngModel)]="searchTerm"
            (ngModelChange)="onSearchChange()"
            placeholder="Search by name..."
            class="w-full" />
        </span>
      </div>

      <!-- Available Minors List -->
      <div class="minors-list-section">
        <p class="section-label">Select minors from signed waivers:</p>

        <div class="loading-spinner" *ngIf="loading">
          <p-progressSpinner [style]="{ width: '40px', height: '40px' }"></p-progressSpinner>
        </div>

        <div class="available-minors-list" *ngIf="!loading">
          <div
            class="available-minor-item"
            *ngFor="let minor of availableMinors"
            [class.selected]="isSelected(minor.waiverId)"
            [class.expired]="minor.isExpired"
            (click)="!minor.isExpired && toggleSelection(minor.waiverId)">

            <p-checkbox
              [ngModel]="isSelected(minor.waiverId)"
              [binary]="true"
              [disabled]="minor.isExpired">
            </p-checkbox>

            <div class="minor-details">
              <div class="minor-name">{{ minor.minorName }}</div>
              <div class="minor-meta">
                <span *ngIf="minor.dateOfBirth">DOB: {{ formatDate(minor.dateOfBirth) }}</span>
                <span>Waiver signed: {{ formatDate(minor.signedAt) }}</span>
              </div>
            </div>

            <p-tag
              *ngIf="minor.isExpired"
              severity="danger"
              value="Expired">
            </p-tag>
          </div>

          <div class="no-minors-available" *ngIf="availableMinors.length === 0">
            <p>No available minors with signed waivers found for this customer.</p>
          </div>
        </div>
      </div>

      <!-- Selected Count -->
      <div class="selected-count" *ngIf="selectedWaiverIds.length > 0">
        Selected: {{ selectedWaiverIds.length }} minor(s)
      </div>
    </div>

    <ng-template pTemplate="footer">
      <button
        pButton
        type="button"
        label="Cancel"
        class="p-button-text"
        (click)="onHide()">
      </button>
      <button
        pButton
        type="button"
        label="Add Selected"
        icon="pi pi-plus"
        [disabled]="selectedWaiverIds.length === 0 || adding"
        [loading]="adding"
        (click)="addSelected()">
      </button>
    </ng-template>
  </p-dialog>
  ```

- [x] **8.2.3** Implement `add-minor-modal.component.css`
  **Completed:** Implemented using CSS (not SCSS) following project conventions
  ```scss
  // cms-frontend/src/app/features/bookings/components/add-minor-modal/add-minor-modal.component.scss

  .add-minor-content {
    .search-section {
      margin-bottom: 1rem;
    }

    .section-label {
      font-weight: 500;
      color: var(--text-color-secondary);
      margin-bottom: 0.75rem;
    }

    .loading-spinner {
      display: flex;
      justify-content: center;
      padding: 2rem;
    }

    .available-minors-list {
      max-height: 300px;
      overflow-y: auto;
      border: 1px solid var(--surface-border);
      border-radius: 4px;
    }

    .available-minor-item {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      padding: 0.75rem 1rem;
      border-bottom: 1px solid var(--surface-border);
      cursor: pointer;
      transition: background-color 0.15s;

      &:last-child {
        border-bottom: none;
      }

      &:hover:not(.expired) {
        background-color: var(--surface-hover);
      }

      &.selected {
        background-color: var(--primary-color-text);
      }

      &.expired {
        opacity: 0.6;
        cursor: not-allowed;
      }

      .minor-details {
        flex: 1;

        .minor-name {
          font-weight: 600;
          color: var(--text-color);
        }

        .minor-meta {
          font-size: 0.875rem;
          color: var(--text-color-secondary);

          span {
            display: block;
          }
        }
      }
    }

    .no-minors-available {
      padding: 2rem;
      text-align: center;
      color: var(--text-color-secondary);
    }

    .selected-count {
      margin-top: 1rem;
      font-weight: 500;
      color: var(--primary-color);
    }
  }
  ```

---

## Phase 9: Integrate into Booking Detail Page

### Update Booking Detail Component

- [x] **9.1.0** Update booking detail component to include minors section
  **Completed:** Updated `cms-frontend/src/app/features/bookings/components/booking-detail/booking-detail.component.ts`:
  - Added imports for `BookingMinorsListComponent` and `AddMinorModalComponent`
  - Added `showAddMinorModal` signal
  - Added `onMinorsChanged()`, `openAddMinorModal()`, `onMinorsAdded()`, and `hasMinorsWithoutValidWaiver()` methods
  ```typescript
  // In cms-frontend/src/app/features/bookings/booking-detail/booking-detail.component.ts

  // Add imports
  import { BookingMinorsListComponent } from '../components/booking-minors-list/booking-minors-list.component';
  import { AddMinorModalComponent } from '../components/add-minor-modal/add-minor-modal.component';
  import { BookingMinor } from '../models/booking-minor.model';

  // Add to component imports array
  imports: [
    // ... existing imports
    BookingMinorsListComponent,
    AddMinorModalComponent
  ]

  // Add properties
  showAddMinorModal = false;

  // Add methods
  onMinorsChanged(): void {
    this.loadBooking(); // Reload booking to get updated minors list
  }

  openAddMinorModal(): void {
    this.showAddMinorModal = true;
  }

  onMinorsAdded(): void {
    this.showAddMinorModal = false;
    this.loadBooking();
  }
  ```

- [x] **9.1.1** Add minors section to booking detail template
  **Completed:** Updated `cms-frontend/src/app/features/bookings/components/booking-detail/booking-detail.component.html`:
  - Added `<app-booking-minors-list>` component in Customer Information card
  - Added "Add Minor to Booking" button when no minors exist
  - Added `<app-add-minor-modal>` component at the bottom of the template
  ```html
  <!-- In booking-detail.component.html -->
  <!-- Add within the Customer Information card, after customer details -->

  <app-booking-minors-list
    [bookingId]="booking.id"
    [minors]="booking.minors"
    (minorsChanged)="onMinorsChanged()"
    (addMinorClick)="openAddMinorModal()">
  </app-booking-minors-list>

  <!-- Add at the bottom of the template -->
  <app-add-minor-modal
    [(visible)]="showAddMinorModal"
    [bookingId]="booking.id"
    (minorsAdded)="onMinorsAdded()">
  </app-add-minor-modal>
  ```

### Update Check-in Validation UI

- [x] **9.2.0** Update check-in button to show waiver warning
  **Completed:** Updated `cms-frontend/src/app/features/bookings/components/booking-detail/booking-detail.component.html`:
  - Added waiver warning banner that displays when minors don't have valid waivers and booking is Confirmed
  - Banner shows warning icon and message indicating waivers must be signed before check-in
  ```html
  <!-- In booking-detail.component.html -->

  <div class="check-in-section">
    <button
      pButton
      type="button"
      label="Check In"
      icon="pi pi-check"
      [disabled]="!canCheckIn || (!booking.hasMinorWithValidWaiver && booking.minorCount > 0)"
      (click)="checkIn()">
    </button>

    <div class="waiver-warning" *ngIf="!booking.hasMinorWithValidWaiver && booking.minorCount > 0">
      <i class="pi pi-exclamation-triangle"></i>
      <span>At least one minor with a signed waiver is required for check-in</span>
    </div>

    <!-- Override option for staff -->
    <div class="waiver-override" *ngIf="!booking.hasMinorWithValidWaiver && booking.minorCount > 0">
      <p-checkbox
        [(ngModel)]="waiverOverride"
        [binary]="true"
        label="Override waiver requirement">
      </p-checkbox>
    </div>
  </div>
  ```

- [x] **9.2.1** Add waiver warning styles
  **Completed:** Updated `cms-frontend/src/app/features/bookings/components/booking-detail/booking-detail.component.css`:
  - Added `.waiver-warning-banner` styles with gradient background and left border
  - Added `.minors-section` and `.add-minor-section` styles
  - Added `.btn-add-minor` styles with dashed border and hover effects
  ```scss
  // Add to booking-detail.component.scss

  .check-in-section {
    .waiver-warning {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin-top: 0.75rem;
      padding: 0.75rem;
      background-color: var(--yellow-100);
      border-radius: 4px;
      color: var(--yellow-900);
      font-size: 0.875rem;

      i {
        color: var(--yellow-600);
      }
    }

    .waiver-override {
      margin-top: 0.5rem;
    }
  }
  ```

---

## Phase 10: Testing

### Backend Unit Tests

- [x] **10.1.0** Create `BookingMinorServiceTests`
  **Completed:** Created `cms-backend/Scoopi.Tests/BookingMinorServiceTests.cs` with 22 tests:
  - GetMinorsByBookingIdAsync tests (3 tests)
  - AddMinorsAsync tests (6 tests)
  - RemoveMinorAsync tests (3 tests)
  - GetAvailableMinorWaiversAsync tests (5 tests)
  - HasMinorWithValidWaiverAsync tests (5 tests)
  - All tests pass successfully
  ```csharp
  // Scoopi.Tests/Services/BookingMinorServiceTests.cs

  public class BookingMinorServiceTests
  {
      [Fact]
      public async Task GetMinorsByBookingIdAsync_ReturnsMinors_WhenBookingHasMinors();

      [Fact]
      public async Task GetMinorsByBookingIdAsync_ReturnsEmpty_WhenNoMinors();

      [Fact]
      public async Task AddMinorsAsync_AddsMinors_WhenValidRequest();

      [Fact]
      public async Task AddMinorsAsync_ThrowsException_WhenBookingNotFound();

      [Fact]
      public async Task AddMinorsAsync_ThrowsException_WhenWaiverNotMinor();

      [Fact]
      public async Task AddMinorsAsync_SkipsDuplicates_WhenAlreadyAdded();

      [Fact]
      public async Task RemoveMinorAsync_RemovesMinor_WhenExists();

      [Fact]
      public async Task RemoveMinorAsync_ReturnsFalse_WhenNotExists();

      [Fact]
      public async Task GetAvailableMinorWaiversAsync_ReturnsWaivers_ForCustomerEmail();

      [Fact]
      public async Task GetAvailableMinorWaiversAsync_ExcludesAlreadyAdded();

      [Fact]
      public async Task GetAvailableMinorWaiversAsync_FiltersbySearch();

      [Fact]
      public async Task HasMinorWithValidWaiverAsync_ReturnsTrue_WhenHasValid();

      [Fact]
      public async Task HasMinorWithValidWaiverAsync_ReturnsFalse_WhenAllExpired();
  }
  ```

### API Integration Tests

- [x] **10.2.0** Create API integration tests
  **Completed:** Created `cms-backend/Scoopi.Tests/BookingMinorsApiTests.cs` with 11 integration tests:
  - GetMinors tests (3 tests)
  - AddMinors tests (2 tests)
  - RemoveMinor tests (2 tests)
  - GetAvailableMinors tests (2 tests)
  - ValidateMinorWaiver tests (2 tests)
  - Custom WebApplicationFactory with test data seeding
  ```csharp
  // Scoopi.Tests/Integration/BookingMinorsApiTests.cs

  public class BookingMinorsApiTests : IClassFixture<WebApplicationFactory<Program>>
  {
      [Fact]
      public async Task GetMinors_ReturnsMinors_ForValidBooking();

      [Fact]
      public async Task AddMinors_AddsSuccessfully_WithValidWaivers();

      [Fact]
      public async Task RemoveMinor_RemovesSuccessfully_WhenExists();

      [Fact]
      public async Task GetAvailableMinors_ReturnsFilteredList();
  }
  ```

### Frontend Tests

- [x] **10.3.0** Create component tests
  **Completed:** Created frontend component test files:
  - `booking-minors-list.component.spec.ts` with 18 tests covering:
    - Display tests (minors list, empty state, valid/expired waiver badges)
    - View waiver functionality
    - Remove minor functionality with confirmation
    - Add minor button
    - Date formatting
  - `add-minor-modal.component.spec.ts` with 20+ tests covering:
    - Visibility toggle
    - Load available minors
    - Search with debounce
    - Selection (toggle, multiple, expired disabled)
    - Add selected functionality
    - Close modal
    - Date formatting
    - Reset on show
  ```typescript
  // booking-minors-list.component.spec.ts
  describe('BookingMinorsListComponent', () => {
    it('should display minors list');
    it('should show "No minors added" when empty');
    it('should call viewWaiver when view button clicked');
    it('should show confirmation dialog when delete clicked');
    it('should emit minorsChanged after removal');
  });

  // add-minor-modal.component.spec.ts
  describe('AddMinorModalComponent', () => {
    it('should load available minors on show');
    it('should filter minors by search term');
    it('should allow multiple selection');
    it('should disable expired waivers');
    it('should emit minorsAdded after adding');
  });
  ```

---

## Phase 11: Manual Testing Checklist

### Minors List Display

- [x] **11.1.0** Minors list testing (Tested 2025-12-03)
  - [x] Navigate to booking detail page with minors
  - [x] Verify minors section displays in Customer Information card
  - [x] Verify each minor shows name, DOB, and waiver status badge
  - [x] Verify "Waiver Signed" shows green badge
  - [x] Verify "Waiver Pending" shows orange badge
  - [x] Verify View button works for minors with signed waivers
  - [x] Verify View button opens PDF in new tab
  - [x] Verify Delete button shows confirmation dialog
  - [x] Verify deletion works correctly

### Add Minor Modal

- [x] **11.2.0** Add minor modal testing (Tested 2025-12-03)
  - [x] Click "Add Minor" button
  - [x] Verify modal opens
  - [x] Verify search filters minors by name
  - [x] Verify only signed waivers from same guardian email are shown
  - [x] Verify already-added minors are excluded
  - [x] Verify multiple selection works correctly
  - [x] Verify selected count displays correctly
  - [x] Verify "Add Selected" adds all checked minors
  - [x] Verify Cancel closes modal without changes

### Check-in Validation

- [x] **11.3.0** Check-in validation testing (Tested 2025-12-03)
  - [x] Booking with no minors: Check-in should work as before
  - [x] Booking with minor (valid waiver): Check-in should be enabled
  - [x] Booking with minor (expired waiver): Check-in should be disabled
  - [x] Verify warning message displays when disabled
  - [x] Verify override checkbox allows check-in

---

## Phase 12: Deployment

### Database Migration

- [ ] **12.1.0** Pre-deployment
  - [ ] Create database backup
  - [ ] Review migration script
  - [ ] Test migration on staging

- [ ] **12.1.1** Deploy to staging
  - [ ] Run database migration
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Run manual testing checklist

- [ ] **12.1.2** Deploy to production
  - [ ] Create production database backup
  - [ ] Run database migration
  - [ ] Deploy backend
  - [ ] Deploy CMS frontend
  - [ ] Verify functionality

---

## Appendix: Error Messages

| Code | Message | User-Facing Text |
|------|---------|------------------|
| `BOOKING_NOT_FOUND` | Booking not found | "Booking not found" |
| `WAIVER_NOT_FOUND` | Waiver not found | "One or more waiver IDs are invalid" |
| `WAIVER_NOT_MINOR` | Waiver is not for a minor | "One or more waivers are not for minors" |
| `MINOR_ALREADY_ADDED` | Minor already added to booking | "This minor is already added to the booking" |
| `MINOR_NOT_FOUND` | Minor not found in booking | "Minor not found in this booking" |
| `NO_VALID_WAIVER` | No minor with valid waiver | "At least one minor with a signed waiver is required for check-in" |

---

## Appendix: API Endpoints Summary

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/bookings/{id}/minors` | Get all minors for a booking |
| POST | `/api/bookings/{id}/minors` | Add minor(s) to a booking |
| DELETE | `/api/bookings/{id}/minors/{waiverId}` | Remove a minor from booking |
| GET | `/api/bookings/{id}/available-minors` | Get available minors for selection |
| GET | `/api/bookings/{id}/minors/validate` | Validate booking has valid waiver |

---

**Last Review Date:** 2025-12-03
**Status:** Ready for implementation
