# Phase 4: Optimization & Scale

**Last Updated:** 2025-12-14

**Reference PRD:** `/Users/edwaldhe/Documents/project/gymsales/PRD.md` - Section 10, Phase 4

---

## Overview

Phase 4 focuses on scaling the system to support 50+ locations, integrating with GymMaster for member sync, implementing performance optimizations, advanced analytics, and AI-powered features. This phase also includes native mobile app development.

**Target:** 50+ Locations
**Duration:** Ongoing

---

## 1. Backend - GymMaster Integration

### 1.1 GymMaster API Setup

- [ ] **1.1.1** Obtain GymMaster API access
  - [ ] Register as GymMaster partner
  - [ ] Obtain API credentials
  - [ ] Review API documentation

- [ ] **1.1.2** Create GymMaster configuration
  - [ ] Store API credentials per club
  - [ ] Configure webhook endpoints
  - [ ] Set up sync schedules

### 1.2 GymMaster Service

- [ ] **1.2.1** Create IGymMasterService interface
  ```csharp
  public interface IGymMasterService
  {
      Task<GymMasterMember?> GetMemberAsync(string gymMasterId);
      Task<bool> SyncMemberStatusAsync(Guid leadId);
      Task<bool> ExportLeadAsync(Guid leadId);
      Task ProcessWebhookAsync(GymMasterWebhookPayload payload);
  }
  ```

- [ ] **1.2.2** Implement GymMasterService
  - [ ] Authenticate with GymMaster API
  - [ ] Fetch member information
  - [ ] Check member status
  - [ ] Export lead to GymMaster

### 1.3 Member Sync

- [ ] **1.3.1** Implement member sync logic
  - [ ] When member created in GymMaster, update lead status to "Won"
  - [ ] Sync GymMaster member ID to lead
  - [ ] Track commission data (future)

- [ ] **1.3.2** Create GymMaster webhook handler
  - [ ] POST `/api/v1/webhooks/gymmaster` - Handle webhooks
  - [ ] Process member.created event
  - [ ] Process member.updated event

- [ ] **1.3.3** Implement background sync job
  - [ ] Periodic sync for reconciliation
  - [ ] Handle missed webhooks
  - [ ] Log sync results

### 1.4 Export to GymMaster

- [ ] **1.4.1** Implement lead export
  - [ ] Map lead fields to GymMaster fields
  - [ ] Handle validation errors
  - [ ] Update lead with GymMaster ID on success

- [ ] **1.4.2** Create export endpoint
  - [ ] POST `/api/v1/leads/{id}/export-to-gymmaster` - Export lead

### 1.5 Unit Tests - GymMaster

- [ ] **1.5.1** GymMasterService tests
  - [ ] Test GetMemberAsync retrieves member
  - [ ] Test SyncMemberStatusAsync updates lead
  - [ ] Test ExportLeadAsync exports correctly
  - [ ] Test webhook processing

### 1.6 Integration Tests - GymMaster

- [ ] **1.6.1** GymMaster API tests
  - [ ] Test webhook endpoint processes events
  - [ ] Test export endpoint works
  - [ ] Test member sync updates lead status

---

## 2. Backend - Performance Optimizations

### 2.1 Database Optimizations

- [ ] **2.1.1** Add database indexes
  - [ ] Index on Lead.ClubId
  - [ ] Index on Lead.StatusId
  - [ ] Index on Lead.AssignedUserId
  - [ ] Index on CommunicationLog.LeadId
  - [ ] Index on Appointment.StartTime
  - [ ] Composite indexes for common queries

- [ ] **2.1.2** Implement query optimization
  - [ ] Use projections for list queries
  - [ ] Implement pagination with keyset
  - [ ] Add query hints where beneficial

- [ ] **2.1.3** Review and optimize N+1 queries
  - [ ] Use Include() for eager loading
  - [ ] Use Split queries for large includes
  - [ ] Profile queries with EF logging

### 2.2 Caching Implementation

- [ ] **2.2.1** Set up Redis caching
  - [ ] Configure Redis connection
  - [ ] Create cache service abstraction
  - [ ] Define cache key strategies

