# Facts for the Nick demo

Liberty Dog Spa, as of the end of Monday, December 14, 2026. Chinese twin: `facts.zh.md`. Every number, its definition, source, chart series and the real names are in `facts.json`. Made by `scripts/build_facts.py`.

**Real clients. Never commit, publish or send this folder.**

## Findings for the first page, in order

| # | Headline | Supporting sentence | Workflow | Estimate |
| --- | --- | --- | --- | --- |
| 1 | 255 of last year’s regulars stopped coming | You also gained 326 new regulars, so the total barely moved: 1,160 then, 1,137 now. | Win back lapsed clients | $5,700 |
| 2 | Your reminder is set at 8 weeks for almost everyone | Only 232 of your 1,137 regulars come every 7 to 9 weeks. 323 come sooner, so the reminder is late. 582 come later. | Due-for-groom rebooking | $5,200 |
| 3 | 639 times, someone looked for a time and left | In the past year they reached the time step online and had booked nothing two weeks later. 522 were existing clients. | Due-for-groom rebooking (existing clients), New lead follow-up (new ones) | $8,000 |
| 4 | 114 clients come like clockwork. 4 are on a schedule | Their gaps barely change, about every 6 weeks, but 58 of them have nothing booked today. | Recurring schedule invite | — |
| 5 | 97 new leads did not book in 8 weeks | 45 of them never got a text from your team. The others waited about 20 hours (middle value). | New lead follow-up | $5,700 |

Why this order: Open with the result an owner feels (regulars leaving), then the cause he can check in his own settings, then two places where demand is already there, then leads. Each workflow has one finding. If you want only four, drop the last one. Two more candidates are in `facts.json`: few visits leave with the next one booked (a small line under the clockwork finding), and nearly half the regulars cannot get marketing messages (a note on Clients).

**Never add the amounts together.** The same clients appear in several findings.

### What the agent adds, and the hard question

- **255 of last year’s regulars stopped coming.** MoeGo sends one reminder at 8 weeks, then nothing personal. The agent watches each client’s own rhythm and writes when they fall behind it. *Nick may say:* "Some moved away or lost their dog." *Answer:* True, and we left out the ones whose dogs are marked as passed away. That is why we count only 1 in 10 coming back. *Estimate:* 159 we can text or email × 1 in 10 more come back (our assumption; about 8% of the lapsed list comes back by itself in 8 weeks) × 4 visits a year × $90. They made 5.3 visits each the year before.
- **Your reminder is set at 8 weeks for almost everyone.** The agent writes at each dog’s own time, offers real openings, and follows up once. Right now 135 regulars are past their usual time with nothing booked. *Nick may say:* "Most of them come back anyway." *Answer:* Yes: 57% of overdue regulars were back within 8 weeks. The number only counts the rest. Also: only 64 of the 135 can get a text or email today. The front desk has to ask the others. *Estimate:* 135 overdue today × 43% who in the past were not back 8 weeks later × $90, one visit each. What is at stake now, not a forecast.
- **639 times, someone looked for a time and left.** MoeGo’s text asks them to call the shop. 316 of the 639 left when the shop was closed. The agent texts back with two or three real openings. *Nick may say:* "Some were only looking." *Answer:* Yes. We left out everyone who already had a visit booked, and count only 1 in 4 of those who did not come in for 8 weeks. *Estimate:* 357 had no visit in the next 8 weeks × 1 in 4 (our assumption) × $90, a year.
- **114 clients come like clockwork. 4 are on a schedule.** MoeGo never invites anyone to a schedule. The agent offers each one a standing spot at their usual gap. *Nick may say:* "They come anyway, so why bother?" *Answer:* A standing spot keeps them coming and saves booking about 1,043 visits a year one by one. Regulars who left with the next visit booked were back on time 93% of the time, against 67% for the rest. That is a comparison, not proof. *Estimate:* No dollar amount: these clients come anyway.
- **97 new leads did not book in 8 weeks.** The automatic text goes only to people who left mid-booking, and asks them to call. The agent answers every lead in minutes, day or night. *Nick may say:* "We may have phoned them." *Answer:* Possible: calls from the shop are not in the data. That is worth asking Nick. *Estimate:* 97 ÷ 8 × 52 leads a year × 1 in 10 (our assumption) × $90, first visit only.

