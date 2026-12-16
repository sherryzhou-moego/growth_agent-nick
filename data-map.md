# Data map: the Liberty Dog Spa demo page

What every number on `index.html` is, and where it comes from. The English file is the master; `data-map.zh.md` is the translation.

- Data as of the end of Monday, December 14, 2026. Sources are paths in `facts.json`; the reasoning is in `facts.md`.
- In the page, numbers live in the constants `N`, `K`, `DAYS`, `FIND5`, `CLIENT_SETS` and `CALLS`. Text reads them.
- **Real** = counted in the data. **Derived** = real data plus a rule of ours. **Estimate** = includes an assumption. **Made up** = the simulated week.

## Findings

| Card | Numbers | Type | Source |
| --- | --- | --- | --- |
| 1. Regulars stopped coming | 255 · 326 new · 1,160 then, 1,137 now · 159 we can contact | derived | `baselines.regulars_a_year_ago`, `groups.regulars` |
| | $5,700 a year = 159 × 1 in 10 × 4 visits × $90 | estimate | `findings` |
| 2. One 8-week reminder | 232 of 1,137 ("1 in 5") · 323 sooner · 582 later | derived | `rebook_reminder` |
| | $5,200 now = 135 late × 43% not back in 8 weeks × $90 | estimate | `findings`, `baselines.regulars_already_overdue` |
| 3. Looked for a time and left | 639 · 522 existing clients · 316 outside 9–5 · 357 no visit in 8 weeks | real | `online_booking.time_step` |
| | $8,000 a year = 357 × 1 in 4 × $90 | estimate | `findings` |
| 4. Like clockwork | 114 · 4 on a schedule · 58 nothing booked · 1,043 visits a year · 93% against 67% | derived / real | `groups.clockwork_*`, `baselines.left_with_next_visit_booked_or_not` |
| | No dollar amount: these clients come anyway | – | – |
| 5. New leads | 97 of 224 · 45 no text · about 20 hours (middle value) | real | `leads` |
| | $5,700 a year = 630 leads × 1 in 10 × $90 | estimate | `findings` |

The estimates are never added together: the same clients are in several findings. The booking screen on card 3 is a drawing; its times are examples.

## Business numbers and reports

| On the page | Value | Type | Source |
| --- | --- | --- | --- |
| Average visit | $90 | real, rounded from $90.11 | `old_page` |
| Typical week | 163 visits, $14,529 | derived, average of 8 weeks | `series.weeks_8` |
| A year of weeks | 52 weeks, about 8,400 visits | real | `series.weeks_53` |
| Usual weekday | 22 to 30 visits | derived, middle of 13 weeks | `series.usual_by_weekday` |
| Next 14 days | 167 and 69 booked | real | `series.next_14_days`, `capacity` |
| Openings | about 15 and about 60 | estimate: MoeGo has no fixed number of dogs per groomer | `capacity` |
| Booked ahead | about 6 days (last 13 weeks; the whole year is 7) | real | `capacity.days_booked_ahead_13w` |
| On a recurring schedule | 6 clients | real | `groups.clients_on_a_recurring_schedule` |
| Reviews, 8 weeks | 640 requests · 173 answered · 166 five stars | real | `series.reviews_by_week` |
| Leads by week, 8 weeks | 224: 127 booked · 52 texted · 45 no text | real | `series.leads_by_week`, `leads` |
| Next visit booked when leaving | 6.8%, against 9.7% at 32 Illinois salons of similar size | real | `peers` |

## Clients

| Group | Rule | Count (Dec 14) |
| --- | --- | --- |
| Regulars | At least 3 visits in the past year, and one in the last 4 months | 1,137: 233 booked, 135 past their usual time, 46 due Dec 15–21, 723 not due yet |
| How to reach them | Marketing settings in MoeGo | 491 text · 100 email only · 546 neither |
| Lapsed | Nothing booked, and away more than twice their own usual gap (90 days to 18 months) | 745: 116 / 336 / 293 by time away · 401 we can contact |
| Clockwork | Gaps between visits barely change | 114: 4 on a schedule, 52 booked, 58 nothing booked |
| New leads | First request in the last 8 weeks | 224 |

