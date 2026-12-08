---
id: agendaurpx20261208
title: "URPX Working Group agenda, 2026-12-08 (#021)"
desc: "Draft agenda for meeting #021: a brief report on the open vocabulary pull requests and a check-in on those still open, the chair's widened list of unit corrections and a discussion of unit multipliers and time units, status check-ins on the follow-ups from #020, the Green Button mapping status and the scenario cost model working session, the roles the group is looking to fill, and the next meeting on 2027-01-05. Draft for the chair to review and publish to urpx-org/urpx-wg."
updated: 1796688000000
created: 1796688000000
author: "Draft for the chair to review + publish"
---

# Utility Rate Plan Exchange (URPX) Working Group Meeting \#021

#### Date: 2026-12-08 11.30AM US ET (8.30AM US PT)

_This agenda is built around contribution. Most items end with one small, concrete thing you can do, in the meeting or after._

## Agenda

| nr | What | Topics | Who | Time |
| :---- | :---- | :---- | :---- | :---- |
| 1 | Welcome and introductions | New members; what you are building; where you would like to contribute | Klaartje, All | 5 min |
| 2 | Open pull requests | Don Jackson's open vocabulary pull requests: a brief report on what has been done, and a check-in on those still open | Klaartje, Don Jackson, All | 30 min |
| 3 | Follow-ups from #020 | Pull-request, branching and continuous-integration proposals; filed issues; the volume test; a test rate plan | Blade Chapman, Don Coffin, Will Blanchard, Adam Morse | 9 min |
| 4 | Working sessions | Green Button mapping; the scenario cost model session | Klaartje, Don Coffin, All | 8 min |
| 5 | Roles we are looking to fill | Co-maintainer, co-chair, approvers, the OpenSSF badge effort | Klaartje, All | 3 min |
| 6 | Other business and next meeting | Any other business; next meeting date | Klaartje, All | 5 min |

---

### 1. Welcome and introductions

Anyone joining for the first time is welcome to say hello, how they found URPX, what they are building, and where they would like to contribute.

### 2. Open pull requests

Don Jackson has seven open pull requests against [`urpx`](https://github.com/urpx-org/urpx). The pull requests are not reviewed in this meeting. The chair gives a brief report on what has been done on them, and checks in on the ones still open.

| Pull request | What it changes | Merged at meeting time |
| :---- | :---- | :---- |
| [#88](https://github.com/urpx-org/urpx/pull/88) | Pin the regeneration workflow runner | Yes |
| [#70](https://github.com/urpx-org/urpx/pull/70) | Documentation: multi-valued `basedOnPrice` and `applicableTo` values are alternatives | Yes |
| [#77](https://github.com/urpx-org/urpx/pull/77) | A Monday-if-Sunday holiday observance rule | Yes |
| [#71](https://github.com/urpx-org/urpx/pull/71) | Days of the week on a time bracket | No, merged once its numeric form change is made |
| [#80](https://github.com/urpx-org/urpx/pull/80) | Bound offsets on a service bracket | No, discussed in the meeting |
| [#76](https://github.com/urpx-org/urpx/pull/76) | Value expressions with minimum and maximum, for formula-defined thresholds and bounds | No, discussed in the meeting |
| [#72](https://github.com/urpx-org/urpx/pull/72) | A scenario cost model naming the modifier versions and profile alternatives it prices under | No, held for the working session in item 4 |

Pull requests #80, #76 and #72 are discussed in this meeting. #88, #70 and #77 are merged at the meeting. #71 is merged after its numeric form change.

Under the pre-1.0 versioning table in the [README](https://github.com/urpx-org/urpx#versioning-scheme), additive changes are a patch release.

#### Small corrections proposed by the chair

- **Corrected definitions.** `kVAr` and `VAr` are units of reactive power, and `kVAh`, `MVAh` and `VAh` are units of apparent energy. The definitions currently describe all five as reactive energy.
- **New units of measure.** `foot` and `meter`; thousand pounds for steam, written `Mlb` in tariffs; ton-hour and ton of refrigeration for chilled water; horsepower; acre-foot and megaliter; `MVAr` and `MVArh`.
- **Small label and note additions** that help a reader starting from tariff wording find the intended term.

These corrections and additions are additive changes, coming as one pull request for review.

**Changes for a new release.** The corrections and additions above are additive, so under the versioning table they make a patch release, and the updated ontology is published in that release. The chair asks the room whether any other changes should be included in it. Name any change in the meeting or after it.

#### Units and multipliers

Two questions for the room, alongside the unit corrections above.

First, whether URPX should re-introduce an optional unit multiplier, the way the IEC Common Information Model (CIM) and Green Button pair a unit of measure with a power-of-ten multiplier. URPX units such as `kWh`, `MWh` and `mcf` already carry the prefix built in, so an optional multiplier would give two ways to express one quantity.

Second, URPX states a per-day or per-month basis through the interval on a metric specification, and has only `year` as a time unit. Does that serve implementers working from tariffs billed by the day or the month?

### 3. Follow-ups from #020

A short check-in on the items members took away from the last meeting.

- **Pull-request and branching practice, and continuous integration.** At #020 the group discussed keeping pull requests and branches in the development repository without requiring approvals, trunk-based development with squashed commits, and stronger continuous-integration gates. Blade Chapman and Don Coffin were asked to bring proposals for the development and main repositories.
- **Billing-cycle and international-modeling gaps.** Don Coffin was going to locate and share the issues he filed on these. He also has three open issues on [`urpx`](https://github.com/urpx-org/urpx/issues): [#85](https://github.com/urpx-org/urpx/issues/85), [#86](https://github.com/urpx-org/urpx/issues/86) and [#87](https://github.com/urpx-org/urpx/issues/87).
- **Volume test.** Will Blanchard was asked to run the ontology and shape validation against a selection of the rate plans he has already transcribed, to see how much is transformable.
- **A test rate plan.** Adam Morse planned to develop a test rate plan and run it through the sandbox gate.

**One thing you can do:** read one of the three open issues and add what you know from the rate plans you work with.

### 4. Working sessions

**Green Button mapping.** Klaartje and Don Coffin met briefly on a basic mapping that lets one customer's Green Button data be priced against one URPX rate plan, and will reschedule to continue the work. A short report on where it stands.

**Scenario cost model.** Pull request #72 is held for a dedicated working session with worked examples. The design questions from #020 carry into it: where the reference to a rate plan modifier lives, how far to nest the rate plan and modifier under a scenario, and how a scenario refers to real customer data. We will look for a date and confirm who should be in the room.

**One thing you can do:** if cost modelling or customer data is your area, say so, and we will make sure the session suits you.

### 5. Roles we are looking to fill

The openings from the last meetings stand:

- **Co-maintainer and co-chair** to carry administrative work, such as agendas and minutes, so the chair can focus on the vocabulary itself.
- **Approvers** who review pull requests and merge them. Opening a pull request is already open to every member; merging is held by a small group that needs to grow.
- **A lead for the OpenSSF badge effort**, which LF Energy's mentoring program can support, and which moves URPX toward its next project stage.

**One thing you can do:** if any of these fits the time you have, tell the chair, in the meeting or by email.

### 6. Other business and next meeting

Any other business. The next meeting is 2027-01-05.
