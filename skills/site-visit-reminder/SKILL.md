---
name: site-visit-reminder
description: Confirm a booked site visit or estimate appointment so the customer is home and ready. Use when a visit is booked, the day before an appointment, when a customer no-shows, or when the owner says "remind them I'm coming", "confirm tomorrow's visit", or "they weren't home".
---

# Site Visit Reminder

## The problem
A no-show visit burns fuel, an hour of driving, and a slot another paying job could have taken. Most no-shows are not rude. They forgot, or nobody told them what to prepare.

## When
- **At booking:** confirm date, time window, and address back to the customer.
- **Day before, ~17:00:** reminder with what to prepare.
- **Morning of, only if unconfirmed:** one short check-in. Then stop.

## Scripts
Booking confirmation:
> "Booked: {day} between {window} at {address} for {job}. I'll text you the day before. Anything I should know about parking or access?"

Day before:
> "Hi {name}, it's {owner} from {company}. Still good for tomorrow between {window}? If you can clear access to {area} and keep pets inside, we'll be in and out faster. Reply YES to confirm, or tell me a better time."

Morning of (unconfirmed only):
> "Morning {name} — heading your way for {window} unless I hear otherwise. Still works?"

## Rules
- Always give a time window, never an exact minute you cannot guarantee.
- One reply confirms. No reply by morning = call once, then rebook. Do not drive out on hope.
- Reschedule offer in every reminder. A moved visit beats a wasted drive.
- Ask about access up front: parking, gate codes, pets, who lets you in.
- Human approval before changing a booked time or promising a same-day slot.

## Example (simulated)
> Owner books a bathroom estimate for Thursday 10:00–11:00.
> Wednesday 17:00 the agent sends the day-before text. Customer replies: "YES, gate code 1234, dog will be inside."
> Thursday the owner drives out knowing access is sorted. No wasted trip.

## Next step
This is one of the free Toolbelt skills. The paid install — Quote Recovery Sprint — wires follow-up, reminders and review asks into one agent for your business: https://github.com/daafneem/quote-recovery-sprint