All derived; source `groups` and `leads`. Never contacted: 43 clients whose pets have all passed away, 373 unsubscribed.

## Growth Insight

| Idea | Fact | Estimate (our assumption) |
| --- | --- | --- |
| Write earlier around Christmas | 56 due Dec 22–28, 29 we can contact | 1 in 4 of the 29: about 7 visits |
| Ask for text permission at checkout | 546 of 1,137 | 1 in 3: about 182 |
| Ask happy clients to bring a friend | 166 five-star ratings | 1 in 10: about 17 leads |
| Fill light days | 10, 8 and 6 booked on Dec 26–28, a normal pace | none; optional |
| Holiday greetings | 591 regulars we can contact | none |
| Offer the next visit at checkout | 6.8% against 9.7%; 93% against 67% | none; a comparison, not proof |

## The simulated week (made up)

| Task | Numbers | Limit from the data |
| --- | --- | --- |
| Win back | 40 called (8 a weekday), 4 booked, 22 waiting, 14 closed | 401 contactable |
| Rebooking | 21 due + 40 late = 61 contacted: 12 rebooked, 44 in progress, 5 closed. 25 more on the front desk's list | 21 of 46 due and 64 of 135 late can be contacted |
| Recurring | 40 invited: 6 joined, 30 in progress, 4 closed | 60 contactable |
| New leads | 28 came in. 16 book by themselves and are not counted. 12 worked on, 2 booked | 16 a week is the real average |
| Older leads | 5 a weekday from Dec 15: 20 of 45 written to, no bookings | 45 real |
| Reviews | 58 had not answered: 12 rated, 1 low | about 58 a week go unanswered |

- Total: 12 + 4 + 2 = 18 bookings × $90 = **$1,620**, +11% on $14,529. "About $5,000 a month" assumes 11 bookings a week after Week 1.
- Days of the 18 visits: Dec 16: 1, 17: 3, 20: 2, 21: 3, 23: 2, 26: 3, 27: 2, 28: 2. No day gets more than its openings. 6 are done by the report, 3 are that day, 9 are later.
- The 6 new schedules are shown as about 52 visits booked ahead for the year, with no dollars.
- Midweek (Wednesday, 2:30 PM): 11 bookings (3 win-back, 6 rebooked, 2 leads), 3 joined, 7 rated.
- On every card: reached = booked + in progress + needs you + with the front desk + closed.
- Clock: Autopilot is turned on Monday, December 14 at 10:05 AM; the report is dated Monday, December 21, 6 AM. So the report says "Dec 14 – 20", not Dec 15–21.

## Real people and examples

- **Real clients** (full name and pet): the two visit lines on Findings (shown by the dogs' names only, Lucy and Eevee), "Clients in this group on December 14" on Clients, and the waiting lists in Settings. They only wait: nothing made up happens to them.
- **Invented people** (first name and one letter, such as "Cal T."): every reply, call, booking, rating and decision. They carry "Example" where they share a list with real clients. None has a real client's full name.
- Midweek and Week 1 carry the line "Simulated week. People in conversations and results are examples."
- Groomers' first names are real. Their openings in messages are made up.
- No phone numbers, emails or addresses are on the page.

## Confirm with Nick

1. Do all clients really get the same 8-week reminder?
2. Does the front desk phone new leads? Calls are not in the data.
3. Is the shop closed December 24 and 25, and January 1?
4. Is 24 to 31 visits a full day?
5. When someone online finds no time, is the day full, or the groomer?
6. Is he fine with real client names on his own screen?

Confirm with MoeGo: for most clients "can get marketing texts" is MoeGo's default setting, not a recorded yes. Ask legal before a live launch. The 45 older leads have no confirmed permission either.
