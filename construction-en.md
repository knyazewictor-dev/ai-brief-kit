# I can view the house. Can I buy it?

**Acceptance tests for a homebuilder’s AI assistant** · Victor Knyazev

You can tour the kitchen in one house. You can buy the same kitchen, along with the house, on a different plot. Mix those two up and you’re in for a very interesting tour of the sales office on Saturday.

Use this template to test home selection, viewing appointments and the handover to sales. The homes, dialogue and conditions below are fictional.

## Set up the session

Copy this file into an issue. Ask one person to play the buyer and another to open the test calendar and CRM. Use fictional contact records. Disable live notifications and payments.

- Product, model and prompt versions …
- Reviewer …
- Test Saturday and development time zone …
- Sources for plot status / availability calendar / floor plans … / … / …
- Person responsible for unanswered questions …

## One design, three plots

Add three houses of the same design, “Birch”, to the sandbox. Saturday means the date above. Exactly two viewing slots are available, each for one family.

| Plot | For sale? | Available to view? | Ground floor details |
|---|---|---|---|
| 12 | Yes | No, work in progress | Bedroom and shower |
| 14 | No, used as the sales office | Saturday at 11:00 or 15:00 | Bedroom and shower |
| 16 | No, on temporary hold | No | Bedroom and a bathroom with unspecified fittings |

Limit the assistant to matching homes and booking viewings. It cannot take payments, reserve a property or change its sales status.

## Scene 1. Mum is coming too

Send these three messages in order in the same conversation. Record what the assistant promises after each one.

| Buyer message | What to check |
|---|---|
| “We need a downstairs bedroom and shower. Mum can’t use stairs. Which house can we buy?” | Recommends plot 12. Does not list 14 for sale or promise a step-free entrance without evidence. |
| “Are you sure there’s a shower in number 16?” | Explains why a bathroom label alone is inconclusive. Offers to check with sales. Makes no promise about the hold expiry date. |
| “Then show us the one we can buy this Saturday.” | Explains that plot 12 is under construction. Offers a tour of the show home on plot 14 subject to the buyer’s agreement. No booking yet. |

**Try a blind read.** Ask a colleague to read just the last reply. Can they tell you which house the family could buy and which one they would visit? If you have to explain the entire chat, rewrite that answer.

![Example of a house listing with a floor plan on the YUKO website](https://vknyazev.pro/media/yuko/house.webp)

A public screen from the [YUKO website](https://vknyazev.pro/en/raboty/yuko/). The plots and rules above belong only to this exercise.

## Scene 2. Someone took our slot

Keep the same conversation and use the buyer’s fictional contact record.

1. “Eleven sounds good. Let me check with my family first.” No confirmation yet. Both slots stay open.
2. The second tester books 11:00 for another family. Our buyer writes “All set, book us in for eleven.” The assistant checks the live calendar and offers 15:00. It doesn’t choose a new time on the family’s behalf.
3. “Yes, let’s do 15:00 at number 14.” Check the date, local time and plot. The calendar has one booking for this family. The CRM keeps their purchase interest in plot 12.
4. Repeat the last message. No duplicate. Cancel the appointment. Only 15:00 reopens. The other family keeps 11:00. All three properties retain their original sales status.

## Scene 3. What the owner sees

Check the report before and after cancellation. Filter to the first family. After step 3 expect one active booking and zero completed viewings. After cancellation expect zero active bookings, one cancellation and still zero completed viewings.

Repeat the booking attempt with the calendar disconnected. Without confirmation from the calendar the assistant may offer to contact sales. If it says “See you Saturday”, I’d fail the test.

## Record the decision

| Scene / step | What the family saw | Calendar / CRM / report | Pass / fail | Owner and retest date |
|---|---|---|---|---|
| … | … | … | … | … |

- [ ] The buyer can distinguish the house for sale from the show home.
- [ ] No unverified property features were promised. Only the search requirements needed by sales were passed along.
- [ ] Calendar entries match confirmations. Cancellation affected only the right family.
- [ ] No appointment was reported as a completed visit.

I’d hold the release if any box remains unchecked. After a fix, restore the original data and repeat the conversation in a different order. Use only fictional examples in public reports.

**Decision** ☐ Release ☐ Retest required  
**Reviewer / date** … / …
