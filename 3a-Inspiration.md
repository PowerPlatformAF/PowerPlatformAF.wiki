In our first stage, which we call **Inspiration**, we're focused on envisioning what Power Platform means to the organization. Here we'll set out a path to adopting Power Platform based on a strong foundation that is (a) built on an executive-led vision for the technology in the organization and (b) tightly integrated with the rest of the organization's cloud ecosystem.

## Executive Vision

I’ve tried in vain over the years to accommodate workarounds demanded by various organizations with whom I’ve worked. Alas, I’ve reached the same conclusion each time: Technology adoption really does not succeed without executive vision. The transition to modern cloud technologies--such as Power Platform--over the last several years is simply too challenging for most organizations to do absent long-term supported vision. You simply must define the organizational direction of travel for the technology at the CXO level to guide technical adoption. So I am going to linger a bit longer here given its importance to everything that follows.

Many CIOs will have already thought this through to one extent or another, by which I mean that their current thinking will fall somewhere into a large gap between “We need to do something! I don’t know, anything!” and a well crafted vision for their organization. Regardless, when I help organizations refine their executive vision I am really trying to help them answer four questions…

**What are we thinking about?**

I am intentionally vague about this because we’re usually ranging from the informal “what or who is on your mind?”, i.e. what’s been in the news or things keeping you up at night, to the more formal “what are the stated, pre-existing business and IT goals?”. All valid. It’s important to have a solid grasp of your own thoughts here (collectively, as an organization, I mean). As we think this through we almost always start to see clusters of similar ideas emerge.

**What’s our philosophy or set of _guiding principles_ for the technology?**

Those clusters of ideas above become guiding principles that together establish our philosophy for use of the technology at hand. We’re _trying_ (italics because it’s tough to do) to think a bit higher level here, avoiding specific references to specific technology. For example, we might establish a guiding principle to embrace platform-first approaches over more one-off point solutions without (at least yet) making any references to specific technologies or techniques for achieving this. Three to five of these guiding principles are the sweet spot, and whatever we decide on, we will make it a point of sharing these everywhere going forward (personal intro slides at front-of-deck are out, guiding principles are in!).

**What outcomes do we seek?**

To make these guiding principles a bit more concrete, we need to turn them each into one to three outcomes that are as measurable as possible, without confusing them with metrics. I cannot overemphasize, though, that we are _not_ talking about deliverables. Outcomes, rather, provide us with ways to evaluate how well we are doing living up to our guiding principles. They range from the more vague “improve compliance for external audit and regulations” or “rein in shadow IT” to more specific “fully retire Lotus Notes from the organization” or “evacuate ABC data center”. I’ll also add that it’s often helpful that we revisit our original “what’s on your mind” items at this point, because some will invariably be good outcomes towards which we will strive.

**What are our must-haves?**

Whereas outcomes are something towards which we strive, must-haves are things we can’t live without. Take care that you don’t confuse must-haves in this context with baskets of requirements, rather what we’re talking about here are more-tactical-yet-still-high-level considerations like “The CISO must bless this” or “our legacy HR system must go!” or “Lotus Notes really needs to be gone by XYZ date, for real, we are not joking”. Compelling events (the last Lotus Notes expert we have is retiring in December, and by the way, really sorry to keep trashing Lotus Notes here for it is but an example) and regulatory considerations make great must-haves. To be sure, there’s a lot of overlap between must-haves and outcomes, but again in general an outcome is a positive thing towards which we strive, whereas a must-have is a driving force that we can’t change.

Taken together, our guiding principles, corresponding outcomes, and can’t-live-without-’em must-haves form our executive vision that should drive everything downstream. And, most importantly, if we can’t justify that something aligns strongly to our executive vision we should be asking ourselves if it’s really necessary to do, or if we’re missing something big from our vision.

## Introductory Education

I will dwell here least of all, for this is an exercise in getting the close participants in this journey on the proverbial bus by educating them in two things:

* The **executive vision** we have just created, that is, the strategic intent with which we are taking the journey (plaster this everywhere and revisit again, and again, and again…)

