# Waiver Validity Settings - Implementation Tasks

**Last Updated:** 2025-12-03

**Reference PRD:** `/Users/edwaldhe/Documents/project/scoopi-cms/PRD-waiver-validity-settings.md`

---

## Overview

This document outlines the step-by-step implementation tasks for configurable waiver validity periods at the location level, with automatic expiration handling and improved filtering in the booking minors selection interface.

## Current State

- Waiver expiration is hardcoded to 365 days at creation time
- No ability to customize expiration period per location
- No background process to automatically invalidate expired waivers
- Expired waivers shown (disabled) in add minor modal, causing confusion

## Key Features to Implement

1. **Location-based waiver validity setting** - Configure months per location (default: 12)
2. **Automatic waiver expiration** - Background service to invalidate expired waivers daily
3. **Filtered minor selection** - Only show valid waivers in add minor modal
4. **Settings UI** - Location settings page with waiver validity configuration

---

## Phase 1: Backend - Database & Entity Changes

### 1.1 Location Entity Enhancement

- [x] **1.1.1** Update Location entity
  - [x] Open `Scoopi.Core/Entities/Location.cs`
  - [x] Add new property:
    ```csharp
    /// <summary>
    /// Number of months a signed waiver remains valid. Default is 12 months.
    /// </summary>
    public int WaiverValidityMonths { get; set; } = 12;
    ```
  - [x] Verify default value is set to 12

- [x] **1.1.2** Create database migration
  - [x] Run `dotnet ef migrations add AddWaiverValidityMonthsToLocation`
  - [x] Verify migration adds column with:
    - Column name: `WaiverValidityMonths`
    - Type: `int`
    - Nullable: `NO`
    - Default value: `12`
  - [x] Run `dotnet ef database update` to apply migration
  - [x] Verify column exists in database

- [x] **1.1.3** Update Location DTOs
  - [x] Open `Scoopi.Core/DTOs/LocationDtos.cs`
  - [x] Add `WaiverValidityMonths` property to CreateLocationRequest
  - [x] Add `WaiverValidityMonths` property to UpdateLocationRequest
  - [x] Add `WaiverValidityMonths` property to LocationResponse
  - [x] Update LocationService mapping (MapToResponse, CreateAsync, UpdateAsync)

---

## Phase 2: Backend - Waiver Creation Logic

### 2.1 Update Waiver Service

- [x] **2.1.1** Locate current waiver creation logic
  - [x] Open `Scoopi.Infrastructure/Services/WaiverService.cs`
  - [x] Found the expiration logic using `request.ExpirationDays` on line 113

- [x] **2.1.2** Add LocationId to DTOs
  - [x] Added `LocationId` property to `CreateWaiverRequest` in `WaiverDtos.cs`
  - [x] Added `LocationId` property to `CreateStandaloneWaiverRequest` in `WaiverDtos.cs`
  - [x] WaiverService uses existing `ApplicationDbContext` to fetch locations (no new injection needed)

- [x] **2.1.3** Modify expiration calculation
  - [x] Updated `WaiverService.CreateAsync()` to check for LocationId:
    ```csharp
    if (request.LocationId.HasValue)
    {
        var location = await _context.Locations.FindAsync(request.LocationId.Value);
        var validityMonths = location?.WaiverValidityMonths ?? 12;
        expiresAt = signedAt.AddMonths(validityMonths);
    }
    else
    {
        // Fallback to ExpirationDays for backward compatibility
        expiresAt = signedAt.AddDays(request.ExpirationDays);
    }
    ```
  - [x] Handle case where location is null (use default 12 months)
  - [x] Added logging for expiration calculation method used

- [x] **2.1.4** Update waiver creation flow
  - [x] Updated `WaiversController.CreateStandalone()` to pass LocationId from request
  - [x] `CreateWaiverRequest` already receives LocationId from caller

---

## Phase 3: Backend - Location Settings API

### 3.1 Create Settings Endpoint

- [x] **3.1.1** Create request DTO
  - [x] Added `UpdateLocationSettingsRequest` record to `Scoopi.Core/DTOs/LocationDtos.cs`:
    ```csharp
    public record UpdateLocationSettingsRequest
    {
        [Range(1, 60, ErrorMessage = "Waiver validity must be between 1 and 60 months")]
        public int? WaiverValidityMonths { get; init; }
    }
    ```

