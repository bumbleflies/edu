# Camp „Zwischen den Jahren" — product, operations and progress

**One prototype day** of robotics in the Christmas holidays. It is small enough
for one small team to run and it feeds the January cohorts. The minute-by-minute
schedule and the printed runbook are produced separately. This file says what
the camp *is*, what has to be true before it runs, and how far along each item
is.

> **Decision 2026-11-01:** cut from three mornings (28–30 Dec, €99) to **one
> day** as a prototype. One morning is easier to place in a venue, needs no
> overnight storage, and tests demand before committing to a multi-day format.
> The day itself is fixed by whichever venue says yes first.

> **Status 2026-12-03 — this window is off.** The organisation did not fit into
> the remaining four weeks, so the camp is deferred, not cancelled: both venue
> answers are in, and the one venue that said yes has known terms (see
> [St. Marien offer](#venue-offer-st-marien-minden-2026-11-27)). Re-running the
> day in the next holiday window is a phone call, not a venue search.

## Progress tracker

Status: ⬜ open · 🟡 in progress · ✅ done · ❌ dropped. Update the row, the
date and the note in the same edit. The **Due** column is the latest date that
still keeps the camp on schedule.

| # | Item | Owner | Due | Status | Note |
|---|---|---|---|---|---|
| 1 | Room: Bürgerhaus Porta (0571 39843737) | Christian | 2026-11-02 | 🟡 | Email sent 2026-11-01; follow up by phone Mon 2 Nov |
| 2 | Room: St. Marien Minden (0571 8290816, Mo 10–12) | Christian | 2026-11-02 | 🟡 | **Offered 2026-11-27**, both halls, all five questions answered — see the offer section below. Not signed: we deferred the window on 2026-12-03 |
| 3 | Room: BÜZ Kulturzentrum (0571 23939, Tue 9–13) | Christian | 2026-11-03 | ❌ | **Declined 2026-11-05** (Petra Süzer, Geschäftsführung): the house is closed between Christmas and New Year. Not a price or fit problem — do not re-ask for this window |
| 4 | Room: fallback, sports-club room or Diakonie e-werk Raum Hille (€249 per half day) | Christian | 2026-11-10 | ⬜ | Only if 1–3 fail |
| 5 | Room confirmed **in writing**, all five venue questions answered | Christian | 2026-11-13 | ⬜ | Blocked by the deferred window. Answer set for St. Marien is complete; only the Nutzungsvertrag and the date are missing |
| 5a | Veranstalterhaftpflicht for the day | Christian | before signing | ⬜ | St. Marien puts full liability on the tenant — confirm our policy covers a supervised children's activity off our own premises |
| 6 | Erweitertes Führungszeugnis, Christian | Christian | apply by 2026-11-06 | 🟡 | Online application OLAF-0004419845 filled in, **payment stuck** (portal: payment already started). Retry after the session expires; letter in Drive Jobs/edu |
| 7 | Erweitertes Führungszeugnis, second adult | — | — | ❌ | Removed for now (2026-11-01); reopen when a second adult is named |
| 8 | Erste-Hilfe-Kurs valid on the day, Christian | Christian | book by 2026-11-15 | ⬜ | 2–4 weeks to get a place |
| 9 | Repo: set `startDate` = `endDate` and the venue in `courses.json` (+ `camps.test.ts`) | — | after #5 | ⬜ | One-day format and €39 are already in the data |
| 10 | pretix: re-sync event (`setup-pretix.mjs`), replace `location: "TBA"` | — | after #9 | ⬜ | |
| 11 | pretix: enable a payment provider (manual, no API) | Christian | after #10 | ⬜ | Event cannot take money until done |
| 12 | BuT question live, Kostenbescheinigung template ready | — | after #10 | ⬜ | See [`bildung-und-teilhabe.md`](./bildung-und-teilhabe.md) |
| 12a | Website announcement `/robotik-tag` + `/en/robotics-day`, homepage teaser | Christian | 2026-11-06 | ✅ | Live since 2026-11-01 (PR #129, edu 0.22.0); linked from the three venue email drafts. **Stale since 2026-12-03:** the page still advertises 28–30 Dec and a "Raum gesucht" section — needs a "new date in planning" state or a takedown |
| 13 | Announce: flyer, social posts, Ferienpass/zdi contacts | — | 2026-11-30 | ⬜ | Four weeks of selling before Christmas |
| 14 | Run the day + film the showcase | both | the day | ⬜ | |
| 15 | Debrief: attendance, January conversions, repeat as 3 days? | Christian | 2027-01-08 | ⬜ | |

## The product

| | |
|---|---|
| Name (de) | Robotik-Tag zwischen den Jahren |
| Name (en) | Between the Years — Robotics Day |
| Date | ~~one of Mon 28 / Tue 29 / Wed 30 December 2026~~ — **window dropped 2026-12-03**; the next holiday window sets the date |
| Time | 10:00 – 14:00 (4 contact hours) |
| Ages | 8 – 12 |
| Places | **12** |
| Price | **€39** |
| Staff | 2 adults |
| Hardware | 8 mbot2 robots, pairs share during build phases |
| Booking | pretix event `zwischen-den-jahren` |

Data lives in `src/data/courses.json` under `camps`, and `src/lib/camps.test.ts`
pins every number. Until a venue is signed the entry has `dateOptions`
instead of a `startDate`; `setup-pretix.mjs` skips it and the website shows
the three candidate days. Change the data and the test together.

## Why this window

NRW Christmas holidays run **Wed 23 December 2026 – Wed 6 January 2027**. Inside
that window, 28–30 December is uncontested. The city's Ferienspiele run at
Easter, in summer and in autumn, but not between the years. Parents are on
holiday, the children are bored by day four, and nobody else runs a paid
programme.

It is also the cheapest possible marketing for January: twelve families who have
already met us, seen the robots, and watched their child present something.

## Economics

| | |
|---|---|
| Revenue (12 × €39) | €468 |
| Room (one morning) | €130 St. Marien small hall, incl. heating (€250 large hall) + €100 refundable deposit; €249 for the e-werk fallback |
| Materials, printing | ~€30 |
| **Contribution before staff** | **~€290 – 380** (~€190 with the fallback room) |

The prototype is not meant to make money. It is judged on two numbers: **was it
full**, and **how many families book a January course**. If the day sells out
quickly, the three-day format (€99) is the next step for Easter or 2027.

## Room requirements

School rooms and the Haus der Bildung are out: Minden's Benutzungsordnung
excludes school holidays, and nobody holds a caretaker's key between Christmas
and New Year. The camp needs a **year-round venue** — a Bürgerhaus, a parish
hall or a clubhouse. Candidates and contacts are in
[`market-research-porta-minden.md`](./market-research-porta-minden.md#who-to-call--verified-october-2026).

Ask for **any one of 28/29/30 December**, 09:30–14:30 (setup and teardown
included). Flexibility on the date is the strongest thing we have to offer.

### Five questions for any venue

Ask all five on the phone, then confirm by email:

1. **Is the room heated** on that day, or is the building in holiday shutdown?
2. **Eight usable sockets**, or may we bring power strips, and how many circuits?
3. **Tables and chairs** for 12 children plus two adults, in groups of two.
4. **Whose liability insurance** covers a supervised children's activity run by
   us on their premises?
5. **Who holds the key**, and can parents come into the room at 13:30 for the
   showcase?

### Venue offer: St. Marien Minden (2026-11-27)

Answer from the Gemeindebüro (i.A. Friederike Kirchhoff; request went to
`marien.buero@…`, phone 0571 8290816). It is a priced offer that answered all
five questions in substance, in one mail — by far the best venue response we
have.

| | |
|---|---|
| Days | any of 28 / 29 / 30 Dec 2026, building definitely heated |
| Small hall | **€130**, incl. heating flat rate — sufficient for 12 children + 2 adults |
| Large hall | **€250**, incl. heating flat rate — 4 sockets |
| Deposit | **€100**, refunded on proper handover |
| Sockets | 2 in the small hall, 4 in the large one; power strips explicitly allowed |
| Furniture | tables and chairs for 12 + 2, and room for the parents' showcase |
| Liability | **the tenant carries full liability**; a Nutzungsvertrag is signed before use |
| Viewing | with Küsterin **Frau Vogel**, Mon/Wed/Thu/Fri 08:00–12:00 (0571 8290816) |

Consequences for the runbook: the small hall fits the group but gives us two
sockets, so two or three power strips go in the kit and we check which circuit
they land on — the mBot2 charge over USB, so current is not the problem, cable
across a walking path is. "Tenant carries full liability" puts first aid,
supervision ratios and the Veranstalterhaftpflicht squarely on us.

## The showcase

13:30, parents and grandparents in the room. Each pair demonstrates what its
robot does. Film it: the footage is the cheapest content we will get all year,
and it is the moment the January booking conversation happens.

## Log

- **2026-11-01** — Format cut to one prototype day at €39 / 12 places. No venue
  contacted yet. Email drafts for Bürgerhaus Porta, St. Marien and BÜZ prepared
  in Gmail, to be sent after the phone calls. Website announcement
  `/robotik-tag` + `/en/robotics-day` merged (PR #129) and released as edu
  0.22.0 (one-day data, €39, reservation by email, "Raum gesucht" section).
- **2026-11-01** — Background-check request letter for Christian signed and
  filed in Drive (Jobs/edu). It describes the ongoing course series (ages
  8–14, starting December 2026), not just the Robotik-Tag, so one certificate
  covers the whole series. Second adult removed from the plan for now.
- **2026-11-01** — Applied online at fuehrungszeugnis.bund.de (erweitert,
  letter attached). Application OLAF-0004419845 hung at the card-payment
  handover; the portal now reports a payment as already started, but no card
  details were entered, so nothing was charged. Next: check the BundID mailbox,
  wait for the payment session to expire, then retry with pop-ups allowed. If
  it fails again, contact the Bundesamt für Justiz quoting OLAF-0004419845 and
  the abandoned OLAF-0004419747.
- **2026-11-01** — Room requests emailed to Bürgerhaus Porta, St. Marien and
  BÜZ (any of 28/29/30 Dec, 09:30–14:30, the five venue questions, link to
  the announcement page). The links in the emails went out as Google redirect
  URLs (the Gmail connector rewrites them); they still lead to the page. Next:
  phone follow-ups Mon 2 Nov (Bürgerhaus, St. Marien) and Tue 3 Nov (BÜZ).
- **2026-11-05** — **BÜZ Kulturzentrum declined** (Petra Süzer,
  petra.suezer@buezminden.de): "Leider haben wir zwischen Weihnachten und
  Neujahr geschlossen." Wishes us luck finding a room. This is a holiday
  shutdown, not a judgement on the offer — BÜZ stays a candidate for term
  courses during school time. With BÜZ out, the camp rests on Bürgerhaus Porta
  (#1), St. Marien (#2) and the fallback tier (#4); both of the first two are
  past their follow-up date and need a call now.
- **2026-11-27** — **St. Marien said yes.** The Gemeindebüro (delayed by
  holidays) offered both halls on any of the three days, heated: small hall
  €130, large hall €250, each incl. heating flat rate, plus a €100 deposit. 2
  sockets in the small hall, 4 in the large one, power strips allowed; tables
  and chairs for 12 + 2 and space for the showcase; tenant carries full
  liability under a Nutzungsvertrag. Viewing with Küsterin Frau Vogel,
  Mon/Wed/Thu/Fri 08:00–12:00. Full terms in the offer section above (#2).
- **2026-12-03** — **The 28–30 Dec 2026 window is dropped.** Four weeks to
  venue contract, insurance, certificate, first-aid course, booking setup and
  four weeks of selling was not realistic, so we told St. Marien we cannot run
  the window and will come back with a new date. Nothing is cancelled: the
  format, the data and the venue terms all stand, and St. Marien is the
  first call for Easter or Christmas 2027. Before re-booking: #5a
  (Veranstalterhaftpflicht) and #6/#8 (certificate, first-aid) should be done,
  so the venue date is the last thing fixed, not the first.
