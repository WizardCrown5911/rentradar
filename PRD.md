# RentRadar: Product Requirements Document

**Team:** Ethan, Jay, Bijay
**Event:** UCL Entrepreneurs *Fix London* Hack Sprint, 3 Dec 2026
**Track:** Home, flat hunting
**Live prototype:** https://claude.ai/artifact/QPAZu3ozNFcjS6nrm1JNR7
**Pitch deck:** https://claude.ai/artifact/Ge5pDE9hwLZb16mmSZPCPM
**Status:** Working prototype, built in one evening

---

## 1. Summary

RentRadar helps anyone new to London check a room before they send money. You paste a rental advert or the landlord's messages, or upload a screenshot. RentRadar gives you:

- a plain-English verdict ("Don't pay yet", "Check a few things first" or "Looks OK"),
- the warning signs it found, each with its evidence and what to do next,
- the real monthly cost,
- the England renting rules that apply,
- an AI assistant that has already read the report and can answer questions or draft a message to the landlord.

## 2. Problem

People who are new to London have to find a room fast, often from another city or country, and often without seeing it. That makes them the main target for rental scams and bad deals:

- **They can't view in person.** The classic scam is "I'm abroad, send the deposit and I'll post the keys."
- **They're pushed to pay to "hold" a room** before they arrive, or to email passport copies.
- **Hidden costs.** Council tax, energy, water and broadband add hundreds of pounds a month on top of the advertised rent.
- **Rules nobody explains.** The deposit cap, deposit protection, holding-deposit limits and Right to Rent checks are unfamiliar to newcomers, so they can't tell when a landlord breaks them.

Tools that exist today are either generic scam advice pages or listing sites. Neither looks at *the specific listing in front of you*.

## 3. Target users

**Primary:** anyone moving to London who has not rented here before:
- students leaving halls or arriving for university,
- graduates starting their first job,
- people moving from other UK cities,
- international arrivals.

**User need:** "Before I send money for this room, tell me whether it's safe, what it really costs, and what I should ask."

## 4. Goals and non-goals

**Goals**
1. A clear verdict within 10 seconds of pasting a listing.
2. Every warning traces to evidence in the listing. No black box.
3. Show the true monthly cost, not just the rent.
4. Calm and accessible for stressed first-time renters: one verdict, three actions, details on demand.

**Non-goals (for this prototype)**
- Declaring that a listing is definitely a scam. We flag warning signs only.
- Legal advice. The rules cover England only and link to GOV.UK.
- Inventing market rent averages. Price fairness only uses a comparison the user supplies.
- Storing user data. Nothing is saved between visits.

## 5. User journey

1. **Landing page.** Explains the product in one line and three steps. The user can start a check, see an example, or say "I'm moving to London". Scrolling down also opens the app.
2. **Paste.** The user pastes advert text, types the rent and deposit, or uploads a screenshot, which AI reads into the form. Voice input is available.
3. **Verdict popup.** A large, calm verdict with the reason and the top two next steps. The buttons are "See full report" and "Ask RentRadar".
4. **Report tabs:**
   - **Overview:** the verdict, what to do next, the real cost and the warning count.
   - **AI summary:** overview, good points, concerns, money and bottom line.
   - **Warnings:** each warning with its evidence and action, plus a "How the score adds up" breakdown.
   - **Costs:** editable rent, council tax and bills, the student exemption, a per-person split and the share of take-home pay.
   - **Rules & questions:** England rule checks with GOV.UK links, questions to ask the landlord, and a glossary.
5. **Ask RentRadar.** A chat bubble in the bottom-right opens the assistant with the report already handed over. Suggested prompts include "Is this a scam?", "Can I afford it?" and "Write a message to the landlord".

## 6. Functional requirements