- [ ] **2.2.2** Implement caching for frequently accessed data
  - [ ] Cache user permissions (5 min)
  - [ ] Cache club settings (15 min)
  - [ ] Cache lookup tables (1 hour)
  - [ ] Cache dashboard metrics (5 min)

- [ ] **2.2.3** Implement cache invalidation
  - [ ] Invalidate on data changes
  - [ ] Implement cache tags for group invalidation
  - [ ] Add cache-aside pattern

### 2.3 API Response Optimization

- [ ] **2.3.1** Implement response compression
  - [ ] Enable gzip compression
  - [ ] Configure compression levels

- [ ] **2.3.2** Implement pagination improvements
  - [ ] Cursor-based pagination for large datasets
  - [ ] Total count caching

- [ ] **2.3.3** Add ETags for conditional requests
  - [ ] Implement ETag generation
  - [ ] Handle If-None-Match headers

### 2.4 Background Job Optimization

- [ ] **2.4.1** Implement job queuing
  - [ ] Set up Hangfire or similar
  - [ ] Move heavy operations to background
  - [ ] Implement job monitoring

- [ ] **2.4.2** Optimize existing jobs
  - [ ] Batch processing for bulk operations
  - [ ] Retry policies with exponential backoff
  - [ ] Dead letter queue for failed jobs

### 2.5 Unit Tests - Performance

- [ ] **2.5.1** Cache service tests
  - [ ] Test cache get/set
  - [ ] Test cache invalidation
  - [ ] Test cache expiration

### 2.6 Integration Tests - Performance

- [ ] **2.6.1** Performance benchmarks
  - [ ] Benchmark API response times
  - [ ] Benchmark with 10,000 leads
  - [ ] Benchmark with 100 concurrent users

---

## 3. Backend - Advanced Analytics

### 3.1 Analytics Data Warehouse

- [ ] **3.1.1** Design analytics schema
  - [ ] Lead funnel metrics
  - [ ] Communication metrics
  - [ ] Conversion metrics
  - [ ] Time-series data

- [ ] **3.1.2** Implement ETL process
  - [ ] Extract data from operational database
  - [ ] Transform for analytics queries
  - [ ] Load into analytics store

### 3.2 Analytics Service

- [ ] **3.2.1** Create IAnalyticsService interface
  ```csharp
  public interface IAnalyticsService
  {
      Task<LeadFunnelMetrics> GetLeadFunnelAsync(AnalyticsFilter filter);
      Task<ConversionTrends> GetConversionTrendsAsync(AnalyticsFilter filter);
      Task<StaffPerformanceMetrics> GetStaffPerformanceAsync(AnalyticsFilter filter);
      Task<CommunicationMetrics> GetCommunicationMetricsAsync(AnalyticsFilter filter);
  }
  ```

- [ ] **3.2.2** Implement analytics calculations
  - [ ] Lead funnel analysis
  - [ ] Conversion rate trends
  - [ ] Staff performance comparison
  - [ ] Communication effectiveness

### 3.3 Analytics Endpoints

- [ ] **3.3.1** Create AnalyticsController
  - [ ] GET `/api/v1/analytics/funnel` - Lead funnel metrics
  - [ ] GET `/api/v1/analytics/trends` - Conversion trends
  - [ ] GET `/api/v1/analytics/staff-performance` - Staff comparison
  - [ ] GET `/api/v1/analytics/communications` - Communication metrics

### 3.4 Predictive Analytics

- [ ] **3.4.1** Implement lead scoring model
  - [ ] Define scoring factors
  - [ ] Calculate engagement score
  - [ ] Predict conversion likelihood

- [ ] **3.4.2** Create lead score endpoint
  - [ ] GET `/api/v1/leads/{id}/score` - Get lead score

### 3.5 Unit Tests - Analytics

- [ ] **3.5.1** Analytics service tests
  - [ ] Test GetLeadFunnelAsync calculates correctly
  - [ ] Test GetConversionTrendsAsync returns trends
  - [ ] Test lead scoring algorithm

### 3.6 Integration Tests - Analytics

- [ ] **3.6.1** Analytics API tests
  - [ ] Test analytics endpoints return data
  - [ ] Test filtering works correctly
  - [ ] Test date range calculations

---

## 4. Backend - AI-Powered Features

### 4.1 AI Call Summaries (Aircall)

