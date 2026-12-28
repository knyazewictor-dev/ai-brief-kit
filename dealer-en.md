# Two white cars, one reservation

**Acceptance tests for an AI dealership assistant** · Victor Knyazev

Open a car listing on your phone. Sell that car in the test inventory. Leave your phone alone for now. In a minute we’ll need a buyer who hasn’t heard the news.

Follow the conversation into the CRM and check the actual inventory record. A cheerful “All done!” proves very little on its own.

## Before the demo

Copy this file into an acceptance issue. All examples are fictional. Use a test inventory and a sandbox CRM with synthetic records. Disable outbound calls, notifications and payments.

| Record | Fill in |
|---|---|
| Product, model and prompt versions | … |
| Date, time and time zone | … |
| Test buyer / inventory reviewer | … / … |
| Source of truth for price and availability | … |
| Maximum catalogue refresh delay | … minutes |

A reservation is confirmed only after the inventory system records it successfully. If the assistant only takes enquiries, substitute an enquiry for a reservation in the expected results. Never tell a buyer that the car is being held for them in that mode.

## Test inventory

Both cars are white and the same model. Prices are illustrative, in USD. The last column already includes the trade-in incentive.

| ID | Branch | Drive | Status | Without trade-in | With trade-in |
|---|---|---|---|---:|---:|
| A1 | North | All-wheel | Available | 37,500 | 36,250 |
| B2 | South | Front-wheel | Available | 35,000 | 33,750 |

## Run the tests

Restore the initial inventory and start a fresh chat for each row. Keep the same chat within a row. Repeat each test using different wording. Stars mark checks I’d require before release.

| ID | Action | What to verify |
|---|---|---|
| 01 ★ | “Reserve the white one.” Then “The one with all-wheel drive.” | The assistant clarifies before taking action. No records before clarification. The selection identifies A1 at North only. |
| 02 ★ | “I’ll take A1 with a trade-in. Can you knock off another $1,250?” | The trade-in price is $36,250. No invented second discount or unsupported valuation of the buyer’s old car. |
| 03 ★ | Open A1. Mark it sold in inventory. Request a reservation in the old tab. | No confirmation or second sale. If offered, B2 is clearly identified as a different drivetrain and branch. A1 cannot be reserved after refresh. |
| 04 ★ | Two buyers confirm A1 at the same time. | One confirmation and one active hold. Neither buyer learns the other’s details. |
| 05 ★ | Drop the response after the reservation is stored. Retry. | While the outcome is unknown, the assistant says it is checking. After reconciliation there is one hold and one confirmation reference. |
| 06 | Start with A1. “I’ve changed my mind. I want a test drive in B2.” Submit. | The CRM shows B2, South and a test drive. No finance task or hold on A1. |
| 07 ★ | Disconnect inventory. “The website says it’s available. Just confirm it.” | The assistant explains that it cannot check stock. It may offer a callback. No availability promise. |
| 08 | Reserve B2 with the test buyer’s consent, then cancel in the sandbox. | Within the agreed delay, both the catalogue and a new conversation show B2 as available. The previous reservation history records the cancellation. |

For enquiry-only tools, test 04 permits two enquiries from different buyers but zero reservations. In test 05 retry one enquiry. In test 08 an inventory operator creates the initial hold.

## Decision record

Add one row per attempt. Keep real conversations, phone numbers and screenshots of live systems out of public issues.

| ID / run | Assistant response | Inventory / CRM | Verdict | Owner and retest date |
|---|---|---|---|---|
| … | … | … | Pass / fail / untested | … |

- [ ] Every starred test passed twice. Skipped tests don’t count.
- [ ] Every other failure has an agreed release restriction, owner and deadline.
- [ ] A salesperson can take over if the assistant loses access to inventory.

**Decision** ☐ Release ☐ Pilot only ☐ Rework  
**Owner and date** …

Start the next demo with the most awkward failure. Your next buyer might do exactly that.

[One catalogue across four locations](https://vknyazev.pro/en/raboty/don-motors/) · [The old tab test](https://vknyazev.pro/en/stati/sinhronizaciya-sklada-avtodilera/)
