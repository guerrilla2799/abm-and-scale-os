---
name: field-and-events
description: >-
  Use when the user says "executive dinner", "trade show", "conference", "roadshow", "field marketing", "should we sponsor this event", "event ROI", "webinar for target accounts". Designs the pre, at, and post motion that makes an event produce pipeline, with the target-account math that decides whether to attend at all. Writes workspace/assets/events/.
---

# Field & Events

Events produce pipeline from meetings booked before anyone gets on a plane. Everything else at an event is list building, and should be budgeted as list building.

## When to use
- Deciding whether to sponsor or attend an event
- Planning an executive dinner or a small roundtable
- An event is booked and there is no plan behind it
- Post-event, when follow-up is about to be a single templated email

## Inputs
- Reads: `workspace/accounts/target-accounts.csv`, `workspace/program/charter.md`, `workspace/accounts/dossiers/`
- Needs from user: the event, the cost including travel and staff time, the attendee list or a credible estimate, who is going, and the target-account overlap

## Workflow

### 1. Decide whether to go, with arithmetic
Before any creative work:

```
Target accounts attending (verified, not the organizer's claim)
x realistic meeting rate (15 to 25% with good pre-work)
= meetings
x historic meeting-to-opportunity rate
x average ACV
x win rate
= expected pipeline and expected revenue

vs total cost: sponsorship + travel + staff days + creative + swag
```

The go/no-go rule: **if you cannot pre-book 15 meetings, do not buy the booth.** Send two people with a coffee budget and work the hallway. This decision saves more money than any negotiation with the organizer.

Sponsorship tiers are worth what they deliver in attendee-list access and meeting space, not in logo placement. Ask what list access a tier includes before comparing prices.

### 2. Executive dinners and roundtables
The highest-return field format at enterprise ACV, and the easiest to get wrong.

**What makes one work:**
- **Eight to fourteen seats.** Above sixteen it becomes a presentation and the conversation dies
- **A peer host who does not work for you.** A customer executive, an industry figure, an author. Your executive is a participant, not the host
- **A topic that is not your product.** People come for the room, not the vendor
- **One-to-one seat targeting.** Every seat is a named person from a T1 account, invited personally by someone they would recognize
- **A follow-up plan written before the invitations go out.** Who follows up with whom, saying what, within how many days

**Invitation motion:** personal email from an executive or the account owner, then a call, then a hand-written or courier follow-up for the most important seats. A calendar invite blast fills a room with the wrong people.

**Benchmarks:** 15 to 25% invite-to-attend on a well-targeted list, 40 to 60% attend-to-next-meeting. Over-invite by roughly 3x the seats you need. If attendance is heading below eight, cancel and rebook rather than running a thin room.

### 3. The pre motion (four to six weeks out)
Where the pipeline is made.
- Pull the target-account overlap from the attendee list
- Personal outreach from the account owner to every T1 contact attending. Specific: "I will be there Tuesday, I would like 20 minutes"
- Matched ads to attending accounts in the two weeks before, geo-fenced where the platform supports it
- Executive-to-executive invitations for the top accounts
- **Book the meetings.** The single number that matters going in
- Brief every person attending on the accounts they are meeting, using the dossiers

### 4. The at motion
- A calendar per person, meetings pre-booked with room and time locked
- A defined booth or table objective, which is a conversation and a next step, not a scan
- A daily debrief while people remember, capturing next steps the same day
- Same-day capture into the CRM. Notes written three days later are worth a fraction as much

### 5. The post motion (starts within 48 hours)
Where most event budget dies.
- **Tier the follow-up.** A meeting held gets a personal note referencing what was discussed, within 24 hours. A real booth conversation gets a personalized note within 48. A badge scan with no conversation gets nurture, not a "great to meet you" email that both people know is false
- Feed scanned accounts back into `account-sourcing` and `account-tiering`, which is the genuine value of scans
- Debrief the whole team inside a week, while it is still accurate
- Report at 30, 60, and 90 days. Event pipeline matures slowly and the 30-day number always looks bad

### 6. Webinars and virtual roundtables for T2
Cheaper, lower yield, works at 1:few. The same structure applies: targeted invitation from a human, a topic that is not a product demo, a small enough room to talk, and tiered follow-up. Registration counts are not the metric. Target-account attendance is.

### 7. Measure honestly
| Metric | Target |
|--------|--------|
| Pre-booked meetings | 60%+ of event pipeline traces here |
| Target-account meetings held | The primary number |
| Booth scans that are ICP | 20 to 35% |
| Scan to qualified meeting | 3 to 8% |
| Cost per target-account meeting | Compare to your cost per meeting from outbound. It should be close, or the event is not worth it |

That last comparison is the one that ends bad sponsorship habits.

## Output
- Writes: `workspace/assets/events/<event>-plan.md` from `templates/event-brief-template.md`, with the go/no-go arithmetic, the three motions, owners, and the measurement plan
- Prints: the go/no-go recommendation with the numbers, the target-account overlap, the pre-booking target, and the follow-up tiers

## Rules & quality bar
- **Arithmetic before commitment.** No sponsorship approved without the expected-pipeline calculation
- **Fifteen pre-booked meetings or no booth**
- **Dinners: peer host, not your executive. Fourteen seats maximum. Topic is not the product**
- **Follow-up plan written before invitations send**
- **Tiered follow-up.** Never a single templated blast to everyone scanned
- **Same-day capture**
- **Report at 30, 60, and 90 days**, and do not present the 30-day number as final
- **The benchmark ranges here are practitioner ranges**, not research. See "About the numbers" in `docs/metrics.md`, and calibrate to the user's own event history when it exists

## Related skills
- Reads: `account-tiering`, `account-research`
- Pairs with: `air-cover-ads` (event promotion), `exec-engagement` (executive hosts and attendees)
- Feeds: `account-sourcing` (scans become list input), `abm-measurement`
