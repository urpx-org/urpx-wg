---
id: minutesurpx20261208
title: "URPX Working Group #021 minutes (2026-12-08)"
desc: "Draft minutes for the 2026-12-08 working-group meeting, prepared from the agenda before the meeting: the open vocabulary pull requests and the four that merge, the unit corrections and the unit multiplier and time unit questions, follow-ups from #020, the Green Button mapping and the scenario cost model session, open roles, and the next meeting on 2027-01-05. Bracketed text marks what the meeting itself must fill in. Draft for the chair to complete after the meeting and publish to urpx-org/urpx-wg."
updated: 1796688000000
created: 1796688000000
author: "Draft for the chair to review + publish"
---

# Utility Rate Plan Exchange (URPX) Working Group Meeting \#021

#### Date: 2026-12-08 11.30AM US ET (8.30AM US PT)

**Attendees:** [names, organizations]
**Notetaker:** [summary from the recording transcription]

## Meeting Notes

### 1. Welcome and introductions

[New members and what they are building; omit the section if there were none.]

### 2. Open pull requests

The chair gave a brief report on Don Jackson's seven open pull requests and checked in on those still open.

- **Regeneration workflow (#88).** Pins the regeneration workflow runner, so the data dictionary on the site keeps regenerating when the ontology or shapes change. [Merged at the meeting.]
- **Multi-valued price and applicability properties (#70).** Documentation stating that multiple `basedOnPrice` and `applicableTo` values are alternatives. [Merged at the meeting.]
- **Holiday observance (#77).** A Monday-if-Sunday observance rule, reviewed at #020. [Merged at the meeting.]
- **Days of the week on a time bracket (#71).** Days carried as ISO 8601 integers 1 to 7, with the day names as documentation. [State: merged, or merges once the numeric form change is in.]
- **Bound offsets on a service bracket (#80).** [Discussion: the design points the room raised.]
- **Value expressions with minimum and maximum (#76).** [Status of the edge-case testing, and who is testing.]
- **Scenario cost model (#72).** Held for the working session in section 4.

**Units.** The chair proposed corrections and additions to the units of measure, coming as one pull request: `kVAr` and `VAr` as units of reactive power, `kVAh`, `MVAh` and `VAh` as units of apparent energy, and new units for length, steam, chilled water, horsepower, irrigation water and reactive power. These are additive changes and a patch release under the versioning table. [Whether the room asked for other changes in the release.]

**Unit multiplier and time units.** [The room's view on re-introducing an optional unit multiplier aligned with CIM and Green Button, given that `kWh`, `MWh` and `mcf` carry the prefix already, and on whether the interval on a metric specification serves tariffs billed by the day or month, with `year` the only time unit.]

### 3. Follow-ups from #020

- **Pull-request and branching practice, and continuous integration.** [Blade Chapman and Don Coffin: proposals, or timing.]
- **Billing-cycle and international-modeling gaps.** [Don Coffin: the issues he filed; discussion of #85, #86 and #87.]
- **Volume test.** [Will Blanchard: result so far.]
- **A test rate plan.** [Adam Morse: status.]

### 4. Working sessions

**Green Button mapping.** The chair and Don Coffin met briefly on a basic mapping that lets one customer's Green Button data be priced against one URPX rate plan, and will reschedule to continue. [Status, and the date if one was set.]

**Scenario cost model.** [Date for the working session for #72 and who is in the room.]

### 5. Roles we are looking to fill

The openings stand: a co-maintainer and co-chair, approvers, and a lead for the OpenSSF badge effort. [Any volunteers.]

### 6. Other business and next meeting

[Other business.]

**Next meeting:** 2027-01-05.

## Action Items

| Owner | PR | Issue | Action |
| :---- | :---- | :---- | :---- |
| Klaartje | [#71](https://github.com/urpx-org/urpx/pull/71) |  | [Merge once the numeric ISO 8601 form is in, if not done at the meeting] |
| Klaartje |  |  | [Open the pull request with the unit corrections and additions] |
| Klaartje | [#72](https://github.com/urpx-org/urpx/pull/72) |  | [Schedule the scenario cost model working session] |
| Klaartje |  |  | [Reschedule the Green Button mapping session with Don Coffin] |
| [Others] |  |  | [From the follow-ups and discussion] |