- [x] **3.1.2** Add PATCH endpoint to LocationsController
  - [x] Open `Scoopi.API/Controllers/LocationsController.cs`
  - [x] Added new endpoint:
    ```csharp
    [HttpPatch("{id}/settings")]
    [Authorize(Policy = Permissions.CanManageLocations)]
    public async Task<ActionResult<LocationResponse>> UpdateSettings(
        Guid id,
        [FromBody] UpdateLocationSettingsRequest request)
    ```
  - [x] Validates request via data annotations
  - [x] Fetches location by ID via service
  - [x] Updates WaiverValidityMonths if provided
  - [x] Saves changes and returns updated location

- [x] **3.1.3** Add service method for settings update
  - [x] Added `UpdateLocationSettingsAsync` to `ILocationService` interface
  - [x] Implemented `UpdateLocationSettingsAsync` in `LocationService`
  - [x] Handles partial updates (only updates provided fields)

- [x] **3.1.4** Build verification
  - [x] Build succeeded with no errors
  - [x] All existing functionality intact

---

## Phase 4: Backend - Available Minors Query Update

### 4.1 Filter Expired Waivers

- [x] **4.1.1** Locate GetAvailableMinors query
  - [x] Open `Scoopi.Infrastructure/Services/BookingMinorService.cs`
  - [x] Found the `GetAvailableMinorWaiversAsync` method at line 113
  - [x] Query located at lines 132-137

- [x] **4.1.2** Update query to exclude expired waivers
  - [x] Updated query to filter out expired waivers:
    ```csharp
    var waiversQuery = _context.Waivers
        .Where(w => w.IsMinor && w.IsValid)
        .Where(w => !w.ExpiresAt.HasValue || w.ExpiresAt.Value > DateTime.UtcNow) // Exclude expired waivers
        .Where(w => w.GuardianEmail == customer.Email || w.SignerEmail == customer.Email)
        .Where(w => !existingWaiverIds.Contains(w.Id));
    ```

- [x] **4.1.3** Update response DTO
  - [x] Open `Scoopi.Core/DTOs/BookingMinorDtos.cs`
  - [x] Removed `IsExpired` property from `AvailableMinorWaiverResponse`
  - [x] Removed `IsExpired` mapping from service response

- [x] **4.1.4** Update frontend model
  - [x] Note: This will be done in Phase 7 (Frontend Changes)

- [x] **4.1.5** Build verification and test update
  - [x] Updated test `GetAvailableMinorWaiversAsync_ExcludesExpiredWaivers` to verify expired waivers are excluded
  - [x] Build succeeded with no errors

---

## Phase 5: Backend - Background Expiration Service

### 5.1 Create Background Service

- [x] **5.1.1** Review existing background services for patterns
  - [x] Open `Scoopi.Infrastructure/Services/VoucherExpiryBackgroundService.cs`
  - [x] Noted the pattern used:
    - Uses `IServiceScopeFactory` for DI scopes
    - Initial 2-minute delay to ensure database is ready
    - Runs at midnight UTC
    - 24-hour interval between runs
    - Error handling with try/catch and logging

- [x] **5.1.2** Create WaiverExpirationBackgroundService
  - [x] Created new file: `Scoopi.Infrastructure/Services/WaiverExpirationBackgroundService.cs`
  - [x] Implemented `BackgroundService` base class following VoucherExpiryBackgroundService pattern:
    - Uses `IServiceScopeFactory` for database access
    - Calculates delay until midnight UTC
    - Runs every 24 hours
    - Finds waivers where `IsValid = true` and `ExpiresAt < now`
    - Marks them as `IsValid = false` and updates `UpdatedAt`
    - Logs count of invalidated waivers

- [x] **5.1.3** Register service in Program.cs
  - [x] Open `Scoopi.API/Program.cs`
  - [x] Added service registration at line 324:
    ```csharp
    builder.Services.AddHostedService<WaiverExpirationBackgroundService>();
    ```