## Client groups

- **Regular:** came at least 3 times in the past 12 months, and at least once in the last 4 months (120 days).
- **Usual gap:** the middle value of their last 6 gaps between visits. Tested on 7,059 past visits: half of them landed within 14 days of it. Regulars' middle value is 9.2 weeks.
- **Lapsed:** nothing booked, and away for more than twice their own usual gap (never less than 90 days). Away for more than 18 months is not counted.
- **Left out:** deleted, inactive and blocked clients, clients with no pet on file, and clients whose pets have all passed away.

| Group | Clients | Can text | Email only | Neither |
| --- | --- | --- | --- | --- |
| Regulars | 1,137 | 491 | 100 | 546 |
| Regulars, nothing booked | 904 | 393 | 76 | 435 |
| Past their usual time, nothing booked | 135 | 53 | 11 | 71 |
| Due Dec 15–21, nothing booked | 46 | 19 | 2 | 25 |
| Due Dec 22–28, nothing booked | 56 | 25 | 4 | 27 |
| Lapsed | 745 | 367 | 34 | 344 |
| Come like clockwork | 114 | 53 | 7 | 54 |
| Clockwork, nothing booked | 58 | 23 | 4 | 31 |

Regulars bring 81% of revenue. MoeGo's marketing setting includes texts, there is a mobile number, and the client is not unsubscribed, not blocked and never replied STOP without coming back. For most clients the setting is MoeGo's default, not a yes the client gave. 'text_with_a_recorded_yes' counts only those with a recorded consent. Check with MoeGo legal before a live launch.

**This limits the Week 1 numbers.** Only 21 of the 46 due this week, and 64 of the 135 already late, can be texted or emailed. The rest belong on the front desk list.

## What happens without an agent

- **Regulars due, nothing booked** (1,566 past cases, about 49 a week): 32% were back within 2 weeks of their usual time, 55% within 4, 75% within 8. Those who came back were 20 days late (middle value). 22% became lapsed.
- **Already late, nothing booked:** 17%, 37% and 57% were back 2, 4 and 8 weeks later. A usual Sunday has about 163 of them, so today's 135 is not a spike.
- **Regulars who lapsed:** 15% came back within 4 weeks, 27% within 8, 47% within 26. From the whole lapsed list, about 8% come back in any 8 weeks.
- **Left with the next visit booked or not:** 93% against 67% were back by their usual time plus 2 weeks. A comparison, not proof: people who book ahead are more committed to begin with.

### The old $247,000

Replace it. 5,245 regular visits in the past year left with nothing booked. On average they came back 9.7 days later than "usual time + 2 weeks" (counted up to 8 weeks). Visits that left with a booking: 1.3 days. Difference 8.4 days ÷ their usual gap of 60 days = 0.141 of a visit each. 5,245 × 0.141 = about 740 visits a year, × $90 = at most $67,000 a year. We suggest $17,000, one quarter of that. The quarter is our assumption.

## Calendar

- Dec 15–21: 167 booked ($16,320), about 15 open, 92% full.
- Dec 22–28: 69 booked, about 60 open. Dec 24 and 25 are closed.
- **Dec 26–28 are not a problem.** 24 are booked, which is the normal pace 12 to 14 days ahead. Do not put lost dollars on them.
- Good for "busy or not", not for exact open slots: MoeGo has no fixed number of dogs per groomer. Say "about". December 24 and 25 are closed: no bookings in either year, and nearly every groomer blocked both days.

## After December 28

Nothing solid to warn about. Do not show a "quiet January" card. After New Year last winter, only the weeks of Jan 12 (149 visits) and Jan 19 (133) were below the usual 162, and Jan 23 had no visits at all. Per open day both weeks were close to normal. Other winters do not show the same dip: January 2025 was normal, January 2024 was low, January 2023 was high. January bookings on hand look low only because clients book about a week ahead. 315 regulars come due from Jan 4 to Jan 31 with nothing booked, but the same count on 12 past dates was 299 to 328. It is a normal month.

