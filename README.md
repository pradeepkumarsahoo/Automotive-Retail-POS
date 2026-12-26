# Repair Readiness

A concept for O'Reilly Auto Parts that answers one question at the parts counter: **when can this vehicle really be ready?**

It connects the vehicle, the part, the technician and the payment in one repair job, so nobody promises a time the business cannot keep.

> Independent interview concept. Not an official O'Reilly Auto Parts product. All stores, people, part numbers, stock and fit rules are made up.

## The problems it solves

| Problem | How the solution helps |
|---|---|
| Vehicles need to be fixed in 3 to 4 hours | Gives a finish time only after five checks pass, and updates it when the plan changes |
| Parts may not fit, or may not be in the store | Checks fit with catalog rules, then ranks stores, partners and distribution centers by speed |
| Technicians have different experience | Recommends someone qualified and shows approved repair guidance with its source |

## Run the demo

Open [repair-readiness-demo.html](repair-readiness-demo.html) in a browser. There is nothing to install, and it works offline. Refreshing the page clears your progress.

**Five-minute walkthrough**

1. **Vehicle:** choose the 5.0L V8 and record the pressure test.
2. **Part:** run both checks on WP-3520. It is in stock but does not fit. Switch to WP-5017, run both checks again, and reserve it from Eastfield.
3. **Technician:** assign Luis Ortega. The finish time becomes 12:45 PM. Ask the torque question to see the assistant decline to guess.
4. **Shop board:** delay the part by 60 minutes. The finish slips to 1:45 PM. Switch to Westgate to bring it back to 12:50 PM.
5. **Architecture:** see how the parts connect. Select a green box to jump to that step.
6. **Delivery plan:** review the pilot, measures and risks.

"Fill in all steps" at the bottom of the page completes the setup for you.

## Architecture

![Architecture diagram: people, platform modules, integration layer and existing systems](docs/architecture.svg)

The full design is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## What exists today

| Area | In the demo | Needed for real use |
|---|---|---|
| 1. Point of sale | Not included | Connection to the store POS and order system |
| 2. Supply chain | Working stock lookup and ranking on sample data | Live stock, transfers and supplier orders |
| 3. Labor data | Fixed repair hours and skill levels | Labor time guide, HR and training records |
| 4. Labor scheduling | Working recommendation on sample data | Live schedules for technicians, bays and drivers |
| 5. Vehicle fitment | Working rules on four sample parts | Licensed catalog data and VIN decoding |
| 6. Payment | Not included | Card terminal and payment processor |
| Repair guidance | Keyword search over four sample articles | Approved service content, with an optional AI model |

The demo is a single web page. It has no server, database, sign-in or live connections.

## Files

| File | Purpose |
|---|---|
| [repair-readiness-demo.html](repair-readiness-demo.html) | Clickable demo |
| [Bangalore-Team-Proposal.pptx](Bangalore-Team-Proposal.pptx) | Slides proposing that the Bangalore team own this product, with speaker notes |
| [Requirements.md](Requirements.md) | Product requirements |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architecture and integration design |
| [docs/architecture.svg](docs/architecture.svg) | Architecture diagram |
