---
title: "Six years to GDHF Bangkok: digital health is on FHIR and ready to build"
date: 2026-12-10
author: "Fred Hersch"
category: "Events"
badge: "GDHF 2026"
summary: >-
  Notes from Convergence Bangkok, our Friday morning OHS-SF session, demo videos from FHIR Foundations and OHS Player, and what the AI Commons workshop told us about evaluating health AI.
cover: cover.jpg
coverAlt: "OHS Software Foundation team and panelists gathered in front of the stage at GDHF 2026 in Bangkok"
shortTitle: "GDHF 2026 Bangkok notes"
readMore: "Read the recap"
draft: false
---

**I have been going to the Global Digital Health Forum for six years, and GDHF 2026 in Bangkok felt different from earlier conferences.** For a long time, talks about open standards like [HL7 FHIR](https://fhir.org/) stayed on slide decks while production country systems lagged behind. In Bangkok, nobody was debating whether to use FHIR. Country teams, implementers, and engineering partners spent the week comparing notes on how to run, govern, and pay for standards-based systems over the long haul.

That practical turn is why we are establishing the [Open Health Stack Software Foundation (OHS-SF)](/foundation.html) at the Linux Foundation: to give the ecosystem a neutral, community-run home for open building blocks so every country and implementer does not have to build the same plumbing from scratch.

## Two days at Convergence Bangkok {kicker="Pre-GDHF · 30 Nov - 1 Dec"}

The week started before the main conference at Convergence Bangkok, a two-day workshop hosted by Thailand's Ministry of Public Health and the World Health Organization (WHO) on Digital Public Infrastructure for Health (DPI-H).

Country delegations split into two parallel rooms working on one shared scenario: trusted immunization records that follow a child across clinics and borders. Policy leads worked through governance, financing, and decision rights in one room. In the other, software engineers spent two days building the clinical journey end to end with HL7 FHIR R4, WHO SMART Guidelines, SMART Trust / GDHCN verification, and Open Health Stack libraries.

On the first day, technical teams wired up structured data capture, offline sync, role-based access control through FHIR Info Gateway, and FHIR analytics tables. On the second day, groups connected their apps into a multi-step journey and joined the policy room for a live demonstration, feeding input into the High-Level Government Leaders Dialogue and the draft Bangkok Statement on Trusted Digital Health and AI Cooperation.

![Policy and technical teams working together at Convergence Bangkok ahead of GDHF 2026](convergence-bangkok.jpg "Two days of parallel policy and hands-on engineering sessions at Convergence Bangkok.")

## A full room at 8:30 AM on Friday {kicker="GDHF 2026"}

Scheduling an 8:30 AM session on the final morning of a five-day conference is usually a gamble. We hoped a few regulars would show up with coffee in hand. Instead, our "Introducing the Open Health Stack Software Foundation" breakout filled the room.

We covered how the foundation has come together since the Linux Foundation's July 2026 intent-to-launch announcement, why vendor-neutral governance matters for country ownership, and how our working groups are gearing up for 2027. Pillar leads gave quick technical updates, followed by an open panel and Q&A. Judging by the questions in that room and at the booth all week, this community is ready to build, and genuinely FHIR'd up.

![Attendees filling the Friday morning OHS Software Foundation breakout at GDHF 2026](ohs-sf-session.jpg "Friday morning at 8:30 AM: full house for the OHS Software Foundation session in Bangkok.")

## What we showed across the three pillars {kicker="Demos and projects"}

OHS-SF groups its work into [three pillars](/projects.html): core FHIR libraries, a reference app stack, and shared tooling for health AI. We brought updated demos and recent lab results across all three.

![Fred Hersch presenting OHS Labs, AI Commons Evals, and Convergence Bangkok on the GDHF 2026 main stage](gdhf-main-stage.jpg "Presenting OHS Labs, the AI Evals Working Group, and Convergence Bangkok on the GDHF 2026 main stage.")

### 1. FHIR Foundations

[FHIR Foundations](https://docs.ohs.foundation/fhir-foundations/) gives teams Kotlin Multiplatform (KMP) libraries, SDKs, an access gateway, and analytics pipes to build offline-first health apps across Android, iOS, desktop, and web from one codebase.

Our Bangkok demo walks through those pieces in one patient encounter: structured mobile forms from the Data Capture library, instant FHIRPath checks that catch out-of-range vitals before submission, on-device care plans running WHO SMART Guidelines (or local ministry rules), automatic background sync when connectivity comes back, access control via FHIR Info Gateway, and native Android and iOS builds sharing the same business logic.

{{< youtube AYLg-5KNPvs >}}

Our OHS Labs write-up, [*The "FHIR Tax" Is Shrinking*](/blog/fhir-standards-tax.html), also came up repeatedly in hallway conversations. Pairing OHS libraries and open Agent Skills with AI coding agents cuts much of the boilerplate cost of building working offline FHIR apps, freeing engineers to spend more time on clinical workflows and data quality.

### 2. OHS Player

[OHS Player](https://docs.ohs.foundation/ohs-player/) combines those KMP libraries into a ready-to-run starter stack (`player-client`, Reference Web Portal, Reference Backend, FHIR Info Gateway, and FHIR Data Pipes).

Instead of writing custom screens and logic in application code for every health program, teams define forms (`Questionnaire`, `Extraction`), clinical rules (`FHIRPath`, `PlanDefinition`), and views (`ViewDefinition`, `ViewConfig`) inside a standard FHIR Implementation Guide. Loading a different Implementation Guide gives you a different clinical workflow across mobile, desktop, and web, sitting behind OIDC login and FHIR Info Gateway on any standard FHIR server, while FHIR Data Pipes exports records for reporting.

{{< youtube QSXzyn1CkFc >}}

### 3. AI Commons and evaluating AI across its lifecycle

In conversations about AI in Bangkok, teams had moved past asking whether language models can summarize notes or assist triage. The hard question now is how a ministry or clinic checks whether a tool is safe in its own setting, and keeps checking after launch.

Under our **AI Commons** pillar, OHS-SF co-hosted the **AI Evals Working Group** table at the December 3 [AI Commons for Global Health](https://aicommonsforglobalhealth.org/) co-design workshop. Builders, clinicians, researchers, implementers, and funders spent the afternoon working through worksheets and a wall-sized heat map covering four stages: defining what "good" looks like, selecting models, pre-deployment testing, and post-deployment monitoring.

![AI Commons for Global Health AI Evals Workstream graphic recording from GDHF 2026](ai-evals-graphic-recording.png "Graphic recording from the AI Evals table at GDHF 2026: 'Safety is an ecosystem job.'")

Four practical themes came out of that room:

1. **Define context before metrics.** Before picking accuracy scores, teams wanted clarity on local regulators, data readiness, population biases, and what frontline clinicians will actually use.
2. **Use stage gates with feedback loops.** Evaluation needs go/no-go checkpoints, silent shadow-mode trials before live clinical use, and clear paths to revisit earlier choices when field data disagrees.
3. **Post-deployment monitoring is the biggest blind spot.** Almost nobody owns or funds ongoing monitoring once a pilot goes live, because procurement cycles reward year-one license costs over long-term safety checks.
4. **Ship shared tools, not more principles.** People at the table asked for a shared clinical triage benchmark library, vendor disclosure and procurement templates, and worked evaluation examples they can adapt locally.

![Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at GDHF 2026](ai-evals-workshop-table.jpg "Dr. Shubs Upadhyay facilitating the AI Evals Working Group table at the December 3 AI Commons co-design workshop, with worksheets and the lifecycle confidence heat map.")

The workshop worksheets, lifecycle companion, and early v2 draft are open in the [AI Evals Working Group repository on GitHub](https://github.com/ohs-foundation/ai-evals-wg/tree/main/research/gdhf-2026).

## Looking ahead to WHA 2027 {kicker="What comes next"}

Over the next five months leading up to our formal launch at the **World Health Assembly in May 2027**, we are focusing on three practical fronts:

- **Monthly community calls and working groups.** Keep developers, implementers, and AI Evals Working Group contributors working together between conferences on Discord and regular community calls.
- **Reusable capacity-building materials.** Turn the hands-on codelabs and sandbox setups from workshops like Convergence Bangkok into self-serve guides for local ministry and engineering teams.
- **Founding Member Cohort.** Keep our Founding Member window open through WHA 2027 for organizations shaping the charter and 2027 roadmap, while keeping participation free for individual contributors, Associate members (ministries, NGOs, and universities), and pre-revenue Implementers.

{{< closer >}}
Thank you to everyone who showed up, tested code, argued through evaluation workflows, and shared honest lessons from the field in Bangkok.

**Explore the [projects](/projects.html), [join the community](/community.html), follow OHS-SF on [LinkedIn](@linkedin), or read about the [Founding Member Cohort](/members.html#founding-cohort).**
{{< /closer >}}