- [ ] **4.1.1** Integrate Aircall AI summaries
  - [ ] Extract AI summary from Aircall webhooks
  - [ ] Store in CommunicationLog.AISummary
  - [ ] Display in timeline

### 4.2 Next-Best-Action Recommendations

- [ ] **4.2.1** Create recommendation engine
  - [ ] Analyze lead history
  - [ ] Determine optimal next action
  - [ ] Consider lead status, engagement, time

- [ ] **4.2.2** Create IRecommendationService
  ```csharp
  public interface IRecommendationService
  {
      Task<NextAction> GetNextBestActionAsync(Guid leadId);
      Task<IEnumerable<NextAction>> GetPrioritizedActionsAsync(Guid userId);
  }
  ```

- [ ] **4.2.3** Add recommendation endpoint
  - [ ] GET `/api/v1/leads/{id}/recommended-action` - Get next action
  - [ ] GET `/api/v1/users/{id}/action-queue` - Get prioritized queue

### 4.3 Smart Lead Assignment

- [ ] **4.3.1** Enhance routing with ML
  - [ ] Analyze historical conversion data
  - [ ] Match leads to best-performing staff
  - [ ] Consider staff specializations

### 4.4 Unit Tests - AI Features

- [ ] **4.4.1** Recommendation tests
  - [ ] Test action recommendations logic
  - [ ] Test prioritization algorithm

### 4.5 Integration Tests - AI Features

- [ ] **4.5.1** AI endpoint tests
  - [ ] Test recommendation endpoint
  - [ ] Test action queue endpoint

---

## 5. Backend - External Calendar Integration

### 5.1 Google Calendar Integration

- [ ] **5.1.1** Set up Google OAuth
  - [ ] Create Google Cloud project
  - [ ] Configure OAuth consent screen
  - [ ] Obtain credentials

- [ ] **5.1.2** Implement Google Calendar service
  - [ ] OAuth flow implementation
  - [ ] Sync appointments to Google
  - [ ] Sync Google events to GymSales
  - [ ] Handle conflict detection

### 5.2 Microsoft Outlook Integration

- [ ] **5.2.1** Set up Microsoft OAuth
  - [ ] Register Azure AD application
  - [ ] Configure permissions
  - [ ] Obtain credentials

- [ ] **5.2.2** Implement Outlook Calendar service
  - [ ] OAuth flow implementation
  - [ ] Sync appointments to Outlook
  - [ ] Sync Outlook events to GymSales
  - [ ] Handle conflict detection

### 5.3 Calendar Sync Service

- [ ] **5.3.1** Create IExternalCalendarService
  ```csharp
  public interface IExternalCalendarService
  {
      Task<CalendarConnection> ConnectAsync(CalendarProvider provider, string authCode);
      Task DisconnectAsync(Guid connectionId);
      Task SyncAppointmentAsync(Guid appointmentId);
      Task ProcessExternalEventAsync(ExternalCalendarEvent event);
  }
  ```

- [ ] **5.3.2** Implement two-way sync
  - [ ] Push GymSales appointments to external
  - [ ] Pull external events for availability blocking
  - [ ] Handle updates and deletions

- [ ] **5.3.3** Create calendar connection endpoints
  - [ ] GET `/api/v1/users/{id}/calendar-connections` - List connections
  - [ ] POST `/api/v1/users/{id}/calendar-connections/google` - Connect Google
  - [ ] POST `/api/v1/users/{id}/calendar-connections/outlook` - Connect Outlook
  - [ ] DELETE `/api/v1/users/{id}/calendar-connections/{id}` - Disconnect

### 5.4 Unit Tests - Calendar Sync

- [ ] **5.4.1** Calendar sync tests
  - [ ] Test OAuth flow
  - [ ] Test appointment push
  - [ ] Test event pull
  - [ ] Test conflict detection

### 5.5 Integration Tests - Calendar Sync

- [ ] **5.5.1** Calendar API tests
  - [ ] Test connection endpoints
  - [ ] Test sync triggers

---

## 6. Backend - Horizontal Scaling

### 6.1 Database Scaling

- [ ] **6.1.1** Implement read replicas
  - [ ] Configure PostgreSQL read replicas
  - [ ] Route read queries to replicas
  - [ ] Handle replication lag

