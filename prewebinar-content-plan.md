# Pre-Webinar Content Plan — Agency Accelerants (Merydian AI)

> Strategy doc, not the content itself. This maps what to make, in what order, to filter FOR
> solution-aware buyers and dissolve mechanism objections before the webinar starts.

---

## Assumptions

> **CRITICAL — sources missing.** The task instructed me to read every file in `./sources/`
> (strategic voice memo, sales-call transcripts, offer doc) before writing. **That directory does
> not exist in this repo** — the only file present is an unrelated SVG. I built this plan from the
> "CONTEXT YOU ALREADY HAVE" block in the brief, which is detailed and treated as authoritative.
> Anything that requires the actual source files — verbatim prospect quotes, specific case-study
> names/numbers, the exact names of the 8 niches — is marked `[NEEDS INPUT]` rather than invented.
> Re-run against the real `./sources/` to replace those.

Working assumptions (correct in pass 2):

- **Who's executing:** "Heik" builds and ships the content; Bennett is the on-camera operator /
  first-person voice. The plan is written as Heik's execution plan against Bennett's voice.
- **Webinar timing:** runs on a **Tuesday** (given). I assume a **mid-day-ET start** to favor the
  US-skewed audience. Exact time = `[NEEDS INPUT]`.
- **Promo window:** **7 days** (the longer option in the 5–7 range) so awareness can front-load and
  proof/urgency can escalate. Collapse to 5 if the runway is shorter.
- **Channels live now:** IG (reels + stories), YouTube (long-form), and an email list of prior
  registrants/leads. If there's no email list yet, the same-day show-up sequence must move to
  SMS/DM — `[NEEDS INPUT]` on which exists.
- **Case studies:** the brief authorizes specific *numbers* ($3K–$8K Phase 1, $50K–$150K Business
  OS, "30% hit $25K/mo in 12mo") but **not named clients or per-client results** — those live in
  the missing transcripts/offer doc. I reference proof *slots* (e.g. "Case Study A") to be filled.
- **The 8 niches & background-to-niche map:** the brief names "the 8-niche playbook" but not the
  niches. Treated as `[NEEDS INPUT]`; the plan references the playbook structurally.
- **Stack is fixed and real:** Claude Code, Miosa, n8n, Vapi. Used as on-screen credibility, never
  as buzzwords.
- **No paid ads in promo phase:** organic only (IG reels, YouTube long-form), per brief.

---

## ICP one-liner + "show-up-ready-to-buy" definition

**ICP one-liner:** An operator who already sells *something* to clients — an agency owner, a
freelancer with retainers, or a technically-curious career-switcher from an adjacent field — who has
shipped real work, felt real churn or scope pain, and wants to add AI as a *service line* they can
charge $3K–$8K+ for, not a passive-income hack. They can hold a sales conversation and commit
15+ hrs/week.

**Show-up-ready-to-buy state** (the belief stack they must hold by webinar start):

1. "Real AI agents are *built* (versioned, code-backed) — not Zapier dressed up. I've seen Bennett's
   actual builds, so I trust the mechanism is real."
2. "The retainer-cancels-in-month-9 problem has a structural fix (hybrid pricing + client owns the
   asset). The business model isn't broken; mine was just built wrong."
3. "Price is positioning. I'm selling operational infrastructure, not a $400 automation — and I now
   understand *why* a buyer pays the premium."
4. "Deploy/maintain is the hard part, and there's a system for it (Audit OS, human-in-the-loop,
   14-day warranty, handover). It's not chaos."
5. "The value I sell is the *diagnosis* (which agents a business needs) before the build. Consulting
   is the product."
6. "'AI for everyone' is why people fail. I need to specialize — and there's a map from my background
   to a niche."
7. **Net belief:** "This is real, structured work that pays at the level I want, and the live webinar
   is where I see the full mechanism end-to-end. I should be on the call and ready to book a discovery
   call after."

They are NOT in: "show me how to get rich with AI," "is this easy/passive," "can I do this with no
clients today."

---

## The Filter Test

