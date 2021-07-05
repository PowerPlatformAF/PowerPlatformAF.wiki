The Power Platform Adoption Framework provides a holistic approach to adopting the platform at scale, so organizations realize the advantages of scale as discussed previously. It is an alternative to haphazard implementation, where implementing capabilities based on the need of the moment results in a barrage of half-baked environments and poorly conceived enterprise governance. It takes us from thinking in terms of a single app that’s needed right now, to thinking in terms of a platform with all of its accordant network effects, standardization, and return on investment.

The framework breaks the adoption journey into four principal areas of effort, of which three of ongoing:

* Landing Zone (one-time)
* [Enterprise Management](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management)
* [Business Value](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/5-Business-Value)
* [Solution Development](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/6-Solution-Development)

![Power Platform Adoption Framework](https://bn02pap001files.storage.live.com/y4mapCtKZAwtKjzb9y0rM3HeZDDK2gsTNFOIjmFM5g8yFit_BMBJUeXjmvWzOss1ADskZm3DZObuBqxwnWUmBfGHZP5aQ1aSyCiBo5rCgGM7Pd7xVeY9_fGUF7H2cyt0uXpRqbmrQus9mIS1T1vBxzU4-7JAEDL0O49K6tp6DO9StrXd5S1sb8U-kPLIyeD7KsE?width=2788&height=1410&cropmode=none)

# Landing Zone

We begin our adoption with our Landing Zone, which previous versions of the framework referred to as a "Quick Start" period. The goal is to get to value quickly and lay the foundation for further adoption during a time-boxed period of about one to three months. Any longer and we’re dragging our users into busyness with limited results and possibly risking our credibility and trying their patience. Power Platform promises to get the capability into users’ hands quickly, and as experts in the platform, it’s our job to make good on that promise. A successful Landing Zone effort includes five primary outcomes or deliverables.

* Enterprise Management Planning
* Business Use Case Envisioning
* Power Platform Adoption Plan
* Establish the Landing Zone
* Develop a Proof of Value Solution

**Enterprise Management Planning** should involve working through each of the [pillars and dimensions of enterprise management](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management#pillars-of-enterprise-management) to determine where we stand today via assessment of platform maturity, then plan for the next horizon. This is best conducted as facilitated sessions that explore the current and needed state of IT infrastructure to support the platform, technical governance, and organizational change required to make the technology successful across the enterprise.

**Business Use Case Envisioning** is best conducted as facilitated sessions with business stakeholders and owners of business challenges that may be met with Power Platform enabled solutions. The goal is to identify and prioritize our initial workload roadmap that will drive business value on the platform. This envisioning prior to identifying and building the first proof(s) of value allows for early efforts to be focused on the most productive development efforts. Many organizations carry out workshops that show the "art of the possible" and highlight the platform's capabilities in real-life scenarios before moving to a proof of value. This helps to identify an appropriate business scenario for the quick start solution build.

**Power Platform Adoption Plan** is the output of our enterprise management planning and envisioning, a written and agreed upon plan to guide our upcoming work in enterprise management, business value, and solution development. Here, it’s best to think about a year into the future. In other words, what do we need to do to build or migrate workloads, roadmap future workloads, and mature our enterprise management and governance of the platform over the next twelve months?

**Establish the Landing Zone** includes the technical effort to build the minimally required platform management, enterprise architecture, ALM, security, and user empowerment that we defined during our enterprise management planning and articulated in the form of our Power Platform Adoption Plan.

**Develop a Proof of Value Solution** is our first opportunity to get to value and test our initial landing zone by developing and deploying at least one high-priority solution identified in our envisioning. Some organizations are tempted to focus exclusively on enterprise management, governance, and technical infrastructure. This is a mistake in that it establishes platform management absent of business value and without a live scenario with which to prove out our landing zone. Do not neglect the first (several) proof of value solution(s) as part of your complete Landing Zone effort. Here we’re selecting a high-priority workload, co-designing alongside business users and gleaning their expertise in how the app should work, and then building it out as a prototype. Consider:

* Choose a workload that is important in its meaning and impact to the organization, but not so mission critical that users and business leadership are terrified of migrating it onto a new platform. The idea here is to demonstrate real value to the organization in a short period.

* A workload that only matters to a handful of users is a poor choice for that task. Don’t expect perfection in the prototype. We time-box its development explicitly to avoid feature creep. This definition of prototype here is whatever we can get working on the platform in about six weeks. There will be time after the Quick Start to get it to full operating capability.

# Ongoing Adoption

Three big buckets of work follow the establishment of your Landing Zone. We prefer to think of them as tracks as they should happen in parallel and contribute back into one another as a coherent journey, for as long as the organization uses Power Platform.

## Enterprise Management

Platform management, enterprise architecture, ALM, security, user empowerment.

Enterprise Management is the foundation for the entire platform. [Enterprise Management](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management), which we will discuss in greater depth, is about the deployment, management, and governance of the platform at an enterprise level. It can be tempting to ask “why do we need enterprise management around no-code/low-code technology?” The answer is that enterprise management establishes guard rails for the platform within the enterprise so developers can build beautiful and useful things with the confidence that what was built will be managed, secured, and otherwise looked after in a compliant way, following best practices. Enterprise Management is about creating the environment--both technically and culturally speaking--in which your users can thrive.

## Business Value

Assess candidate workloads to maintain a roadmap for solution development.

**Business Value** feeds Solution Development (and Enterprise Management, for that matter). Power Platform is well suited for many types of workloads — large and small, simple and complex, enterprise-focused and small scale. The Power Platform enables the modernization of legacy technologies, ranging from do-it- yourself spreadsheets and Access databases to tangled enterprise deployments of InfoPath and SharePoint apps and enterprise-grade systems such as CRM and ERP. Therefore, it’s critical that we directly work with business owners, and users alike, to identify and analyze candidate workloads and to create a roadmap for adoption. These candidate workloads should be prioritized and re-prioritized on an on-going basis so that our Build Track activities remain focused on the most important next steps.

## Solution Development

Design, build, and launch new apps, BI components, chatbots, and automation.

**Solution Development** focuses on designing, building, and launching new workloads onto the platform as components in Power Apps, Power BI, Power Automate, Power Virtual Agents, and (where appropriate) Dataverse. Avoid falling into the trap of thinking Power Platform just about a single capability (e.g. "building canvas apps in Power Apps"). Rather, when we build, we're knitting together myriad capabilities into comprehensive solutions. "Build" is about creating apps, BI components, flows, bots, AI models, PCF components, dataflows or custom connectors / integrations where necessary, and even apps for use inside of Microsoft Teams (and probably lot more).

***

**Workloads** are the comprehensive things we migrate to or build anew on the platform. The framework really seeks to avoid overusing the word "app" for a few reasons. First, Power Platform is about so much more than just "apps" (see above). Second, new technology and better ways of doing things mean that we may not find a 1:1 match between the solution we had and the solution we're now building on the platform. For example, in the past you may have crammed five different (mostly) unrelated use cases into the same Access database or SharePoint app because there wasn't a practical way to share data between them. But now, with Power Platform, we can migrate that data into Dataverse and create five purpose-built apps atop it. We can also automate some of the manual effort previously involved in those use cases, and visualize that data in Power BI. Power Platform is more than building apps... it's about building entire "workloads".

***

# Going through a Phase

It’s useful to think about the timeline and the lifecycle for Power Platform adoption as a series of three phases.

![Phases of the Power Platform Adoption Framework](https://bn02pap001files.storage.live.com/y4mRJ9Mp64yCe4eCEE2-p_RFZY7dP-B1HUQQBfTxHupLnuu0qjKfiRoAqIoNF3S659htl-YwjtIAF41ZHtUnUsGAAiFmuahg-BhnOVWntQBE7iRw5Ht7as0q7dw6sMh5B3KJpnVGUGIikdZdkU1s-VmgpMiZiPNLlITNFBV4AkB7efr_NO0jsG34Z3cQOfhFNje?width=1024&height=427&cropmode=none)

**Quick Start.** We covered the Quick Start in more depth in a previous section, but suffice it to say, this is the quick start on the platform, where the goal is to get to value and plan for the future in a time-boxed period of about one to two months. The Power Platform Adoption Framework begins here.

**Agile Design-Build.** Work on the three tracks takes place in an agile fashion, which makes the Agile Design-Build phase different from Quick Start as it is ongoing throughout the life of the platform inside the organization. We consistently build new capabilities in the form of PowerApps, Power BI visualizations, and automation in Power Automate (Build). We are always laying out the roadmap for candidate workloads for build out and automation on the platform (Roadmap). We continue
to build and nurture the management of the platform at an enterprise level (Enterprise Management), either in terms of incorporating advances in the technology or in nurturing the user community and citizen developers within the organization.

**Transition.** When an app, visualization, or automation component is ready for deployment to production and general use within the organization, it’s important to transition that workload out of its design-build development and into its long-term home. Many IT organizations refer to this as “Operations and Maintenance” (O&M), though regardless of the naming, the idea is that apps transition from a mode where they are actively built to a mode where they are actively supported for end users. This includes what we traditionally think of as “GoLive” or “cutover”, but also includes post-GoLive support, tuning and optimization, and--importantly--the answer to the ever-persistent question in software: “Who does the user call if this thing breaks in the middle of the night?”