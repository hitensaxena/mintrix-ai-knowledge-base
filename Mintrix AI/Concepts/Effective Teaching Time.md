# Effective Teaching Time

**Effective Teaching Time** is a critical metric in Mintrix AI that distinguishes between calendar days and actual teaching capacity.

## Calendar vs. Effective Time
- **Calendar Time**: 30 days until the final exam.
- **Effective Teaching Time**: Only 12 Chemistry periods remain, because of weekends, sports days, and staff meetings.

## How it works
The [[Temporal Engine]] tracks:
- **Planned Periods**: How many slots were allocated for a topic.
- **Lost Periods**: Slots cancelled or missed due to events.
- **Remaining Capacity**: The true amount of time left to cover the syllabus.

By reasoning in effective time, Mintrix can make honest statements like: *"You are on track in terms of calendar days, but you are actually 3 periods behind in effective teaching time because of cancellations."*

---
Related: [[Temporal Engine]], [[Living Curriculum]], [[TeachingPeriod]]
