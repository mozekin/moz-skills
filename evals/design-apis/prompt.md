---
max_turns: 15
allowed_tools: [Read, Glob, Grep, Skill]
---

We have a live mobile and web app calling our REST API. We're adding PATCH /bookings/:id (reusing our Zod createBookingSchema with .partial(), where guestCount defaults to 1 and notes is optional) and changing the response field price from a dollar string to integer priceCents. Review this plan.