> **Every single piece must pass this:**
> *"Could a pre-revenue beginner even relate to this pain? If yes, it's too broad — sharpen it until
> only someone who has shipped, priced, deployed, or churned a client can feel it."*

Corollary: we **never** filter by telling beginners to leave. We filter by **altitude of substance** —
the pain we name (a retainer churning in month 9, a deploy breaking at 11pm, scoping a $35K
integration) is a pain only an operator has lived. The beginner finds no hook and self-selects out.

---

## Topic Matrix

| # | Objection (operator voice) | Belief it installs | 2–3 concrete content topics | Format | Proof artifact to show | Beginner-repel check |
|---|---|---|---|---|---|---|
| 1 | "'AI agents' are just dressed-up workflows / if-this-then-that." | *Real agents are built, versioned, and code-backed — I can see the difference.* | (a) "What a 'dressed-up Zapier' looks like vs. a real versioned VAAP — same task, side by side." (b) "I rebuilt a client's if-this-then-that mess in Claude Code: here's the commit history." (c) "Why I version agents like software (and what breaks when you don't)." | YouTube long-form (a,b) + IG reel (c) | Real Claude Code build on screen, versioned VAAP, actual code/commits | A beginner has never built a workflow at all, so "yours is fake, here's real" lands only on someone who's shipped one. |
| 2 | "AAA is broken — clients cancel the retainer in month 9." | *Hybrid pricing + client-owns-the-asset fixes churn; the model isn't broken, mine was.* | (a) "Why month-9 churn happens — and the hybrid pricing model that stops it (build value upfront + retainer to run it)." (b) "I let a client *own* the asset on purpose. Here's why retention went up, not down." (c) "Operational sovereignty: the framing that turns a retainer from rent into infrastructure." | YouTube long-form (a) + email (b) + IG reel (c) | Pricing structure breakdown; retention before/after for `[Case Study — NEEDS INPUT]` | Only someone who's *had* a retainer churn feels month-9 dread. A beginner has zero retainers. |
| 3 | "If AI is cheaper, why pay you? I'll get it for $400." | *Price is positioning; I sell operational infrastructure, not an automation.* | (a) "I priced a $35K integration: the exact scope doc and where it almost broke." `[scope specifics NEEDS INPUT]` (b) "The $400 'agent' vs. the $8K build: what's actually in the gap." (c) "Pricing is positioning — why the premium *is* the product." | YouTube long-form (a) + IG reel (b,c) | Real scope doc; $3K–$8K Phase 1 and $50K–$150K Business OS numbers on screen | A beginner has never quoted a client, so "I priced a $35K integration" is alien — only buyers relate. |
| 4 | "Deploying + maintaining is the real hell, not building." | *There's a system for deploy/maintain (Audit OS, HITL, 14-day warranty, handover) — it's not chaos.* | (a) "It broke at 11pm. Here's the exact human-in-the-loop checklist that caught it." (b) "Audit OS: why I diagnose before I build (and what skipping it costs)." (c) "My 14-day warranty + handover process, documented." | IG reel (a) + YouTube long-form (b) + email (c) | Audit OS framework, HITL checklist, warranty/handover SOP on screen | Beginners romanticize building; only operators have lived the 11pm deploy-hell. |
| 5 | "Owners don't even know which agents they need." | *The diagnosis is the value — consulting/mapping is the product, not the build.* | (a) "I ran a Five Pillars audit on a real business: here's what we found before writing any code." `[business NEEDS INPUT]` (b) "The niche-mapper: how I tell an owner which 3 agents actually move revenue." (c) "Selling the diagnosis first: why the audit *is* the offer." | YouTube long-form (a) + IG reel (b) + email (c) | Five Pillars audit artifact, niche-mapper output `[NEEDS INPUT]` | A beginner has no business to audit and no client to diagnose — the "consulting is the value" frame is meaningless to them. |
| 6 | "'AI for everyone' fails — you must specialize." | *Specialization wins; there's a map from my background to a niche.* | (a) "Why 'AI for everyone' burned me — and the 8-niche playbook I use now." `[niches NEEDS INPUT]` (b) "Background-to-niche: how an ex-[adjacent field] operator picks a lane." (c) "One niche, deep: the math on why specialists out-earn generalists here." | YouTube long-form (a) + IG reel (b) + story sequence (c) | 8-niche playbook structure; background-to-niche map `[NEEDS INPUT]`; "30% hit $25K/mo in 12mo" | "Pick a niche" only matters once you've tried to sell to everyone and failed. Beginners haven't sold to anyone. |

