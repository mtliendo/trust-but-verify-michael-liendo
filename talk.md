# Trust, But Verify: Human-in-the-Loop for Agents That Actually Matter

**Conference:** CascadiaJS — Seattle
**Slot:** 25 minutes
**Format:** ~10 min slides / ~15 min demos (interleaved)
**Speaker:** Focus Otter — Staff Developer Advocate, Auth0

---

## Core Thesis

We've spent a lot of time making agents capable. Who's thinking about making them accountable?

This talk introduces the Human-in-the-Loop (HIL) spectrum — a mental model for matching the *type* of interruption to the *level of consequence* — and demonstrates three real patterns in a single escalating flight booking demo.

**The one takeaway:** Different HIL methods map to different risk levels. Match the interruption to the consequence.

---

## The Framework Axis

Two dimensions:

- **X-axis:** How fast does this need a human response?
- **Y-axis:** How much is at stake?

Low stakes + fast response → inline interrupt
Medium stakes + delegated permission → token vault / OAuth
High stakes + money moving → payment confirmation
External trigger + safety responsibility → backchannel authentication (CIBA)

This axis is introduced once and used as a recurring anchor throughout the talk. Every demo gets placed on it.

---

## Talk Structure

### 1. Open (2 min) — Slides only

**Hook:** "We've spent a lot of time making agents capable. Who's thinking about making them *accountable*?"

- No specific news story needed — the audience already has examples in their heads. Let them fill in the blank.
- Frame the talk as a story of escalating permissions. Each demo hands the agent a little more power. The question each time: *how do we keep a human in the loop without killing the experience?*
- One sentence on who you are and why you built this. You're a builder — this came from actually building it.

**Transition:** "Let me show you what I mean."

---

### 2. The Spectrum Framework (2 min) — Slides only

Introduce the axis: speed of response needed vs. stakes of the action.

- Walk through the four zones briefly — don't name the tools yet, just describe the *feeling* of each zone.
  - "Sometimes an agent just needs to ask a quick question."
  - "Sometimes it needs permission to act on your behalf."
  - "Sometimes real money is moving."
  - "Sometimes an external system wants to act, and you need to approve it before it can."
- Tell the audience: "We're going to demo all four zones today inside one app."

**Slide:** A simple 2x2 or spectrum diagram. Minimal labels. The demos will give it meaning.

---

### 3. Demo 1 — AI SDK Interrupt (4 min)

#### Pre-demo slide (30 sec)

**Label on spectrum:** Low stakes. Fast response needed. Bottom-left.

**Setup:** "Our agent is helping book a flight. It doesn't have your preferences on file. Watch what it does."

#### Demo

- User opens the chat interface and says something like: *"Find me a flight from Seattle to New York next Friday."*
- The agent pauses and asks: *"Before I search — do you prefer an aisle seat, window seat, or no preference? And is there a time of day you'd rather fly?"*
- User answers. Agent proceeds and finds flights.

#### Post-demo recap slide (30 sec)

**What just happened:**
- The agent hit a gap in its context. Instead of guessing or failing, it stopped and asked.
- This is HIL at its lowest friction point — conversational, fast, zero ceremony.
- **Framework marker:** Place Demo 1 on the spectrum axis.

**Stakes raise:** "But now the agent wants to *do something* — not just ask. It wants to act on your behalf."

---

### 4. Demo 2 — Auth0 Token Vault (5 min)

#### Pre-demo slide (45 sec)

**Label on spectrum:** Medium stakes. Agent wants delegated permission to act on external systems.

**Setup:**
- Explain Token Vault in one sentence: "Auth0 Token Vault lets you store OAuth tokens on behalf of your users so agents can act on their behalf — without ever seeing the raw token."
- "The agent now wants to hold a seat for two days and block my calendar. But it can't do either without the right permissions."

#### Demo

- Agent returns to the conversation: *"I found a flight. Because of your loyalty status, I can hold this seat for 48 hours. Want me to do that?"*
- User confirms. Seat is held.
- Agent follows up: *"I can also block this time on your Google Calendar so you don't double-book. Want me to do that?"*
- Agent detects: Google account is not connected.
- Agent surfaces this gracefully: *"Looks like your Google account isn't connected yet. You can connect it in settings — I'll wait here."*
- Presenter navigates to settings. Live OAuth flow runs on stage. Google account connects.
- Return to agent and confirm. Agent adds the event to Google Calendar.

**Show:** Auth0 dashboard with the connected user and the Google OAuth token stored in Token Vault.

**Show:** Actual Google Calendar with the event added as proof.

#### Post-demo recap slide (45 sec)

**What just happened:**
- The agent hit a *permission boundary* — not just a data gap. It needed access to an external system.
- It handled it gracefully: surfaced the need, waited for the human to expand its permissions, then proceeded.
- This is the difference between an agent that just errors and one that guides the user forward.
- **Framework marker:** Place Demo 2 on the spectrum axis.

