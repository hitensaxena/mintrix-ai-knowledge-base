# IMPLEMENTATION.md - Flow 4.2: Escalation Chains & Bottleneck UI

## 1. Overview
This document specifies the technical requirements for the Escalation Map and Institutional Bottleneck dashboard, mapping UI elements to the [[Signal Generation Engine]] and [[Resolution Engine]].

## 2. Escalation Map Logic
The map is a visualization of the `EscalationRule` and the actual journey of a `Signal`.

| UI Component | Data Source | Logic |
| :--- | :--- | :--- |
| **Escalation Node** | `UserRole` | child of `Signal.escalation_policy`. |
| **Breach Indicator** | `signal_audit_trail` | Triggered if `(time_at_current_node - arrived_at_node) > EscalationRule.window_hours`. |
| **Notification Bubble**| `notification_log` | Fetches the specific `content` sent via the [[Notification & Communication Engine]]. |

## 3. Bottleneck Aggregation
The overview metrics must be calculated across the entire `signals` table for a `school_id`.

- **Stalled Signals**: `count(signals.where(status != 'resolved' AND is_escalated == true))`.
- **Resolution Latency**: `avg(signals.resolved_at - signals.created_at)`.
- **Department Risk**: High if `count(stalled_signals) > school_threshold`.

## 4. Background Escalation Check
The [[Background Job Engine]] runs `signal_escalation_check` every 5 minutes.
- **Action**: For every `OPEN` signal, check `created_at` against its `EscalationRule`.
- **Event**: If breach detected, emit `signal.escalated` event.
- **Real-Time**: Broadcast breach to the Principal Dashboard via the `school:{id}:signals` channel.

## 5. Verification Checklist (Engineering)
- [ ] Escalation Map correctly reflects the multi-role paths defined in the rule engine.
- [ ] Breach status (Red) highlights correctly within 5 minutes of the actual window breach.
- [ ] Notification preview correctly fetches the rendered WhatsApp/SMS template from the log.
- [ ] Latency metrics are refreshed every hour via the `analytics` background queue.

---

Parent Document: [[MOC]]
Related: [[Signal Generation Engine]], [[Resolution Engine]], [[Notification & Communication Engine]], [[Background Job Engine]]
Source: Technical handoff for Flow 4.2 (Escalation Chains & Bottleneck UI), produced at Day 29 of the design sprint. See [[Design Plan]] §Cluster 5.