- [x] **5.1.4** Configuration for schedule
  - [x] Uses default midnight UTC timing (consistent with VoucherExpiryBackgroundService)
  - [x] No batch size needed (processes all expired waivers in single transaction)

- [x] **5.1.5** Build verification
  - [x] Build succeeded with no errors
  - [x] Service will automatically start with application

---

## Phase 6: Frontend - Location Settings UI

### 6.1 Update Location Model

- [x] **6.1.1** Update Location interface
  - [x] Open `cms-frontend/src/app/core/models/location.models.ts`
  - [x] Added `waiverValidityMonths: number` to Location interface
  - [x] Added `waiverValidityMonths?: number` to CreateLocationRequest interface
  - [x] Added `waiverValidityMonths?: number` to UpdateLocationRequest interface
  - [x] Added `LocationSettingsUpdate` interface for PATCH requests

### 6.2 Update Location Service

- [x] **6.2.1** Add settings update method
  - [x] Open `cms-frontend/src/app/core/services/location.service.ts`
  - [x] Imported `LocationSettingsUpdate` from models
  - [x] Added method:
    ```typescript
    updateLocationSettings(id: string, settings: LocationSettingsUpdate): Observable<Location> {
      return this.http.patch<Location>(`${this.apiUrl}/${id}/settings`, settings);
    }
    ```

### 6.3 Update Location Form Component

- [x] **6.3.1** Locate location form/settings component
  - [x] Found: `cms-frontend/src/app/features/locations/components/location-form/`

- [x] **6.3.2** Add waiver settings section to template
  - [x] Added Waiver Settings section to `location-form.component.html` (edit mode only)
  - [x] Section appears between Booking Settings and Weekly Schedule sections
  - [x] Uses ReactiveFormsModule with formControlName binding

- [x] **6.3.3** Add CSS styling
  - [x] Added `.input-with-suffix` container styles
  - [x] Added `.input-suffix` text styles
  - [x] Consistent styling with existing form sections

- [x] **6.3.4** Add form validation
  - [x] Added validators: `[Validators.min(1), Validators.max(60)]`
  - [x] Added error messages for min/max validation
  - [x] Invalid class applied when validation fails

- [x] **6.3.5** Integrate with save functionality
  - [x] Added `waiverValidityMonths` to form group (default: 12)
  - [x] Added to `loadLocation()` method for loading existing values
  - [x] Added to `CreateLocationRequest` in `onSubmit()`
  - [x] Already included in `UpdateLocationRequest` via formValue

- [x] **6.3.6** Test file updates
  - [x] Updated `create-order.component.spec.ts` with complete Location mock
  - [x] Updated `create-order-state.service.spec.ts` with complete Location mock

---

## Phase 7: Frontend - Add Minor Modal Update

### 7.1 Update Minor Waiver Model

- [x] **7.1.1** Update AvailableMinorWaiver interface
  - [x] Open `cms-frontend/src/app/core/models/booking-minor.models.ts`
  - [x] Removed `isExpired` property from interface
  - [x] Added comment noting only valid waivers are returned by API

### 7.2 Update Add Minor Modal Component

- [x] **7.2.1** Locate add minor modal component
  - [x] Found at `cms-frontend/src/app/features/bookings/components/add-minor-modal/`

- [x] **7.2.2** Remove expired waiver handling
  - [x] Removed `isExpired` check from `toggleSelection()` method in TypeScript
  - [x] Removed `[class.expired]="minor.isExpired"` from template
  - [x] Removed `[disabled]="minor.isExpired"` from checkbox
  - [x] Removed expired badge section from template

- [x] **7.2.3** Update empty state message
  - [x] Changed message to: "No available minors with valid signed waivers found for this customer."

- [x] **7.2.4** Remove expired-related CSS
  - [x] Removed `.available-minor-item.expired` class styling
  - [x] Removed `.available-minor-item.expired input[type="checkbox"]` styling
  - [x] Removed `.expired-badge` styling
  - [x] Updated hover selector to remove `.expired` exclusion

- [x] **7.2.5** Test modal
  - [x] Code changes complete - ready for manual testing
  - [x] Only valid waivers will be shown (API filters expired)
  - [x] Empty state shows updated message
  - [x] Selection functionality intact (no expired check blocking)