**Stakes raise:** "The seat is held. The calendar is blocked. Now the hold is expiring — and it's time to actually pay."

---

### 5. Demo 3 — Stripe Link Agents (4 min)

#### Pre-demo slide (30 sec)

**Label on spectrum:** High stakes. Real money moving. Human must approve before anything executes.

**Setup:**
- One sentence on Stripe Link for agents: "Stripe lets agents initiate payments, but the human controls the final approval — the money never moves without a tap."
- "The agent found a promo code. It's already done the math. Now it's asking for the one thing it can't do on its own."

#### Demo

- User tells the agent: *"Go ahead and book it."*
- Agent responds: *"Found a promo code — applied it. Here's the final total: $284. Ready to pay?"*
- Agent triggers a Stripe Link payment request.
- User approves via Stripe Link interface.
- Confirmation appears. Flight is booked.

#### Post-demo recap slide (30 sec)

**What just happened:**
- The agent handled all the complexity — promo hunting, cart math, timing.
- But the human controlled the money. The agent never had unilateral access to funds.
- **Framework marker:** Place Demo 3 on the spectrum axis. The arc is almost complete.

**Stakes raise:** "Everything so far was the *user* initiating. But what happens when an *external system* wants to act — and needs you to approve it first?"

---

### 6. CIBA — Auth0 Client-Initiated Backchannel Authentication (2 min)

#### Architecture slide

**Label on spectrum:** Highest stakes. External trigger. Human must confirm before the action is allowed to proceed.

**What CIBA is:**
- A flow where an external system (not the user) initiates an authentication/authorization request.
- Auth0 reaches out to the user through a separate channel — email, push notification — and waits for approval.
- The key distinction: the user didn't start this. Something else did.

**The scenario:**
- The airline upgraded the seat to an exit row as a loyalty perk.
- Exit rows carry safety responsibilities — this change can't happen silently.
- Auth0 CIBA fires: an email notification arrives, a Guardian push notification hits the phone.
- User taps approve. Seat is confirmed.

**Show:** Screenshot of the email arriving + Guardian push notification. Walk through the architecture diagram.

**Why screenshots instead of live demo:** The Guardian push requires a physical phone on stage. The screenshot lets the moment land without the logistics.

**The point:** This isn't about what the *user* asked for. It's about what an *external system* wants to do — and the human has to be the final gate.

---

### 7. Close (1 min) — Slides only

**Spectrum recap slide:**

Show the full axis with all four patterns placed on it:
- AI SDK Interrupt → conversational, low stakes
- Token Vault → delegated permission, medium stakes
- Stripe Link → payment approval, high stakes
- CIBA → external trigger, highest stakes / safety-critical

**The one takeaway:**
> *"Don't use a push notification where a confirm button will do. Don't use a confirm button where real money is moving. Match the interruption to the consequence."*

**Final slide:**
- GitHub link to the demo repo
- Your handle: Focus Otter
- One line: "Build things that earn trust."

---

## Timing Guide

| Section | Type | Time |
|---|---|---|
| Open | Slides | 2 min |
| Spectrum framework | Slides | 2 min |
| Demo 1: AI SDK Interrupt | Slide + Demo | 4 min |
| Demo 2: Token Vault | Slide + Demo | 5 min |
| Demo 3: Stripe Link | Slide + Demo | 4 min |
| CIBA architecture | Slides | 2 min |
| Close | Slides | 1 min |
| **Total** | | **~20 min** |

> ~5 min buffer for live demo variance, audience reaction, and transitions. Do not cut the buffer — demos always run long.

---

## Key Phrases (use these verbatim or close)

- "We've spent a lot of time making agents capable. Who's thinking about making them *accountable*?"
- "The agent didn't fail — it deferred. That's the difference."
- "The agent handled all the complexity. The human controlled the risk."
- "This one didn't start with you. That's when it matters most."
- "Match the interruption to the consequence."

---

## Tech Stack (Vercel / CascadiaJS variant)

- **Framework:** Next.js
- **Agent:** Vercel AI SDK
- **Auth + Token Vault + CIBA:** Auth0
- **Payments:** Stripe Link for Agents
- **Database:** Neon (or SQLite locally via Prisma)
- **Flight data:** Mock JSON — no real flights API needed
- **Hosting:** Vercel (or local for demo)

---

## Demo Risk Notes

- **Demo 2 (OAuth live flow):** Hard dependency on network + Auth0 dashboard being live. Have a backup screen recording ready but don't use it unless forced.
- **Demo 3 (Stripe Link):** Test with a Stripe test mode account. Confirm payment UI renders correctly in the demo environment before the talk.
- **CIBA:** Screenshot only. No live phone dependency on stage.