---

## Promo-Phase Calendar (7-day, Heik's plan)

Front-load awareness (mechanism is real), escalate to proof + urgency near the date. Webinar = Day 7
(Tuesday). One CTA per piece. Organic only.

| Day | Piece | Channel | Objection targeted | Single CTA |
|---|---|---|---|---|
| **D-7 (Tue)** | "Dressed-up Zapier vs. a real versioned agent — side by side" | YouTube long-form | #1 (real vs. fake) | "Register for the live build walkthrough — Tuesday." |
| **D-6 (Wed)** | "Why I version agents like software" | IG reel | #1 | "Full end-to-end build is live Tuesday — link in bio." |
| **D-5 (Thu)** | "Month-9 churn: the hybrid pricing model that stops it" | YouTube long-form | #2 (model broken) | "Register — I show the full pricing structure live." |
| **D-4 (Fri)** | "I priced a $35K integration — the scope doc + where it almost broke" | IG reel + email | #3 (commoditization) | "See the full scope teardown on the webinar — register." |
| **D-3 (Sat)** | "It broke at 11pm — the human-in-the-loop checklist that caught it" | IG reel | #4 (deploy hell) | "I walk the whole Audit OS live Tuesday — save your seat." |
| **D-2 (Sun)** | "I ran a Five Pillars audit before writing any code — here's what we found" | YouTube long-form | #5 (which agents) | "Register — full audit-to-offer flow shown live." |
| **D-1 (Mon)** | "Why 'AI for everyone' burned me — the 8-niche playbook" + **proof stack recap** | IG reel + email + story | #6 (specialize) | "Last call — webinar is tomorrow (Tue). Register now." |
| **D-0 (Tue) AM** | **24hr→same-day reminder #1**: "Today. Here's exactly what I'm showing live." | Email + IG story | — (urgency) | "You're registered — here's your join link + start time." |
| **D-0 (Tue) −1hr** | **1hr reminder**: "Starts in 60 min. Bring a real business to diagnose live." | Email + IG story + SMS/DM `[NEEDS INPUT]` | — (urgency) | "Join now → [link]." |

> **Show-up fix:** last webinar lost ~half the audience to no-shows. The two D-0 touches plus a
> *reason-to-attend* ("bring a real business to diagnose live") are designed to recover that. The
> "diagnose live" ask also re-filters: only an operator has a business/client to bring.

---

## Content Briefs (top 5 priority pieces)

> Priority order = the objections most likely to block a *buyer* from booking. No full scripts yet.

### Brief 1 — "Dressed-up Zapier vs. a real versioned agent" (Obj. #1) — YouTube long-form, D-7
- **Hook:** "Most 'AI agents' you've been sold are if-this-then-that with a nicer logo. Here's the
  exact difference — on screen."
- **The ONE idea:** Real agents are *built and versioned*; workflows are brittle glue.
- **Proof to show:** A real Claude Code build + a versioned VAAP + commit history, beside a Zapier-style
  flow doing the "same" task.
- **Open loop:** "The full end-to-end build — diagnosis to deploy — I only do live on Tuesday."
- **CTA:** Register for the webinar.

### Brief 2 — "Month-9 churn and the hybrid pricing fix" (Obj. #2) — YouTube long-form, D-5
- **Hook:** "If you've ever had a retainer die in month 9, it wasn't you — it was the model."
- **The ONE idea:** Build value upfront + retainer to keep it running + client owns the asset =
  retention, not rent.
- **Proof to show:** Pricing structure; retention before/after for `[Case Study — NEEDS INPUT]`.
- **Open loop:** "I show the full hybrid pricing sheet and the operational-sovereignty pitch live."
- **CTA:** Register.