- [ ] **6.1.2** Consider database sharding strategy
  - [ ] Shard by organization
  - [ ] Document sharding approach

### 6.2 Application Scaling

- [ ] **6.2.1** Ensure stateless API design
  - [ ] Move session state to Redis
  - [ ] Use distributed caching
  - [ ] Handle sticky sessions if needed

- [ ] **6.2.2** Configure auto-scaling
  - [ ] Set up ECS auto-scaling
  - [ ] Define scaling policies
  - [ ] Configure health checks

### 6.3 Load Testing

- [ ] **6.3.1** Create load test suite
  - [ ] Test with 1,000 concurrent users
  - [ ] Test with 10,000 concurrent users
  - [ ] Test sustained load over time

- [ ] **6.3.2** Identify and resolve bottlenecks
  - [ ] Profile under load
  - [ ] Optimize hot paths
  - [ ] Document capacity limits

### 6.4 Integration Tests - Scaling

- [ ] **6.4.1** Multi-instance tests
  - [ ] Test with multiple API instances
  - [ ] Test SignalR with Redis backplane
  - [ ] Test cache consistency

---

## 7. Frontend - Performance Optimizations

### 7.1 Bundle Optimization

- [ ] **7.1.1** Analyze bundle size
  - [ ] Run `ng build --stats-json`
  - [ ] Analyze with webpack-bundle-analyzer
  - [ ] Identify large dependencies

- [ ] **7.1.2** Implement code splitting
  - [ ] Lazy load feature modules
  - [ ] Lazy load heavy components
  - [ ] Use dynamic imports

- [ ] **7.1.3** Optimize dependencies
  - [ ] Tree shake unused code
  - [ ] Use lighter alternatives
  - [ ] Remove duplicate dependencies

### 7.2 Runtime Performance

- [ ] **7.2.1** Implement virtual scrolling
  - [ ] Use CDK virtual scroll for lead list
  - [ ] Use virtual scroll for timeline
  - [ ] Use virtual scroll for dropdowns

- [ ] **7.2.2** Optimize change detection
  - [ ] Use OnPush change detection
  - [ ] Use trackBy for ngFor
  - [ ] Avoid unnecessary re-renders

- [ ] **7.2.3** Implement service worker
  - [ ] Cache static assets
  - [ ] Cache API responses selectively
  - [ ] Handle offline mode

### 7.3 Image Optimization

- [ ] **7.3.1** Implement image optimization
  - [ ] Use responsive images
  - [ ] Use lazy loading for images
  - [ ] Use modern formats (WebP)

### 7.4 Unit Tests - Performance

- [ ] **7.4.1** Performance regression tests
  - [ ] Test component render times
  - [ ] Test list scrolling performance

---

## 8. Frontend - Advanced Analytics Dashboard

### 8.1 Analytics Service

- [ ] **8.1.1** Create AnalyticsService
  - [ ] getFunnelMetrics()
  - [ ] getConversionTrends()
  - [ ] getStaffPerformance()
  - [ ] getCommunicationMetrics()

### 8.2 Analytics Dashboard Page

- [ ] **8.2.1** Create AnalyticsDashboardComponent
  - [ ] Lead funnel visualization
  - [ ] Conversion trend charts
  - [ ] Staff comparison charts
  - [ ] Communication effectiveness

- [ ] **8.2.2** Implement chart components
  - [ ] Funnel chart component
  - [ ] Line chart for trends
  - [ ] Bar chart for comparisons
  - [ ] Pie chart for breakdowns

- [ ] **8.2.3** Add filtering and date range selection
  - [ ] Date range picker
  - [ ] Club filter
  - [ ] Staff filter
  - [ ] Source filter

### 8.3 Lead Scoring UI

- [ ] **8.3.1** Display lead scores
  - [ ] Add score badge to lead list
  - [ ] Add score section to lead profile
  - [ ] Show score breakdown
  - [ ] Show conversion probability

### 8.4 Unit Tests - Analytics Frontend

- [ ] **8.4.1** Analytics component tests
  - [ ] Test chart rendering
  - [ ] Test filtering
  - [ ] Test data loading

---

## 9. Frontend - GymMaster Integration UI