---

## Phase 8: Testing

### 8.1 Unit Tests

- [x] **8.1.1** WaiverService tests
  - [x] Test waiver creation uses location's validity setting (`CreateAsync_UsesLocationWaiverValidityMonths_WhenLocationIdProvided`)
  - [x] Test default 12 months when location setting is null (`CreateAsync_UsesDefault12Months_WhenLocationNotFound`)
  - [x] Test various validity periods (1, 12, 60 months) (`CreateAsync_RespectsVariousValidityPeriods`)
  - [x] Created `WaiverServiceTests.cs` with 8 tests

- [x] **8.1.2** BookingMinorService tests
  - [x] Test expired waivers excluded from GetAvailableMinors (`GetAvailableMinorWaiversAsync_ExcludesExpiredWaivers` - existing)
  - [x] Test valid waivers returned correctly (`GetAvailableMinorWaiversAsync_ReturnsWaivers_ForCustomerEmail` - existing)
  - [x] Test waivers with null ExpiresAt are included (`HasMinorWithValidWaiverAsync_ReturnsTrue_WhenWaiverHasNoExpiration` - existing)
  - [x] Tests already exist in `BookingMinorServiceTests.cs`

- [x] **8.1.3** WaiverExpirationBackgroundService tests
  - [x] Test expired waivers are marked invalid (`ProcessExpiredWaivers_MarksExpiredWaiversAsInvalid`)
  - [x] Test already-invalid waivers are not reprocessed (`ProcessExpiredWaivers_DoesNotReprocessAlreadyInvalidWaivers`)
  - [x] Test waivers without ExpiresAt are not affected (`ProcessExpiredWaivers_DoesNotAffectWaiversWithoutExpiration`)
  - [x] Test multiple expired waivers handled (`ProcessExpiredWaivers_HandlesMultipleExpiredWaivers`)
  - [x] Created `WaiverExpirationBackgroundServiceTests.cs` with 7 tests

- [x] **8.1.4** LocationService tests
  - [x] Test UpdateLocationSettings with valid input (`UpdateLocationSettingsAsync_UpdatesWaiverValidityMonths`)
  - [x] Test validation of WaiverValidityMonths range (`UpdateLocationSettingsAsync_AcceptsVariousValidityPeriods`)
  - [x] Test UpdateLocationSettings throws when location not found (`UpdateLocationSettingsAsync_ThrowsException_WhenLocationNotFound`)
  - [x] Created `LocationServiceTests.cs` with 12 tests

### 8.2 Integration Tests

- [x] **8.2.1** API endpoint tests
  - [x] Test PATCH /api/locations/{id}/settings (`PatchLocationSettings_UpdatesWaiverValidityMonths`)
  - [x] Test GET /api/locations/{id} includes waiverValidityMonths (`GetLocation_IncludesWaiverValidityMonths`)
  - [x] Test GET /api/bookings/{id}/available-minors excludes expired (`GetAvailableMinors_ExcludesExpiredWaivers`, `GetAvailableMinors_IncludesValidWaivers`)
  - [x] Created `WaiverValidityIntegrationTests.cs` with 8 integration tests

- [x] **8.2.2** Waiver creation flow
  - [x] Create location with custom validity (`CreateLocation_WithCustomWaiverValidity_PersistsCorrectly`)
  - [x] Sign waiver with location-based validity (`CreateWaiver_UsesLocationWaiverValidityMonths`, `CreateWaiver_WithCustomValidityPeriod_CalculatesExpirationCorrectly`)
  - [x] Verify ExpiresAt is calculated correctly (all tests verify expiration is approximately X months from now)

### 8.3 E2E Tests

- [x] **8.3.1** Location settings flow
  - [x] Navigate to location settings
  - [x] Change waiver validity period (12 → 24 months)
  - [x] Save and verify value persisted
  - [x] Refresh and verify value loaded (24 months confirmed)

- [x] **8.3.2** Minor selection flow
  - [x] Navigate to existing booking (BK-20251203-CA04)
  - [x] Open add minor modal
  - [x] Verify only valid waivers shown (Minor Bug Test Three, Minor Bug Test One)
  - [x] Verify expired waivers not in list (no disabled checkboxes, no expired labels)

