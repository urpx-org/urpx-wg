---
id: minutesurpx20261110
title: "URPX Working Group #020 minutes (2026-11-10)"
desc: "Minutes of the 2026-11-10 working-group meeting: a new member introduction, the open vocabulary pull requests reviewed together, the community data sandbox and early modeling gaps found in Georgia and Canada rate plans, the scenario cost model and Green Button mapping, open roles and the OpenSSF badge, and a discussion of repository workflow and continuous integration. Draft for the chair to review and publish to urpx-org/urpx-wg."
updated: 1794700800000
created: 1794700800000
author: "Draft for the chair to review + publish"
---

# Utility Rate Plan Exchange (URPX) Working Group Meeting \#020

#### Date: 2026-11-10 11.30AM US ET (8.30AM US PT)

**Attendees:** Klaartje De Schepper (Flux Tailor LLC, chair), Don Coffin (Green Button Alliance), Don Jackson (DCJ, individual contributor), Will Blanchard (WatthShift), Blade Chapman (Apple Inc.), Adam Morse (individual contributor)
**Notetaker:** summary from the recording transcription

## Meeting Notes

### 1. Welcome and introductions

Will Blanchard joined for the first time. He has worked in residential behind-the-meter energy for a number of years, including a stretch as a thermostat product manager working with Genability data, and has spent the past year building a rate database at WatthShift because the team could not find an existing solution that fit their needs. He offered to help where he can. The chair reintroduced the regular participants for the new member: Don Coffin, who represents the Green Button Alliance and brings deep domain and standards-implementation expertise and is a longtime collaborator; Don Jackson, who participates individually and works on real-time pricing data; and Blade Chapman, who joins from Apple and works with rate plan data. The chair noted an idea to start a short member directory so introductions can be recorded for later reference.

### 2. Open pull requests

The group reviewed Don Jackson's open pull requests together, working from the top of the list.