### Brief 3 — "I priced a $35K integration: the scope doc" (Obj. #3) — YouTube long-form / IG, D-4
- **Hook:** "Someone said they'd get this for $400. Here's the actual $35K scope doc — and where it
  almost broke."
- **The ONE idea:** You sell operational infrastructure; the premium *is* the product. Price =
  positioning.
- **Proof to show:** Real scope doc `[specifics NEEDS INPUT]`; $3K–$8K Phase 1 / $50K–$150K
  Business OS on screen.
- **Open loop:** "Full scope-doc teardown + how I defend the price on a call — live Tuesday."
- **CTA:** Register.

### Brief 4 — "It broke at 11pm: the human-in-the-loop checklist" (Obj. #4) — IG reel, D-3
- **Hook:** "Building the agent is the easy 20%. This is what happens at 11pm when it breaks."
- **The ONE idea:** Deploy/maintain is the real work — and there's a system (Audit OS + HITL +
  14-day warranty + handover) that makes it survivable.
- **Proof to show:** HITL checklist + Audit OS framework + warranty/handover SOP on screen.
- **Open loop:** "I walk the entire Audit OS live — diagnose, build, deploy, hand over."
- **CTA:** Register.

### Brief 5 — "I audited a real business before writing code" (Obj. #5) — YouTube long-form, D-2
- **Hook:** "Most owners have no idea which agents they need. Watch me figure it out — before I build
  anything."
- **The ONE idea:** The diagnosis is the offer; consulting/mapping is where the value (and the money) is.
- **Proof to show:** Five Pillars audit artifact + niche-mapper output `[NEEDS INPUT]`.
- **Open loop:** "On Tuesday I run the full audit-to-offer flow — and I'll diagnose a live business."
- **CTA:** Register (and "bring a business to diagnose").

---

## Open Loops (the reasons to actually attend)

Each promo piece *names* the mechanism but withholds the full end-to-end — that lives only on the
live call. The loops:

1. "You've seen one versioned build — the **full diagnosis→build→deploy→handover** run is live only."
2. "Here's the pricing *idea* — the **complete hybrid pricing sheet + how I defend it on a call** is
   on the webinar."
3. "I showed one scope doc — live I **teardown the whole $35K scope** and the moment it almost broke."
4. "You saw the HITL checklist — live I run the **entire Audit OS** on a real business."
5. "You know the 8-niche playbook exists — live I do **background-to-niche mapping in real time**."
6. "Bring a real business and I'll **diagnose it live** — you leave with a draft of which agents it
   needs." (Also the strongest show-up driver.)

---

## What to NOT make

| Don't make | Why it attracts the wrong audience |
|---|---|
| "How to start an AI agency with $0 / no clients" | Pulls pre-revenue beginners — the exact people we repel. Fails the filter test. |
| "I was broke, now I make $X" rags-to-riches narrative | Brief forbids it. Leads with emotion, not proof; attracts passive-income seekers. |
| "AI is coming / replace your job / don't get left behind" fear content | Brief forbids fear-content. Attracts anxiety-driven non-buyers, not operators. |
| "Make $10K/mo passive with AI agents" | Directly contradicts the "15+ hrs/week, breaks at 11pm" reality. Attracts the wrong buyer. |
| "Only 5 spots! Closing tonight!" scarcity manipulation | Brief forbids scarcity manipulation. Sophisticated buyers distrust it. |
| Generic "Top 5 AI tools/tips" listicles | Too broad — a beginner relates. No mechanism objection, no altitude of substance. |
| Tutorials that hand over the *entire* build for free | Kills the open loop / reason to attend; lets people consume and leave. |
| "AI for any business / AI for everyone" positioning | Contradicts Obj. #6. Signals generalist; repels the specialist buyer we want. |

---

*Replace all `[NEEDS INPUT]` once `./sources/` (voice memo, transcripts, offer doc) is available —
specifically: verbatim prospect objections, named case studies + per-client numbers, the 8 niches,
the background-to-niche map, and the $35K scope specifics.*