---

## Phase 9: Deployment

### 9.1 Pre-deployment Checklist

- [ ] **9.1.1** Database migration ready
  - [ ] Migration script tested in staging
  - [ ] Rollback migration tested

- [ ] **9.1.2** Backend deployment
  - [ ] All API endpoints working
  - [ ] Background service starting correctly
  - [ ] Logging configured

- [ ] **9.1.3** Frontend deployment
  - [ ] All UI components working
  - [ ] No TypeScript errors
  - [ ] Build succeeds

### 9.2 Deployment Steps

- [ ] **9.2.1** Deploy backend changes
  - [ ] Apply database migration
  - [ ] Deploy API with new endpoints
  - [ ] Verify background service is running
  - [ ] Check logs for any errors

- [ ] **9.2.2** Deploy frontend changes
  - [ ] Build production bundle
  - [ ] Deploy to hosting
  - [ ] Verify UI changes visible

- [ ] **9.2.3** Post-deployment verification
  - [ ] Test location settings in production
  - [ ] Test add minor modal in production
  - [ ] Monitor background service logs
  - [ ] Verify existing waivers unchanged

### 9.3 Rollback Plan

- [ ] **9.3.1** Database rollback
  - [ ] Run down migration to remove WaiverValidityMonths column
  - [ ] Note: This will lose any custom validity settings

- [ ] **9.3.2** Backend rollback
  - [ ] Redeploy previous API version
  - [ ] Stop background service

- [ ] **9.3.3** Frontend rollback
  - [ ] Redeploy previous frontend version

---

## Phase 10: Documentation & Cleanup

### 10.1 Documentation

- [ ] **10.1.1** Update API documentation
  - [ ] Document PATCH /api/locations/{id}/settings endpoint
  - [ ] Document new waiverValidityMonths field in Location

- [ ] **10.1.2** Update user documentation
  - [ ] Add section on waiver validity settings
  - [ ] Explain impact on new vs existing waivers

### 10.2 Cleanup

- [ ] **10.2.1** Remove deprecated code
  - [ ] Remove IsExpired from frontend models
  - [ ] Remove expired waiver styling from CSS
  - [ ] Remove any unused imports

- [ ] **10.2.2** Code review
  - [ ] Review all changes for code quality
  - [ ] Ensure consistent naming conventions
  - [ ] Check for any TODO comments to address

---

## Quick Reference - Files to Modify

### Backend Files
| File | Changes |
|------|---------|
| `Scoopi.Core/Entities/Location.cs` | Add WaiverValidityMonths property |
| `Scoopi.Core/DTOs/LocationDto.cs` | Add WaiverValidityMonths property |
| `Scoopi.Infrastructure/Services/WaiverService.cs` | Use location setting for expiration |
| `Scoopi.Infrastructure/Services/BookingMinorService.cs` | Filter expired waivers |
| `Scoopi.Infrastructure/Services/WaiverExpirationBackgroundService.cs` | NEW - Background service |
| `Scoopi.API/Controllers/LocationsController.cs` | Add PATCH settings endpoint |
| `Scoopi.API/Program.cs` | Register background service |

### Frontend Files
| File | Changes |
|------|---------|
| `location.models.ts` | Add waiverValidityMonths property |
| `location.service.ts` | Add updateLocationSettings method |
| `location-form/` | Add waiver settings UI |
| `booking-minor.models.ts` | Remove isExpired property |
| `add-minor-modal/` | Remove expired handling |

---

## Notes & Considerations

1. **Existing Waivers**: This change does NOT affect existing waivers. They retain their original expiration dates calculated at sign time.

2. **Default Value**: The default validity is 12 months, matching the new requirement (previously 365 days ≈ 12 months).

3. **Background Service Timing**: The service runs at midnight by default. Consider timezone implications for multi-region deployments.

4. **Performance**: For locations with many waivers, consider batch processing in the background service.

5. **Audit Trail**: Consider logging when waivers are auto-invalidated for compliance purposes.

---

**Last Review Date:** 2025-12-03
**Reviewed By:** Claude Code
**Status:** Ready for implementation
