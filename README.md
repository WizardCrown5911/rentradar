# RentRadar

**Find your next home. Not your next scam.**

Built at the UCL Entrepreneurs *Fix London* Hack Sprint (3 Dec 2026), Home track: flat hunting. Full product spec: [PRD.md](PRD.md).

## The problem
London renters decide fast, with strangers, with a deposit on the line. This hits anyone new to London hardest: students, graduates and people moving from other cities or abroad, who often cannot view in person. Scams ("I'm abroad, transfer the deposit and I'll post the keys"), hidden monthly costs and rules nobody explains turn renting into a gamble.

## What it does
Paste a listing, or the landlord's messages, and RentRadar gives you:

- **Warning score (0-100)** from fixed, explainable weights: payment requests 25, viewing and access 20, identity and agency 20, inconsistent details 15, pricing 10, missing info 10 (capped). Every point traces back to evidence in the listing. It is a heuristic, not a fraud probability, and it never calls a listing a scam.
- **Verdict**: Don't pay yet / Check a few things first / Looks OK: do the usual checks.
- **AI rental summary**: overview, good points, concerns, money and bottom line.
- **Real monthly cost**: rent + council tax + bills, all editable. Handles the student exemption, a per-person split and your share of take-home pay.
- **Rent fairness**: compares the rent with a similar flat you found. It never invents market averages: with no data, it says so.
- **UK rule checks (England)**: deposit cap, holding deposit, deposit protection, safety certificates and licensing, with GOV.UK links.
- **Ask RentRadar chat**: the report is handed to an AI assistant automatically. Ask "Is this a scam?" or "Can I afford it?", or have it draft a message to the landlord.
- **Screenshot reading** and **voice input**.

## How to run
Open `index.html` in any browser. No install, no server, no API keys.

- Opened on its own, the page runs scoring, costs, rules and chat offline from the rule-based report.
- Hosted as a Claude artifact, the AI summary, chat and screenshot reading use Claude through the viewer's own claude.ai account, so no key sits in the page: https://claude.ai/artifact/QPAZu3ozNFcjS6nrm1JNR7

Three fictional demo listings are built in: Stratford, Walthamstow and Canary Wharf.

## Safety by design
- The score is deterministic code, never the AI.
- Money figures come from user inputs and labelled estimates, never the AI.
- Listing text is treated as untrusted: the AI is told not to follow instructions inside it.
- Legal notes cover England only and are not legal advice.

## Next
Tenancy-agreement PDF review, official borough rent statistics with source and date, and testing with 20 students leaving halls.

## Pitch deck
`deck/` holds the slide source. The deck is live at https://claude.ai/artifact/Ge5pDE9hwLZb16mmSZPCPM and downloads as .pptx.