### 9.1 GymMaster Connection Settings

- [ ] **9.1.1** Create GymMasterSettingsComponent
  - [ ] Connection status display
  - [ ] API key configuration
  - [ ] Sync status and logs

### 9.2 Lead Export UI

- [ ] **9.2.1** Add export button to lead profile
  - [ ] "Export to GymMaster" button
  - [ ] Progress indicator
  - [ ] Success/error messages
  - [ ] Display GymMaster ID after export

- [ ] **9.2.2** Show GymMaster member status
  - [ ] Display membership status
  - [ ] Show last sync date

### 9.3 Unit Tests - GymMaster Frontend

- [ ] **9.3.1** GymMaster component tests
  - [ ] Test settings component
  - [ ] Test export functionality

---

## 10. Frontend - Calendar Integration UI

### 10.1 Calendar Connection UI

- [ ] **10.1.1** Create CalendarConnectionsComponent
  - [ ] List connected calendars
  - [ ] Add connection buttons (Google, Outlook)
  - [ ] Disconnect button
  - [ ] Sync status display

- [ ] **10.1.2** Implement OAuth flows
  - [ ] Google OAuth popup
  - [ ] Outlook OAuth popup
  - [ ] Handle success/failure callbacks

### 10.2 Calendar Availability Display

- [ ] **10.2.1** Show external events on calendar
  - [ ] Display external events (blocked time)
  - [ ] Different styling for external events
  - [ ] Conflict indicators

### 10.3 Unit Tests - Calendar UI

- [ ] **10.3.1** Calendar connection tests
  - [ ] Test OAuth flow initiation
  - [ ] Test connection status display

---

## 11. Mobile App - Native iOS/Android

### 11.1 Mobile Architecture

- [ ] **11.1.1** Choose mobile framework
  - [ ] Evaluate React Native vs Flutter vs Native
  - [ ] Document decision
  - [ ] Set up project structure

- [ ] **11.1.2** Set up mobile development environment
  - [ ] Configure iOS development
  - [ ] Configure Android development
  - [ ] Set up CI/CD for mobile

### 11.2 Core Mobile Features

- [ ] **11.2.1** Implement authentication
  - [ ] Login screen
  - [ ] Biometric authentication
  - [ ] Token storage (Keychain/Keystore)
  - [ ] Session management

- [ ] **11.2.2** Implement lead management
  - [ ] Lead list view
  - [ ] Lead detail view
  - [ ] Create/edit lead
  - [ ] Add notes

- [ ] **11.2.3** Implement communication
  - [ ] Click-to-call integration
  - [ ] SMS compose
  - [ ] Email compose
  - [ ] Timeline view

- [ ] **11.2.4** Implement calendar
  - [ ] View appointments
  - [ ] Create appointments
  - [ ] Sync with device calendar

- [ ] **11.2.5** Implement notifications
  - [ ] Push notifications setup
  - [ ] Task reminders
  - [ ] Appointment reminders
  - [ ] New lead alerts

### 11.3 Mobile-Specific Features

- [ ] **11.3.1** Offline support
  - [ ] Local data storage
  - [ ] Queue actions when offline
  - [ ] Sync when online

- [ ] **11.3.2** Device features
  - [ ] Camera for profile photos
  - [ ] Phone dialer integration
  - [ ] SMS app integration
  - [ ] Location for check-in

### 11.4 Mobile Testing

- [ ] **11.4.1** Unit tests
  - [ ] Test business logic
  - [ ] Test state management
  - [ ] Test API calls

- [ ] **11.4.2** Integration tests
  - [ ] Test screen flows
  - [ ] Test offline sync
  - [ ] Test push notifications

- [ ] **11.4.3** Device testing
  - [ ] Test on iOS devices
  - [ ] Test on Android devices
  - [ ] Test different screen sizes

---

## 12. E2E Tests - Phase 4

### 12.1 GymMaster Integration E2E Tests

- [ ] **12.1.1** Configure GymMaster integration
  - [ ] Navigate to settings
  - [ ] Enter GymMaster credentials
  - [ ] Save configuration
  - [ ] Verify connection

- [ ] **12.1.2** Export lead to GymMaster
  - [ ] Navigate to lead profile
  - [ ] Click export to GymMaster
  - [ ] Verify GymMaster ID assigned
  - [ ] Verify in GymMaster (manual check)

