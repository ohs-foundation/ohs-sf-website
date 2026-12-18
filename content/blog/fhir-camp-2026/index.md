---
title: "Reflections from FHIR Camp 2026"
date: 2026-12-14
author: matt-berg
category: "Events"
badge: "FHIR Camp 2026"
summary: >-
  Matt Berg represented the OHS Software Foundation at FHIR Camp 2026 in Cascais, Portugal. Five takeaways on the two world views of FHIR, analytics, regulation, apps and AI, and where OHS fits.
cover: cover.jpg
coverAlt: "FHIR Camp 2026 participants gathered for a group photo under the glass roof of the venue in Cascais, Portugal"
coverCaption: "FHIR Camp 2026 participants in Cascais, Portugal."
cardImage: card.jpg       # narrower 4:3 picture for the blog page's featured card
shortTitle: "Reflections from FHIR Camp 2026"
readMore: "Read the takeaways"
draft: false
---
**Last month I had the honor of representing the OHS Software Foundation at [FHIR Camp 2026](https://www.health-samurai.io/events/fhir-camp-2026) in Cascais, Portugal.** FHIR Camp is a small, participant-led gathering for FHIR experts organized by Health Samurai each year. Since OHS has its origins deeply in global health, my goal for attending was to raise awareness of OHS within the broader FHIR ecosystem and to try and better understand how our efforts at OHS fit strategically with what was happening within digital health more broadly.

Here are some of my key takeaways:

## There are two world views of what FHIR is primarily for {kicker="Takeaway 01 · Two world views"}

The FHIR community holds two quite different ideas of what FHIR is for with largely different views between the US and Europe.

![Diagram of two world views of FHIR. FHIR-native: clinical, mobile and analytics apps read and write a FHIR store that is the system of record, the approach OHS takes. Interoperability layer: each EMR keeps its own data model and FHIR APIs move data between EMRs, payers and HIEs.](two-world-views.png "FHIR as the system of record, or FHIR as the way data moves between systems that keep their own models.")

The first is the FHIR-native view, with FHIR serving as the data store with clinical systems built directly on top of it. In effect, FHIR replaces the EMR's proprietary data model. This view was held mostly by the European participants at FHIR Camp, in markets where vendors like Epic have less of a hold and health systems are more centrally coordinated. The Nordics are the obvious example but you also saw it in places like Germany and France too where health providers were looking for more cost effective solutions and where strong health information exchanges (HIEs) existed.

The second is FHIR as an interoperability layer. Here the EMR stays as it is, and FHIR is how data moves between systems. This is the prevalent view of participants I met from the US, several of whom were highly skeptical that any new approach could dislodge existing EMR systems.

OHS by design supports both world views. Whilst the FHIR SDK sits firmly in the first camp (enabling FHIR native on-device mobile apps), the back-end components are designed to work with any valid FHIR API (whether a FHIR server or a legacy system with a FHIR Facade). Coming from the Global Digital Health ecosystem, our approach has been that the FHIR store is the system of record and you build on top of it. Seeing that same mentality in European national programs was reassuring. It also sharpened my sense of the opportunity for the markets that OHS was intended to serve - health systems with far less legacy infrastructure to work around where a FHIR native system makes sense.

## Analytics represents the other key use case {kicker="Takeaway 02 · Analytics"}

Beyond those two views, the other use case driving real work is analytics. FHIR is becoming the catch-all place to store health data outside the EMR, particularly for payers, providers and insurers who need to combine data from many sources.

A common pattern being adopted in health analytics is the medallion architecture, with FHIR as the silver layer: raw and unstructured data lands in bronze as a catch-all, gets mapped into FHIR, and is then flattened into gold tables for analysis. There is a live debate about whether that silver layer belongs in a proper FHIR server or just as FHIR-shaped files in the lake-house. For FHIR-native systems like ours this is a bit simpler as the data starts out as FHIR.

![Medallion architecture diagram. Many raw, unstructured sources land in Bronze, a catch-all store; data is mapped to FHIR in Silver, where it is held as FHIR resources; and it is flattened into Gold tables ready for analysis. FHIR-native systems feed Silver directly because their data starts out as FHIR. An open debate asks whether Silver lives in a proper FHIR server or in a lakehouse or analytics database.](medallion-architecture.png "The medallion architecture, with FHIR as the silver layer.")

In either case, [SQL-on-FHIR](https://build.fhir.org/ig/FHIR/sql-on-fhir-v2/), which brings data modeling into the FHIR spec, is gaining significant traction, with groups like Health Samurai doing important work to build community around it with events like the free online [Analytics on FHIR conference](https://www.health-samurai.io/events/analytics-on-fhir-2026) which recently just happened in December.

## In the US, compliance has helped initially prime the FHIR market {kicker="Takeaway 03 · Regulation"}

A key driver of FHIR adoption in the US is regulation. The [CMS Interoperability and Prior Authorization final rule (CMS-0057-F)](https://www.cms.gov/priorities/key-initiatives/burden-reduction/interoperability/frequently-asked-questions/general), released in January 2024 and goes into effect in January 2027, requires insurers that run government-funded or regulated plans like Medicare Advantage, Medicaid, etc. to offer FHIR APIs for patient access, provider access, payer-to-payer exchange and prior authorization.

For several companies at FHIR camp, this has represented a significant amount of their business over the past years. Even without a clear understanding or buy-in on future values, compliance has meant a great deal of money has gone into standing the APIs up.

The same dynamic is taking shape elsewhere. In Europe, the European Health Data Space (EHDS) regulation will require EHR systems to support a common FHIR based exchange format, with patient summaries and e-prescriptions first in 2029. Similarly, Kenya's Digital Health Act has produced a national health information exchange built on FHIR, and systems across the country are now expected to connect to it.

It seems clear that some form of regulation will likely be required to drive sustained investments in FHIR that are necessary to sustain its long term adoption.

## The role of apps {kicker="Takeaway 04 · Apps"}

I was hoping to see more apps for providers that were FHIR-native that lived outside of the EMR. In the US, for care provided in hospitals or clinics there is little room for apps outside of the EMRs. In Europe, where there is more appetite for FHIR-native systems there is an opportunity for lighter multiplatform clinical apps, like you can develop with OHS, built on top of systems like Beda, Health Samurai or Medplum ([here's](https://github.com/ohs-foundation/player-reference-examples/tree/main/player-medplum) an example of a demo we built showing an OHS-player based multiplatform client app with a Medplum Back-end).

In the US, a lot of care happens outside of hospitals and clinics: at-home care, smaller nursing homes and community care providers such as churches that receive Medicaid funding. These organizations are too small for an enterprise EMR, yet they still need to document the care of their staff, which are often mobile, deliver and report on it. They fit in many ways the same profile as the frontline health workers OHS was built for. Lightweight FHIR-native apps with out of the box FHIR APIs for compliance. It's a nascent market for sure. But, encouragingly, a market nonetheless.

## AI is everywhere, and FHIR makes it better {kicker="Takeaway 05 · AI"}

From the vibe-coded conference app to the content of all presentations, the level of AI adoption by the participants, who admittedly score high on any geek scale, was not surprisingly impressively high.

A theoretical question that did come up in several discussions was whether AI makes FHIR unnecessary. If an AI model can quickly read anything, why bother with structure? The structure FHIR provides is exactly what is needed to make AI useful and reliable in healthcare. Where humans struggle, AI thrives with the detailed specificity and guardrails that FHIR can provide. This is the same argument my colleagues made in [The “FHIR Tax” Is Shrinking](/blog/fhir-standards-tax.html). AI coding agents, paired with the right libraries and skills, make the extra cost of building on FHIR small, and FHIR server validation gives those agents an automated feedback loop.

> FHIR will not be replaced by AI. AI will be catalytic to it.

## Closing thoughts

I went to FHIR camp with the goal of understanding what is driving FHIR adoption outside of global health. I came back realizing our worlds are not so far apart.

The broader community has a depth of experience from operating in more mature markets that we can learn from. Similarly, our work with OHS, which is truly pushing the frontier on what it means to be a FHIR native, has the potential to help others build tools to reach more care providers and expose them to the benefits of FHIR.

Thank you to Health Samurai for organizing, and to everyone who was so gracious in taking the time in sharing their deep knowledge with me.

## Get involved {kicker="Call to action"}

{{< closer >}}
If you are building on FHIR and want to compare notes, we would love to hear from you.

**Read [The “FHIR Tax” Is Shrinking](/blog/fhir-standards-tax.html) for the experiment behind our thinking on AI and FHIR, and explore [Open Health Stack docs](https://docs.ohs.foundation) to learn more or try the tools yourself.**
{{< /closer >}}