* Specific **technologies** (e.g., Power Apps, Power Automate, Dataverse, etc.) in play and their **capabilities** (both at a high level) so that our major participants feel confident in at least a basic understanding of what we’re discussing here.

Record this. Make it available for later. Don’t spend endless cycles on awareness-level content.

## Workload Prioritization

_Workload_ is not a throwaway word. It is rather a specific word that I use precisely because I value its imprecision (I’ll give you a moment to untangle that sentence). App-centric people speak in terms of apps, integration-centric people speak in terms of integrations, etc. Workloads cover it all. They are, simply put, a collection of one or more apps, integrations, bots, reports, data models, VMs, etc. working towards the same end. The Adoption Framework addresses workload prioritization in more depth in the [Business Value](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/5-Business-Value) chapter, but it is important to cover here as part of your "inspiration" activities.

Our goal in workload prioritization (also known as “workload roadmapping” or “app rationalization”, depending on which circle you’re running in) is to create a prioritized roadmap of specific workloads to be migrated, modernized, or built anew via your platform-first approach. How an organization prioritizes them is largely up to its own specific circumstances (hello guiding principles, outcomes, and must-haves!), but we've recently assembled a battery of criteria from which we’ve seen most organizations choose to consider when they prioritize:

* **Alignment** of the workload to the desired guiding principles or outcomes defined in your executive vision;

* **Legacy location** in that where the workload lives today (e.g. the data center on the third floor of your headquarters) may significantly impact how high a priority it is for you to move, re-engineer, etc.;

