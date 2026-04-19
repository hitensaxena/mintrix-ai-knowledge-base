# **13\. Real-Time Engine**

The Real-Time Engine delivers live data updates to connected clients without requiring page refreshes. This is essential for features like the live signal dashboard, the attendance marking live view (where teachers see confirmation as students are marked), and parent bus tracking.

## **13.1 Real-Time Architecture**

┌──────────────────────────────────────────────────────────────────────┐

│                      REAL-TIME ARCHITECTURE                          │

│                                                                      │

│  [App Server 1]   [App Server 2]   [App Server N]                   │

│        │                │                │                           │

│  [WebSocket/SSE Handlers — per server]                               │

│        │                │                │                           │

│  ┌─────┴────────────────┴────────────────┴─────┐                    │

│  │            REDIS PUB/SUB                     │                    │

│  │  (channels: school:{id}:signals,             │                    │

│  │             school:{id}:attendance,          │                    │

│  │             school:{id}:transport)           │                    │

│  └──────────────────────┬───────────────────────┘                   │

│                         │                                            │

│  [Event Bus] → [RT Publisher] → publishes to Redis channels         │

└──────────────────────────────────────────────────────────────────────┘

// WHY REDIS PUB/SUB as intermediary:
// Multiple app server instances can each handle WebSocket connections
// Redis acts as the cross-instance broadcast mechanism
// Server 1's connected clients receive updates from events processed by Server 2

## **13.2 Real-Time Feature Registry**

| Feature | Protocol | Update Payload |
| :---- | :---- | :---- |
| Admin Signal Dashboard | WebSocket | { type: 'signal_new' | 'signal_updated', signal: Signal } |
| Live Attendance View | WebSocket | { type: 'attendance_update', student_id, status, section_id } |
| Class Coverage Alerts | WebSocket | { type: 'coverage_gap_signal', affected_sections[] } |
| Fee Payment Notification | WebSocket (admin) | { type: 'payment_received', student_id, amount, invoice_id } |
| Parent Bus Tracking | SSE (one-way) | { type: 'bus_position', bus_id, lat, lng, eta_minutes } |
| Exam Results Live Upload | WebSocket | { type: 'marks_uploaded', section_id, subject_id, completion_pct } |
| Admission Pipeline Updates | WebSocket | { type: 'application_status_changed', application_id, new_status } |

---
Parent Document: [[Core Engines Overview]]
Related: [[Event Bus Engine]], [[Signal Generation Engine]]