**Instead:** Change the card to the regulars who are already past their usual time (see groups.overdue_regulars_nothing_booked). It is true today and the agent can act on it now.

## Online booking

- 2,081 times a client stopped at the time step (one per client per 14 days, to Nov 30). 359 already had another visit booked. 639 booked nothing in 14 days. The 998 in the brief also counted clients who already had a visit booked.
- 617 of the 639 got MoeGo's text asking them to call. 316 had left outside 9 AM–5 PM.
- Not in the data: a day was saved in only 31 of 3,052 sessions. Never show which day they wanted. Why they left is not known. Some were only looking.
- 49% of the 6,428 online requests arrive outside 9 AM–5 PM.

## Peers

6.8% of visits leave with the next one booked. At Illinois salons of similar size the middle one is at 9.7%. Fair comparison: the 32 Illinois salons with 3,000 or more visits a year: they are closest to Liberty (8,445 visits). A quarter of those salons are at 6.5% or lower, so Liberty is below the middle, not at the bottom. Do not use 19.6% on the page: it is mostly much smaller salons.

## The slipping-away stories

- **Lori Lemme, Lucy (Sheepadoodle).** Came about every 9 weeks for a year. Last visit 2026-06-13, usual time 2026-08-15, nothing since: 121 days past on Dec 14. 8-week reminder sent 2026-08-08.
- **Colleen Novak, Murphy (Golden Doodle).** Came about every 6 weeks for a year. Last visit 2026-01-14, usual time 2026-02-24, nothing since: 293 days past on Dec 14. 8-week reminder sent 2026-03-11.
- **Lisa Shultz, Sophie (Mini Poodle Mix).** Came about every 8 weeks for a year. Last visit 2026-08-12, usual time 2026-10-07, nothing since: 68 days past on Dec 14. 8-week reminder sent 2026-10-07.

Lists for due this week, recurring invites, win back and recent leads are in `facts.json` under `lists`.

## Every number on the current page

