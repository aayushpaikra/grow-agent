# AI Build Log: Grow Agent

**Razorpay AI PM Assignment · Track 1 (Recover & Grow with AI)**
**Candidate:** Aayush Paikra · IIM Bangalore (PGP 2025-27)

This log is deliberately honest about where the thinking came from. I used AI (Claude) as a drafting and execution tool. **The idea was entirely mine, and the AI contributed none of the ideation.** The product, the domain expertise, every decision, and the quality bar were mine. The AI was fast hands; I was the product mind. The sections below show exactly who did what.

---

## 1. What I owned vs what AI did under my direction

| What I owned (the PM work) | What AI did under my direction |
|---|---|
| **The idea**: a *growth* agent that wins back loyal customers using cross-merchant wallet-share, a gap no existing agent fills. **This was 100% mine** | Drafted copy and slides from my concept; contributed no part of the idea |
| **The domain expertise**: payment-network data, share-of-wallet, repertoire-band segmentation and the **5/50 disclosure rule**, all from my Fractal Analytics work. The AI did not know any of this until I taught it | Expressed what I already knew, cleanly |
| **Every product decision**: the persona choice, the measurement design, the CLV guardrail, the privacy model, the scope, the roadmap | Generated options; I picked, corrected, and rejected |
| **The hard questions**: I red-teamed my own design until the real risks surfaced (privacy, neutrality, discount-dependence, measurement) | Answered my objections; the objections were mine |
| **Judgment on brand, story and quality**: what looks deployable, what flows, what a shop owner would actually understand | Assembled visuals and prose; I accepted or sent each one back |
| **Accuracy and final ownership** of every claim and number | Fast execution, and none of the judgment |

**Bottom line: AI wrote words; I did the thinking.** Where this submission is good, it is because of the decisions I made and the objections I pushed, not because the AI drafted quickly.

---

## 2. Tools used

| Tool | My use of it |
|---|---|
| Claude (Anthropic) | A drafting and execution tool I directed and checked at every step. It did not originate the idea or any decision |
| HTML / CSS / JS | The clickable prototype and the one-page note |
| Chrome (headless) | Rendering the note to a print-ready A4 PDF |

I did not use AI to invent facts. Market sizes, the 5/50 rule, DPDP and RBI norms, and my Fractal experience are real; the AI only helped me express them.

---

## 3. How I worked: I directed, critiqued, iterated, verified

Every artifact went through a loop I ran:

1. **Direct.** I set the goal, the audience (Razorpay leadership), the tone, and the constraints up front. The AI never chose the direction.
2. **Critique.** I attacked my own product by pushing the hardest objections at the AI and making it defend or fix the design. **This is where the depth came from, and the questions were all mine.**
3. **Iterate.** I kept what held up and rewrote what did not, in small passes.
4. **Verify.** I checked every visual, number and claim myself. The AI cannot tell me the story flows or the spacing reads right. That judgment stayed mine.

---

## 4. The product decisions I made (AI only drafted the output)

Each of these was my call. I used the AI to pressure-test and then to write up what I decided.

| The question I raised | The decision I made |
|---|---|
| Can we really see item-level spend across merchants? | No. I corrected the claim down to **merchant and category-level** signals, aggregated and anonymous. Honesty about data was non-negotiable for me. |
| How do we prove the agent worked, not luck? | I designed it as a live **A/B test** with a held-back **control group**, reporting **net incremental value**, net of offer cost. |
| A merchant will not understand "control group". | I had it shown as a plain **with-agent vs without-agent** comparison. Keep my rigor, drop the jargon. |
| Will discounts erode CLV and train customers to wait for deals? | I added **discount-dependence detection** and a **lifetime-value guardrail**. North star: net value, not gross sales. |
| When aggregating competitor data, what stops rival disclosure? | I applied the **5/50 disclosure threshold** I had used in payment-network work. |
| Who is this actually for? | I ran a **MECE** 2x2 on frequency and identity and chose **loyalty-run frequent chains**. |
| How big is the prize, and what ships first? | I sized **TAM/SAM/SOM** and scored the MVP with **RICE** so the pilot proves the thesis first. |

The AI did not originate one of these. It helped me articulate decisions I had already reasoned to, usually after I rejected its first answer.

---

## 5. Where I overrode the AI

The AI needed constant steering. These are corrections I had to make, and they show the gap between a tool's output and a PM's standard.

- **"Looks like a project, not a deployable product."** I rejected the over-coloured, emoji-heavy first prototype and made it adopt the real **Razorpay palette, Mulish type, the real logo, and monochrome icons**, and stripped out "Concept" badges.
- **Everyday language, not labels.** I threw out stock setup copy and insisted on **simple, day-to-day wording** a shop owner would use.
- **Right control on the right screen.** The AI put send-timing in setup; I moved it to **Review and Approve**, where the decision actually happens.
- **Make the metrics move.** I required the KPI tiles and chart to **change** between a test cohort and everyone, not sit static.
- **Proof is for the merchant first.** I caught that the measurement slide read as proof aimed at Razorpay and reframed it as **how the merchant trusts the agent**.
- **Protect my credibility signal.** When the note buried my payment-network experience, I had it restored as a clear footnote.
- **Tighten the story.** The deck ballooned to 22 slides; I cut it to **16**, reordered it (competition before prioritisation), and killed the dead space.

---

## 6. How I directed the AI (prompting technique)

- **Set the role and audience first**, so the output pitched at leadership level.
- **Red-teamed my own idea** by making the AI attack the design; that surfaced the risks that became the strongest parts of the deck.
- **Brought the frameworks myself**: How-Might-We, North Star with guardrails, RICE, MECE, TAM/SAM/SOM.
- **Iterated in small, checked passes** rather than one giant prompt.

---

## 7. What AI was good for, and where it fell short

**Good for:** speed, consistent formatting once I set the brand, and clean write-ups of my decisions.

**Where it fell short, and I had to own it:**
- It **overclaimed data granularity** until I corrected it. In a real pitch that is a credibility risk I had to catch.
- It reached for **jargon** a merchant would not understand; simplifying was my job.
- It had **no judgment on visual balance or story flow**; that was all me.

---

## 8. Reflection

The AI accelerated the writing, but it did not do the product work. The value I added was **pressure-testing and deciding**: finding the privacy, neutrality, discount-dependence and measurement risks that separate a demo from a product, and making the calls. That is the same principle inside Grow Agent itself: the model drafts, the human approves. I built this submission the way I would want the product to run, with the judgment kept firmly in my hands.

---

## 9. Artifact index

| Artifact | Format |
|---|---|
| One-page Product Note | A4 PDF |
| Interactive prototype | HTML, 5 screens |
| 90-second demo video | 90 seconds |
| Pitch deck | 16 slides |
| AI Build Log | This README |
