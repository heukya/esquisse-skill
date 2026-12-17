# Example 01: Neighborhood Bakery Booking Page

**User prompt:** "Build a reservation website for our small neighborhood bakery."

## Before (Without `esquisse`)
The AI immediately dumps 500 lines of code with login screens, payment checkout, an admin dashboard, and English filler text. It breaks on mobile, buries the menu, and wastes tokens forcing a full restart.

## After (With `esquisse` - 1 Screen)

**1. What We Have**
- **Have:** Goal is reservations for a small local bakery.
- **Missing:** Shop name, signature breads, pickup hours.
- **Placeholder:** Simple labels and solid color image boxes for Stage 1.

**2. Rough Sketch (Visual / UI - 1 Page)**
- Anchor `1U` = one bread card height; **70 / 20 / 10**: 70% quiet cream background, 20% card frames, 10% warm `[Reserve Pickup]` accent button.
- Flow: Top (name + pickup hours + main button) -> Middle (3 to 4 bread cards) -> Bottom (short form: name, phone, item, time).
- Non-goals for Stage 1: No login, no online payment, no admin dashboard.

**3. Top Traps and Stage 1 Check**
- Trap 1: Adding auth/payments on pass 1 makes it slow and fragile.
- Trap 2: Missing photos turn into ugly broken icons (use clean color boxes first).
- **Stage 1 scope:** Static single-page skeleton. **Pass Gate:** Mobile and desktop views fit cleanly with zero broken icons and one clear `[Reserve Pickup]` button. *(Stage 2/3 deferred until pass.)*

**4. Go or Tweak?**
Reply **GO** to build Stage 1 (skeleton page), or tell me the one thing to tweak.