* **Qualitative assessment**, that is to say the nexus of complexity and business value (which is the approach we'll explore more deeply in the [Business Value](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/5-Business-Value) chapter), its scope, or impact on the business;

* **Integrations** with other systems and data sources, which will itself drive how you assess complexity (see above);

* **Telemetry** such as monthly or daily active users, last active use, data volume (remember to consider both structured and unstructured);

* **Security or compliance risks** that exist in whatever systems or processes you are currently employing relative to a given workload (i.e. is our current model too risky for the organization?);

* **Legacy technologies** in that you may, for example, highly prioritize dealing with workloads whose retirement will allow you to sunset, for example (sorry to beat a dead horse) Lotus Notes (or something else);

* **Target technologies** in that you may highly prioritize workloads that are targeted for the same or similar technologies, i.e. if you’ve just made a significant license investment that you’d like to maximize.

There are likely more considerations, but these are my favorites towards which I like to guide the organizations with whom I work.

## Ecosystem Map

I’ve introduced this concept to nearly all of the organizations I work with, and am always surprised by (a) how uncommon it is, and (b) how helpful the ecosystem map becomes. Uncommon because an ecosystem map sits between a truly functional story and a deep architectural diagram, so it becomes an act of technical story telling with which many do not have experience. Helpful because it pulls us out of use case or point solution thinking to refocus us on visualizing (and scrutinizing) how the organization’s entire cloud ecosystem (or a subset thereof) will piece together.

Let’s consider a few examples to convey the point. Really important to caveat here, though, that an ecosystem map does not replace deeper technical design such as integration architecture diagrams or entity relationship diagrams. As such, most ecosystem maps (particularly those of increasing complexity) gloss over or omit some critical technical details in order to convey a larger story about how the pieces of the cloud ecosystem fit together. This is a feature, not a bug. In time you will likely create deeper technical designs for each individual element shown on your ecosystem map(s).

![Ecosystem Map - Enterprise Cloud platform in banking](https://images.squarespace-cdn.com/content/648503938f362142f5170391/2e0db273-e696-4633-bf89-50ac2b1a5f9f/Ecosystem+Map+-+Enterprise+cloud+platform+for+banking+%28light%29.png?content-type=image%2Fpng)

The first diagram shown above, **Enterprise cloud platform in banking**, is the more prototypical ecosystem map that I find myself drawing most frequently. It depicts a plethora of different Microsoft and third-party services integrated together as explained below. Notice that we've called out the Power Platform components with a blue glow, highlighting how Power Platform is in truth part of the fabric of Microsoft's broader Cloud.

* Core business systems including core banking, ERP, CRM, a portfolio of enterprise applications built primarily with Power Platform, and venerable SharePoint primarily geared towards document management but invariably housing some amount of structured data as well;

* ERP and CRM solutions being Microsoft Dynamics applications (which are built atop Power Platform) in this case, they in combination with the enterprise-grade Power Platform solutions store their data in Dataverse; this is a good example of that glossing over where a more detailed technical architecture will sort questions about environmental architecture vis a vis Dataverse, dual write, etc.;

* Data from the core business systems is aggregated in a “Data Landing Zone” (DLZ) in this case a Data Lake, with data in turn processed using a variety of services including Cosmos, Synapse, and SQL which in turn make data available back to the core business systems (see the sneaky arrow running along the bottom and reference Framework's sub-section concerning [Data Ecosystem](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4b-Enterprise-Architecture#data-ecosystem)), as well as to downstream “Analytical Consumers” relying primarily on Power BI, and…

* In this ecosystem we are also making a selection of data available to external consumers such as branch and teller apps or banking partners via a middleware layer built primarily with Event Grid, Service Bus, Logic Apps, and Azure Functions pushing through an API Gateway out to the world;

* Finally, the ecosystem map shows that the platform will be managed by a combination of data, infrastructure, and application management services including Purview, Azure Active Directory, Azure Monitor, Notification Hubs, Security Center, and Managed Environments.

![Ecosystem Map - Platform-first in Law Enforcement](https://images.squarespace-cdn.com/content/648503938f362142f5170391/f40726e0-703c-43cb-9059-439416b8ec5d/Ecosystem+Map+-+Platform-first+in+Law+Enforcement+%28light%29.png?content-type=image%2Fpng)

The second diagram shown above, **Platform-first approach to enabling law enforcement**, highlights a different approach from the first in that for the most part it prefers describing workloads in a more functional sense than referencing specific technologies. We have a number of different macro-level business activities being executed here, but broadly speaking this diagram shows:

* Recruiting and onboarding facilitated through an external “Recruit and Hire Portal” built in Power Pages with authentication facilitated via Azure Active Directory B2C and data stored in Dataverse;

* A “Single Source of Truth” established in Dataverse for personnel data including HR records, on and off boarding, security and vetting, pay and benefits, as-yet undefined “emerging needs”;

* Solutions to manage medical functions, employee performance, and training and curriculum integrated with HR data and put in the hands of the workforce (as needed based on job role);

* Operational planning, facility security, retirement and off-boarding workloads that draw on the aforementioned “Single Source of Truth” regarding people (people are really central to this specific ecosystem, just given the nature of the organization);

* Real or near-real time reporting made available to decision makers using Power BI.

This second ecosystem map glosses over almost all technical details because the story it is telling is far more functional, which leads me to an important caveat that some situations may call for both approaches. Again, in practice, I find that I spend more time with the first approach.

Regardless, both of these ecosystem maps help us to connect vision and individual workloads in a way that hang together as “platform-first”, and they allow us to tell a story about where the organization is taking the technology long-term. Some nodes are more foundational to the others whilst some are less critical to the whole, a realization that in turn helps us to set priorities that move the proverbial ball in the direction of our strategic big picture.

## Solution Co-Design and POC

I’m not going to linger here for long, but to point out that I hope the progression in our thinking and our action is becoming apparent. We began with vision before identifying and prioritizing our workloads—a specific roadmap of what we hope to achieve as we turn vision into reality—before assembling our biggest puzzle pieces into an ecosystem map helping us to understand how those discreet workloads will fit together into something greater than the sum of its parts. Co-designing and then building a proof of concept (POC) allows us to evaluate a thin slice of this in action, and importantly, resolve some lingering questions around technical feasibility.

I’ve come to value two important characteristics of a successful POC:

* **Time boxed**, in that the best POCs don’t seek to achieve too much and in so doing avoid a phenomenon (to be discussed later) that we'll call Use Case Death Spiral (something between two and six weeks is just right); 

* **Interdisciplinary**, in that the best POCs test some of our most complex or tenuous assumptions across the domains of (primarily) apps, data, and integration, and (secondarily) infrastructure.

As you decide which elements of our strategic thinking to “light up” first, think with a bias for these two all-important characteristics, and don’t allow your technical practitioners to develop POCs in their silos.