| # | Requirement | Status |
|---|---|---|
| F1 | Accept pasted text, form fields, a screenshot (AI extraction) or voice | Done |
| F2 | Detect warning signs: payment before viewing, pay-to-hold, urgency, no in-person viewing, off-platform contact, no agency name, passport copy requests, inconsistent details (bedrooms, studio, furnished), bargain language, price against a user comparison | Done |
| F3 | Deterministic 0-100 score with fixed weights and bands | Done |
| F4 | Verdict popup and report with tabs | Done |
| F5 | Real monthly cost calculator | Done |
| F6 | England rule checks: deposit cap (5 or 6 weeks), holding deposit (1 week), deposit protection, safety certificates, Right to Rent, licensing | Done |
| F7 | "Not in London yet" mode: replaces "view in person" advice with live video tour or university/employer housing team advice | Done |
| F8 | AI summary and chat with report handoff, plus an offline rule-based fallback | Done |
| F9 | Three fictional demo listings: Stratford, Walthamstow and Canary Wharf | Done |
| F10 | Help routes: Action Fraud 0300 123 2040, Shelter 0808 800 4444 | Done |

### Scoring model

| Category | Max points |
|---|---|
| Payment requests | 25 |
| Viewing & access | 20 |
| Identity & agency | 20 |
| Inconsistent details | 15 |
| Pricing | 10 |
| Missing information | 10 (2 per item, capped) |

- Severity multiplies the points: high ×1, medium ×0.6, low ×0.3. A verified redress scheme removes 8 points from Identity.
- Bands: 0-24 Low, 25-49 Moderate, 50-74 Elevated, 75-100 High.
- Demo results: Stratford ≈ 63 (Elevated, "Don't pay yet"), Canary Wharf ≈ 28 (Moderate), Walthamstow 0 (Low).

The score is a product heuristic, not a validated fraud probability, and the app says so.

## 7. Non-functional requirements

- **Accessibility:** semantic landmarks, labelled inputs, keyboard navigation, Esc closes popups, visible focus, no colour-only meaning, reduced-motion support, light and dark themes.
- **Responsive:** laptop (1024-1920px), tablet (one panel at a time below 900px) and phone (bottom tab bar).
- **Safety by design:**
  - The score and all money figures come from code and user inputs, never the AI.
  - Listing text is treated as untrusted: the AI is told not to follow instructions inside it.
  - The AI is told never to call a listing a definite scam and never to invent figures.
- **Privacy:** no accounts, no storage, no tracking.
- **Cost:** £0 to run. It's a single HTML file. As a Claude artifact, AI calls use the viewer's own claude.ai account, so no API key sits in the page.

## 8. Architecture

- One `index.html` file with vanilla HTML, CSS and JS, no build step. Photos are in `img/` (Unsplash, credited).
- The rule engine (`analyse()`) runs fully offline.
- The AI layer uses the artifact's built-in Claude: `sample()` for streaming chat, `sample.json()` for the summary and screenshot extraction. If AI is unavailable, the chat answers from the rule-based report.

## 9. Success metrics (next step)

| Metric | Target |
|---|---|
| Newcomers who check a listing before paying (pilot of 20) | ≥ 70% |
| Users who say the verdict changed what they did | ≥ 50% |
| Time from paste to verdict | < 10 s |
| False "Don't pay yet" on real, legitimate listings | < 10% |

## 10. Risks

| Risk | Mitigation |
|---|---|
| False positives scare people away from good flats | Show the evidence for every warning and say "warning signs", never "scam" |
| Scammers adapt their wording | Rules are easy to update; the AI layer generalises; add a user "report a listing" loop |
| Users rely on it as legal advice | Clear England-only, not-legal-advice notes with GOV.UK links |
| AI hallucination | AI never sets the score or figures, and the listing is treated as untrusted input |

## 11. Roadmap

1. **Tenancy check:** upload the tenancy PDF and get unfair clauses flagged in plain English.
2. **Real rent data:** official borough rent statistics, with the source and date shown.
3. **Distribution:** free through student unions, university housing teams and graduate onboarding. Paid "verified listing" checks for agents (a hypothesis to test).
4. **Pilot:** 20 people moving to London this term.

## 12. How to review

1. Open the live prototype and click **See an example**. This loads the Stratford demo and shows the verdict popup.
2. Look through the report tabs, then click **Walthamstow** to compare a clean listing.
3. Open the chat bubble at the bottom-right and tap a suggestion.
4. Code: `index.html`. Pitch: the deck link above.