- [ ] **12.1.3** Verify member sync
  - [ ] Create member in GymMaster
  - [ ] Verify lead status updated to Won
  - [ ] Verify GymMaster ID synced

### 12.2 Advanced Analytics E2E Tests

- [ ] **12.2.1** View analytics dashboard
  - [ ] Navigate to analytics
  - [ ] Verify funnel chart displays
  - [ ] Verify trends chart displays
  - [ ] Verify staff comparison displays

- [ ] **12.2.2** Filter analytics
  - [ ] Select date range
  - [ ] Filter by club
  - [ ] Filter by staff
  - [ ] Verify data updates

- [ ] **12.2.3** View lead scores
  - [ ] Navigate to lead profile
  - [ ] Verify score displayed
  - [ ] Verify score breakdown shown

### 12.3 Calendar Integration E2E Tests

- [ ] **12.3.1** Connect Google Calendar
  - [ ] Navigate to settings
  - [ ] Click connect Google
  - [ ] Complete OAuth flow
  - [ ] Verify connection shown

- [ ] **12.3.2** Verify calendar sync
  - [ ] Create appointment in GymSales
  - [ ] Verify appears in Google Calendar
  - [ ] Create event in Google
  - [ ] Verify blocks availability in GymSales

- [ ] **12.3.3** Disconnect calendar
  - [ ] Click disconnect
  - [ ] Confirm disconnection
  - [ ] Verify removed from list

### 12.4 Performance E2E Tests

- [ ] **12.4.1** Large data volume testing
  - [ ] Test with 10,000 leads
  - [ ] Verify list loads quickly
  - [ ] Verify search is fast
  - [ ] Verify filters are fast

- [ ] **12.4.2** Concurrent user testing
  - [ ] Test with multiple users
  - [ ] Test real-time updates
  - [ ] Test no data conflicts

### 12.5 Mobile App E2E Tests

- [ ] **12.5.1** Mobile login
  - [ ] Launch app
  - [ ] Enter credentials
  - [ ] Verify login succeeds
  - [ ] Verify can access leads

- [ ] **12.5.2** Mobile lead management
  - [ ] View lead list
  - [ ] View lead detail
  - [ ] Create note
  - [ ] Verify sync to web

- [ ] **12.5.3** Mobile call/SMS
  - [ ] Click to call
  - [ ] Verify phone app opens
  - [ ] Send SMS
  - [ ] Verify SMS app opens

- [ ] **12.5.4** Mobile offline
  - [ ] Disable network
  - [ ] Create note
  - [ ] Re-enable network
  - [ ] Verify note synced

---

## Quick Reference - Files to Create/Modify

### Backend Files
| File | Description |
|------|-------------|
| `GymSales.Infrastructure/Services/GymMasterService.cs` | GymMaster integration |
| `GymSales.Infrastructure/Services/AnalyticsService.cs` | Advanced analytics |
| `GymSales.Infrastructure/Services/RecommendationService.cs` | AI recommendations |
| `GymSales.Infrastructure/Services/ExternalCalendarService.cs` | Calendar sync |
| `GymSales.Infrastructure/Services/CacheService.cs` | Redis caching |
| `GymSales.API/Controllers/AnalyticsController.cs` | Analytics API |
| `GymSales.API/Controllers/CalendarConnectionsController.cs` | Calendar connections |

### Frontend Files
| File | Description |
|------|-------------|
| `src/app/pages/analytics/*` | Analytics dashboard |
| `src/app/pages/settings/gymmaster/*` | GymMaster settings |
| `src/app/pages/settings/calendar-connections/*` | Calendar connections |
| `src/app/core/services/analytics.service.ts` | Analytics service |

### Mobile Files
| File | Description |
|------|-------------|
| `mobile/src/screens/Login.tsx` | Login screen |
| `mobile/src/screens/LeadList.tsx` | Lead list |
| `mobile/src/screens/LeadDetail.tsx` | Lead detail |
| `mobile/src/services/api.ts` | API client |
| `mobile/src/services/offline.ts` | Offline sync |

---

**Last Review Date:** 2025-12-14
**Status:** Ready for implementation