- **Days of the week on a time bracket (#71).** Agreed at the previous meeting to use numeric ISO 8601 day values, with the labels carrying the day names. The chair has a few finishing notes to add to the pull request and will then merge it; Don Jackson confirmed he is ready for that.
- **Holiday observance (#77).** Don Jackson confirmed this one is straightforward. The chair explained its value: rather than shipping a static list of holiday dates, the rate plan carries the observance rules, such as a holiday falling on a Sunday being observed on the following Monday, so an implementer can generate the correct dates for any year and area. Holiday rules matter for accuracy because residential holiday usage runs high. Ready to merge.
- **Value expressions with minimum and maximum (#76).** The largest change, and the one the group spent most time on. It extends value expressions, previously used for eligibility, to metric inputs, so that a threshold or bound can be defined by a formula rather than a static value, and the calculation logic becomes machine-readable instead of being buried in the text of a tariff-book PDF. The chair walked a worked example built from a low-income discount case, showing the calculation method, the reuse of the existing left-operand and right-operand expression elements, and a calculation formula held as a human-readable string that the implementer evaluates. Blade Chapman confirmed his reading that the expression is not written in a formal language, and that it is up to the implementer to accumulate and evaluate it. Don Jackson gave a candid framing: every declarative model eventually meets cases that really need code, and this pull request covers the value-expression primitives he needed for the specific tariffs he was modeling, so someone with a deeper view of URPX should judge whether the design is sound and complete. The chair agreed to review it more deeply and to generate more examples, and the group agreed the design needs testing against harder edge cases before it is adopted; it stays open as a pull request in the meantime.
  - Will Blanchard offered to point Don Jackson at the handful of utilities that together cover most of the complex cases, as both candidates and validation data: California for low-income and baseline discounting across climate zones, Arizona for residential demand charges overlapping with time-of-use, and Illinois for hourly market-driven residential plans. The chair also proposed a short public post to invite the wider implementer community to send in their most complex edge cases, to broaden the dataset. The chair suggested Don Jackson and Will Blanchard collaborate through the urpx-dev development repository's task mechanism.
- **Scenario cost model (#72).** Held rather than merged, pending a dedicated discussion (see section 4). The open design question is whether the reference to a rate plan modifier belongs at the scenario-cost-model level or whether a modifier is part of a scenario directly, and how a scenario connects to actual customer data. The scenario concept today is deliberately basic, carrying a service point and a customer profile with a rate plan and modifier, and the group may nest the rate plan and modifier further. Will Blanchard asked how the model handles unbundled distribution and community-choice-aggregation splits; the chair explained that URPX models the supply portion as a separate, adjacent rate plan that refers to its base distribution rate plan, with each stating the utility's role, rather than treating supply as a modifier. The example under discussion was a discount modifier referring to a specific profile alternative within a rate plan, which carries its own eligibility qualifications.
- **Regeneration workflow (#88).** A housekeeping change to pin the regeneration workflow runner, which the chair judged ready to merge and thanked Don Jackson for. It matters because the data dictionary on the site regenerates automatically whenever the ontology or shapes change, so that workflow needs to keep running.
- **Newer pull requests (#80 and others).** A pull request adding bound offsets on a service bracket (#80) arrived since the previous meeting, along with other newer items the chair had not yet reviewed. Rather than review them live, the group agreed to carry them to the next meeting.

### 3. Contribute a rate plan

The community data sandbox is the place to deposit a rate plan transcribed into URPX, validated automatically for conformance. The chair asked Will Blanchard to volume-test the ontology and shape validation against a selection of the rate plans he has already transcribed, to see how much is transformable, as a useful stress test and a sandbox contribution.

Don Coffin reported modeling work he did a few weeks ago against Georgia municipal, cooperative and investor-owned utility plans, which surfaced several potential gaps. The treatment of the billing cycle is unclear: a change described as taking effect on the next billing is really tied to the customer's own billing cycle, which in the cases he tried fell on the 16th within a zip-code area rather than on the first or fifteenth. He also found that Ontario, Canada cannot be represented at all, because it is a centralized provincial system rather than a structure of individual utilities; the chair noted URPX was intended to support international use and wants to look into it. Don Coffin also flagged a possible copyright restriction on Canadian rate codes stemming from Crown copyright, which he believes can be worked around but which is not yet resolved; the chair asked that no Canadian rate plans be added until the question is settled. Don Coffin will locate and share the issues he filed. Separately, he noted that a sandbox validation gate currently rejects a rate plan that references terms defined in other rate plans, which Georgia relies on heavily; the chair wants to relax that gate so the example can be contributed, while Don Coffin cautioned that loosening it risks hiding a genuine modeling gap.

Adam Morse has been getting familiar with the architecture and the repositories and wants to develop a test rate plan and run it through the sandbox gate. He looked at the PG&E E-ELEC submission and found it overwhelming to navigate, and asked whether a helper tool exists to explore a rate plan. The chair pointed to collapsible JSON-LD viewers and the generated data dictionary, which Adam praised for letting him find what he needs quickly, and noted that the group has no simple shared helper tool yet and that she would like to build one. The chair added Adam Morse to the URPX Committers team during the meeting.

### 4. Scenario cost model

The scenario cost model needs a dedicated working session with worked examples, because it is where URPX meets customer-data standards, which is also why the API shape is still open. The chair and Don Coffin have begun the Green Button to URPX mapping, and the chair asked Don Coffin for his availability to continue it. Don Coffin will check his schedule and propose times; if they cannot meet soon, the chair will advance the mapping on her own. The design questions raised under pull request #72, where the modifier reference lives, how far to nest the rate plan and modifier under a scenario, and how a scenario refers to real customer data, carry into that working session.

### 5. Roles we are looking to fill

The chair repeated that the administrative and pull-request work currently falls to her alone, which keeps maintenance thin, and that the group needs support on both fronts as it grows. The standing openings are a co-maintainer and co-chair to carry administrative work such as agendas and minutes, approvers who review and merge pull requests, and a lead for the OpenSSF Best Practices badge effort. On the badge, the chair's view is that URPX already meets many of the requirements and that completing it is a matter of finishing touches and following up with the OpenSSF program; it supports the group's progression through the LF Energy standards stages and the longer-term goal of an internationally ratified standard.

### 6. Growing the group

Time ran short on a dedicated outreach discussion. The main concrete idea raised was the public post inviting the implementer community to contribute their most complex rate plan edge cases, which doubles as outreach and as a way to broaden the validation dataset. The chair plans to post to her utility-data network to encourage submissions.

### 7. Other business and next meeting

**Repositories.** At Don Coffin's request, the chair walked through the repositories: the working-group repository for administration, the main standard repository, the staging and production website repositories, the data sandbox for dataset contributions, and the development repository, which holds the group's tasks, specifications, reports, decisions and shared assets in a lightweight working structure with a README explaining each folder. Members can add reports, specifications and tasks there, working with an LLM where helpful.

**Workflow and continuous integration.** The chair proposed treating the development repository more like a shared drive, committing directly to the main branch without pull requests to reduce review overhead. Don Coffin disagreed, warning that concurrent work committed straight to one branch produces conflicts that are hard to untangle. Blade Chapman offered a middle ground that the group liked: keep pull requests and branches as an organizing tool and a reference point, since a pull request can hold detail and be linked, but drop the requirement for approvals in the development repository, with each author responsible for resolving conflicts on their own pull request; and adopt trunk-based development with squashed commits, so each change on the main branch represents a single idea and the history stays legible. Don Coffin noted the trade-off that squashing can lose the record when fixing one branch surfaces other problems, and took no firm position. Don Coffin also asked about continuous-integration gates; the chair strongly agreed she wants to strengthen continuous integration across the repositories, which is minimal today, and Don Coffin noted such gates are not difficult to set up with GitHub Actions, can run a submission in a sandbox to catch unintended breakage, and can enforce formatting. The chair asked Don Coffin and Blade Chapman to bring concrete proposals on pull-request and branching practice and continuous integration for the development and main repositories to the next meeting.

**Issue tracking.** Don Coffin noted he has issues filed across several repositories and that the development repository has pull requests but no issues. The chair will consider whether to keep issues per repository or consolidate them in one place and asked Don Coffin for his view.

**Agendas.** The chair committed to sending the agenda earlier before the next meeting, so members can review the material and prepare before discussion.

**Visualization.** The group discussed how to visualize URPX, since as the chair noted it is a true network rather than a hierarchy, which makes crossing edges unavoidable and forces a choice of subgraph for any readable diagram. The chair showed the existing GraphViz-generated static diagrams and templates in the staging repository and a large draft poster of the whole model, and invited Adam Morse, who is interested in visualization, to contribute diagrams/visualization tools.

**Next meeting:** 2026-12-08.

## Action Items

| Owner | PR | Issue | Action |
| :---- | :---- | :---- | :---- |
| Adam Morse |  |  | Develop a test rate plan and run it through the sandbox gate; contribute visualizations if interested |
| Blade Chapman, Don Coffin |  |  | Bring proposals on pull-request and branching practice and continuous integration to the next meeting |
| Don Coffin |  |  | Locate and share the issues filed on the billing-cycle and international-modeling gaps |
| Don Coffin |  |  | Propose availability for the Green Button mapping working session |
| Don Jackson | [#76](https://github.com/urpx-org/urpx/pull/76) |  | Test the value-expression design against harder edge cases and flesh out the proposal, with Will Blanchard via urpx-dev |
| Will Blanchard | [#76](https://github.com/urpx-org/urpx/pull/76) |  | Point Don Jackson at the utilities with the most complex cases (California, Arizona, Illinois) as candidates and validation data |
| Will Blanchard |  |  | Volume-test the ontology and shape validation against a selection of transcribed rate plans; contribute to the sandbox |
| Klaartje | [#71](https://github.com/urpx-org/urpx/pull/71) |  | Add the finishing notes and merge, with numeric ISO 8601 day values |
| Klaartje | [#72](https://github.com/urpx-org/urpx/pull/72) |  | Schedule the dedicated scenario cost model working session |
| Klaartje | [#76](https://github.com/urpx-org/urpx/pull/76) |  | Review the value expressions more deeply and generate more examples before adopting the design |
| Klaartje | [#77](https://github.com/urpx-org/urpx/pull/77) |  | Merge the holiday observance change |
| Klaartje | [#88](https://github.com/urpx-org/urpx/pull/88) |  | Merge the regeneration-workflow-runner pin |
| Klaartje |  |  | Draft a public post inviting the implementer community to submit complex rate plan edge cases |
| Klaartje |  |  | Look into the billing-cycle gap and international support; hold Canadian rate plans until the copyright question is resolved |
| Klaartje |  |  | Relax the sandbox gate that rejects a rate plan referencing terms in other rate plans, so the Georgia example can be contributed |
| Klaartje |  |  | Decide whether to track issues per repository or in one place (Don Coffin to advise) |
| Klaartje |  |  | Schedule the Green Button mapping working session once Don Coffin proposes times |
| Klaartje |  |  | Send the next agenda earlier so members can prepare |
| Klaartje |  |  | Added Adam Morse to the URPX Committers team (done) |