| On screen | Old | New | Verdict | Note |
| --- | --- | --- | --- | --- |
| Average visit | $90 | $90.11, show $90 | same | Net sales ÷ finished visits, last 90 days. Whole year: $85.11 |
| Groomers | 9, and 3 bathers | 12 active people with client work; 9 of them mostly groom | same | MoeGo has no groomer or bather role. "Mostly groom" = at least half of their service lines since Sep 14 are grooms. Ask Nick |
| Client records; clients with a finished visit | 7,101; 5,317 | 7,102; 5,708 | changed | Active customer records; clients with a visit after our exclusions |
| Clients with a next visit | 284 | 285 | changed | A live booking after Dec 14 |
| Clients on a recurring schedule | 7 | 6 | changed | A future visit from a recurring schedule |
| Regulars | 649, about every 9 weeks | 1,137, about every 9 weeks | better version | New rule: 3+ visits in 12 months, one in the last 120 days. By the old rule (3+ in 6 months, no schedule) it is 636 |
| Regulars with nothing booked; with a next visit | 474; 175 | 904; 233 | better version | New regular rule. By the old rule: 462; 174 |
| Due with nothing booked, Dec 15–21; Dec 22–28 | 45; 46 | 46; 56 | changed | Regulars only. Any client with 2+ visits: 55; 71 |
| Lapsed clients | 768 = 184 + 237 + 347 | 745 = 116 + 336 + 293 | better version | Own-rhythm rule; 91–180, 181–365, 366–540 days. By the old 60–365 day band it is 933 |
| How lapsed clients can be reached | 405 texts, 229 email only, 134 neither | 367 texts, 34 email only, 344 neither | changed | See rules.can_text. Many more have no channel than before |
| Passed 90 days in 8 weeks; came back; not back | 293; 112; 181 | 97; 15; 82 | better version | Regulars who crossed their own lapsed line Oct 19 – Dec 13 |
| Rocket and Riggs on "slipping away" | invented owners | replace with lists.slipping_away | better version | Real clients |
| Rebook reminders that were not sent | 437 texts, 265 clients | 241 of 550 in the last 8 weeks got none | not supported | The log holds sent reminders only: 2 of 405 failed. New version: reached 8 weeks with nothing booked and no reminder |
| Not agreed to marketing texts; no channel; email only | 1,393; 519; 874 | 1,627; 1,478; 149 | changed | All clients with a visit, after exclusions |
| Built-in reminders; text campaigns; review requests (8 weeks) | 3,803; 1,324 to 1,047 clients; 639 | 3,489; 1,329 to 1,052 clients; 640 | changed | Appointment + rebook reminders; mass texts; review requests |
| Review requests answered; not answered; 5 stars | 173; 466; 166 | 173; 467; 166 | same | Oct 19 – Dec 13 |
| Leads, 8 weeks | 115: 40 booked, 43 never texted, 32 texted | 224: 127 booked, 45 never texted, 52 texted | changed | All new leads, not only the website form |
| Leads before 8 AM or after 6 PM | 39 of 115 | 65 of 224 | changed | Same rule |
| Wait for the first text | about 3 days | about 20 hours | not supported | Leads who did not book and got a staff text. The old figure mixed in people who had already booked |
| Leads by week | 13, 14, 15, 12, 22, 11, 9, 19 | 21, 27, 27, 24, 44, 23, 23, 35 | changed | Last 8 full weeks |
| Visits by week | 151, 142, 169, 154, 173, 165, 159, 189 | 151, 142, 169, 154, 173, 165, 159, 189 | same | Last 8 full weeks |
| Typical week | 163 visits, $14,670 | 163 visits, $14,529 | changed | 8-week average; dollars are now real net sales, not visits × $90 |
| Usual visits by weekday (Mon–Sun) | 23, 24, 22, 23, 25, 30, 22 | 23, 24, 22, 22.5, 25, 30, 22 | same | Middle value, 13 weeks |
| Next 7 days | 168 booked, $16,450, 12 openings | 167 booked, $16,320, about 15 openings | changed | See capacity |
| A full week; share booked | 180; 93% | 182; 92% | changed | See capacity |
| Dec 22–28 | 69 booked, 57 openings | 69 booked, about 60 openings | changed | See capacity |
| Openings on Dec 26, 27, 28 | 21 + 15 + 17 = 53 | 21 + 16 + 19 = 56 | better version | Filling at the normal pace. Say "still open", never "empty", and put no lost dollars on it |
| A full day (Tue to Mon) | 25, 24, 26, 27, 31, 23, 23 | 25, 24, 25, 27, 31, 24, 25 | changed | Busiest quarter of each weekday, 13 weeks |
| Dec 24 and 25 | Closed | Closed | same | No bookings in either year; groomers blocked the days |
| How far ahead clients book | 6 days | 7 days (last 13 weeks 6) | same | Middle value |
| Groomers with the most openings | Zoe, Alyssa, Vlad | leave out | not supported | Shifts do not say how many dogs each person takes, and it reads as a staff ranking |
| Pets that have passed away; tagged Unsubscribed | 42 clients; 1 | 43 clients; 373 unsubscribed | changed | All pets passed away; unsubscribed flag |
| Regulars with no next visit, dollars | $247,000 a year | at most $67,000; use $17,000 | better version | See baselines.cost_of_no_next_visit |

## Against the README

- Same: 8,445 finished visits, $718,725 net sales.
- Regulars: README 1,145, ours 1,137. We count trips, not appointments, so two appointments on one day count once. Then we leave out 2: 1 all pets passed away, 1 inactive.
- Nothing booked: README 926, ours 904. README misses clients whose only booking was on Dec 15 and was already finished when the data was exported. They did have a booking on Dec 14. That alone makes it 911.
- Lapsed: README 787, 785 with that fix, 769 after our exclusions, ours 745. We use each client's last 6 gaps for their rhythm, README uses all years.

## Ask Nick

1. Do all clients really get the same 8-week reminder, or does the front desk change it for some?
2. Does the front desk phone new leads? Calls from the shop are not in the data.
3. Is the shop closed on December 24 and 25, and January 1?
4. About 24 to 31 visits: is that a full day?
5. When someone online finds no time, is it usually a full day or a full groomer?
6. Is he fine with real client names on his own screen?

Ask MoeGo: does the 8-week reminder really skip clients with no marketing channel since about March? The data suggests it, nothing confirms it.
