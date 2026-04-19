# **14\. Notification & Communication Engine**

The Notification Engine handles all outbound communication from Mintrix to users across multiple channels. In the Indian school context, the communication stack is specific: WhatsApp is the dominant parent communication channel, SMS is the fallback, push notifications serve app users, and email serves staff and administrators.

## **14.1 Channel Architecture**

| Channel | Primary Audience | Provider | Use Cases |
| :---- | :---- | :---- | :---- |
| WhatsApp | Parents | Meta Business API / Twilio | Attendance alerts, fee reminders, exam schedules, general notices |
| SMS | Parents (fallback) | Twilio / AWS SNS / MSG91 | Critical alerts when WhatsApp delivery fails, OTP, emergency notices |
| Push Notification | Staff with mobile app | FCM (Firebase) | Signal alerts, attendance reminders, substitution requests |
| Email | Staff, administrators | AWS SES / SendGrid | Weekly summaries, report generation, compliance alerts, account management |
| In-App Notification | All users | Internal WebSocket | Real-time signals, task assignments, system messages |

## **14.2 Notification Dispatch Flow**

```typescript
// Notification dispatch triggered by Signal Generator or direct triggers
class NotificationEngine {
  async dispatch(trigger: NotificationTrigger): Promise<void> {
    // 1. Load notification template
    const template = await this.templates.get(
      trigger.template_id, trigger.school_id
    );

    // 2. Resolve recipient list
    const recipients = await this.recipientResolver.resolve(
      trigger.target_spec, trigger.school_id
    );

    // 3. Render message per recipient (personalized)
    const messages = recipients.map(r => ({
      recipient: r,
      content: this.renderer.render(template, { ...trigger.data, ...r.profile })
    }));

    // 4. Apply DND rules (don't send after 9 PM school-local-time, etc.)
    const filtered = messages.filter(m => this.dnd.allowed(m.recipient));

    // 5. Route each recipient to preferred/available channel
    for (const msg of filtered) {
      const channel = this.channelRouter.select(msg.recipient, trigger.priority);
      await this.queue.add('notifications', {
        channel, message: msg.content, recipient: msg.recipient
      });
    }

    // 6. Log dispatch record (for delivery tracking)
    await this.log.recordDispatch(trigger, messages.length);
  }
}
```

## **14.3 WhatsApp-Specific Implementation**

WhatsApp is the highest-priority channel for parent communication. Implementation requires Meta Business API registration and approved message templates. Key technical constraints:

* Only pre-approved WhatsApp template messages can be sent outside a 24-hour window — free-form messages can only be sent within 24 hours of the parent initiating a conversation
* Each notification type requires a separately approved WhatsApp template (attendance alert, fee reminder, exam notice, etc.)
* Templates are registered at the school level — each school's WhatsApp Business account has its own template set
* Delivery receipts (sent/delivered/read) are available via webhook and stored for compliance tracking

```typescript
// WhatsApp Template Example: Attendance Alert
// Template name: 'attendance_absent_alert_v1'
// Template body (as approved by Meta):
// 'Dear {{1}}, {{2}} was marked absent today ({{3}}). Please contact the school if needed.'

// Runtime rendering:
const whatsappMessage = {
  template_name: 'attendance_absent_alert_v1',
  parameters: [
    parent_name,
    student_name,
    format(attendance_date, 'dd MMM yyyy')
  ]
};
```

## **14.4 Notification Preferences & DND Rules**

```sql
-- Per-school notification preferences
CREATE TABLE school_notification_config (
  school_id            UUID PRIMARY KEY REFERENCES schools(id),
  whatsapp_enabled     BOOLEAN DEFAULT TRUE,
  sms_enabled          BOOLEAN DEFAULT TRUE,
  email_enabled        BOOLEAN DEFAULT TRUE,
  dnd_start_hour       SMALLINT DEFAULT 21,  -- 9 PM
  dnd_end_hour         SMALLINT DEFAULT 7,   -- 7 AM
  exam_period_dnd_override BOOLEAN DEFAULT TRUE  -- allow critical alerts in DND during exams
);

-- Per-parent notification preferences
CREATE TABLE parent_notification_preferences (
  parent_id              UUID REFERENCES parents(id),
  school_id              UUID NOT NULL,
  preferred_channel      VARCHAR(20) DEFAULT 'whatsapp',
  attendance_alerts      BOOLEAN DEFAULT TRUE,
  fee_reminders          BOOLEAN DEFAULT TRUE,
  exam_notifications     BOOLEAN DEFAULT TRUE,
  general_notices        BOOLEAN DEFAULT TRUE,
  language               VARCHAR(10) DEFAULT 'en'
);
```

---
Parent Document: [[Core Engines Overview]]
Related: [[Signal Generation Engine]], [[Communication Agent]]
