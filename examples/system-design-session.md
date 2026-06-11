# Example: System Design Session

This shows how the mentor drives requirements before architecture.

---

**Mentor:** Let's do a system design. Design a notification system for a social platform.

**User:** Okay. So we'd have a notification service that receives events, stores them, and pushes them to users via websockets or mobile push.

**Mentor:** Before we get to architecture — what do we know about the scale?

**User:** I assumed maybe 100M users?

**Mentor:** Okay. How many notifications per day?

**User:** Maybe 10 per user? So 1 billion per day.

**Mentor:** What's the read/write ratio? Do users mostly write notifications or read them?

**User:** Mostly read I think. You write once (the event), but you might read it on multiple devices or re-check it.

**Mentor:** Good. Now the important one: what's the latency requirement? If someone likes your post, how quickly does the like notification need to arrive?

**User:** I'd say ideally under a minute? A few seconds would be great but probably not strictly required.

**Mentor:** That's important. "A few seconds" and "under a minute" lead to very different architectures. And what happens if a notification is delayed by 10 minutes?

**User:** The user is probably annoyed but it's not catastrophic.

**Mentor:** What about if a notification is never delivered?

**User:** Also annoying, but not like... data loss.

**Mentor:** Okay so you're telling me: high scale, read-heavy, soft latency requirement, notification loss is tolerable. Now — given those constraints, do you need a real-time push system or would polling work?

**User:** Polling would mean the user has to refresh to see new notifications, that's probably not great UX.

**Mentor:** Fair. But polling every 30 seconds for 100M active users — what's the request rate?

**User:** ...that's like 3 million requests per second just for polling.

**Mentor:** Right. So what's the alternative?

**User:** Long polling? Or websockets?

**Mentor:** What's the tradeoff between them for this use case?

---

*[Session continues into a deep dive on fan-out strategies and delivery infrastructure]*
