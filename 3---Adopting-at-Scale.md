The Power Platform Adoption Framework provides a holistic approach to adopting the platform at scale, so organizations realize the advantages of scale as discussed previously. It is an alternative to haphazard implementation, where implementing capabilities based on the need of the moment results in a barrage of half-baked environments and poorly conceived enterprise governance. It takes us from thinking in terms of a single app that’s needed right now, to thinking in terms of a platform with all of its accordant network effects, standardization, and return on investment.

![Power Platform Adoption Framework](https://bn02pap001files.storage.live.com/y4m0haRdhRzTPKkbVCbG0DtnwLwb_n-Voz6chCE5O_FXzQq1sPlapWVgiEJS4ZiDAjSfpGJjKvdDN9w7u8zIbvp4XgZ0gQ-3KJ4EW3Iy0pFnlHVfo8X2YNNVIsPs6ZipVg_Y1-nYizWt6WMomMp7zZDzOEpKDE4dmzseWLE4CbXzqV5Ccur1ED3Qiv9lO98vA7F?width=1024&height=272&cropmode=none)

# Quick Start

We begin our adoption with a Quick Start period. The goal is to get to value quickly and lay the foundation for further adoption during a time-boxed period of about one to two months. Any longer and we’re dragging our users into busyness with limited results and possibly risking our credibility and trying their patience. Power Platform promises to get the capability into users’ hands quickly, and as experts in the platform, it’s our job to make good on that promise. Quick Start has four primary outcomes or deliverables.

**Stakeholder Working Groups.** Though we learn about how Power Platform should work in the organization through all pieces of the Quick Start, the stakeholder working groups are where those ideas come together. These are facilitated sessions that explore the current and needed state of IT infrastructure to support the platform, technical governance, and organizational change required to make the technology successful across the enterprise. We will review the status of related technologies used within the organization (e.g. Dynamics 365, legacy InfoPath or SharePoint apps, or even third-party services, such as Salesforce), and other hot topics uncovered through Quick Start. These work groups are most productive when facilitated by technologists with expertise in Power Platform and group facilitation in business. Consider working with a Microsoft partner for these facilitated sessions to realize value expeditiously. At minimum the stakeholder working groups should include attention paid to your:

* **Planning for enterprise management and governance** including platform management, enterprise architecture, application lifecycle management, mature security model, and user empowerment as discussed in the Adoption Framework's "[Enterprise Management](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management)" track.

* **Envisioning the roadmap of workloads** identified as candidates to be built on the platform in the first six to twelve months, including a prioritization and categorization of each as discussed in the Adoption Framework's "[Roadmap](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/5-Roadmap)" track.

This envisioning prior to identifying and building the first prototype allows for early efforts to be focused on the most productive development efforts. Many organizations carry out workshops that show the "art of the possible" and highlight the platform's capabilities in real-life scenarios before moving to a proof of concept or prototype. This helps to identify an appropriate business scenario for the quick start solution build.

**Prototype of the first workload** (e.g. your first combination of apps, BI components, automations, and bots working together to solve for a use case). This is about _getting to value quickly_. Here we’re selecting a high-priority workload, co-designing alongside business users and gleaning their expertise in how the app should work, and then building it out as a prototype. Consider:

* Choose a workload that is important in its meaning and impact to the organization, but not so mission critical that users and business leadership are terrified of migrating it onto a new platform. The idea here is to demonstrate real value to the organization in a short period.

* A workload that only matters to a handful of users is a poor choice for that task. Don’t expect perfection in the prototype. We time-box its development explicitly to avoid feature creep. This definition of prototype here is whatever we can get working on the platform in about six weeks. There will be time after the Quick Start to get it to full operating capability.

**ABC in a Day Training.** The task is to get prospective citizen developers and power users proficient in using the platform to build useful things. Microsoft’s App in a Day and Dashboard in a Day workshops are useful here, as might more in-depth courses be. However, the objective is to get the most enthusiastic and promising users up to speed quickly. Don’t expect expertise
at this stage.

**Plan and Budget for each Track.** We’ve learned a lot through Quick Start. The prototype has helped us get a feel for the business use cases we’ll be migrating to the platform; training exposed us to the skill level and enthusiasm of our prospective citizen developers, and the stakeholder work groups have given us the chance to paint the picture of platform adoption. Lastly, we will create a project plan, timeline, and budget for executing the adoption along three parallel tracks. Here, it’s best to think about a year into the future. In other words, what do we need to do to build or migrate workloads, roadmap future workloads, and mature our enterprise management and governance of the platform over the next twelve months?

_Note that previous iterations of the framework referred to "Quick Start" as the "Discovery Phase". We felt that this was insufficient to drive home the idea of getting to value quickly. Some obsolete diagrams may continue to use "Discovery"._

# On Track

Three big buckets of work follow the Quick Start. We prefer to think of them as tracks as they should happen in parallel to one another as a coherent journey, for as long as the organization uses Power Platform.

## Build Track

The first track of work focuses on designing, building, and launching new workloads onto the platform as components in Power Apps, Power BI, Power Automate, or Power Virtual Agents. Avoid falling into the trap of thinking Power Platform just about a single capability (e.g. "building canvas apps in Power Apps"). Rather, when we build, we're knitting together myriad capabilities into comprehensive solutions. "Build" is about creating apps, BI components, flows, bots, AI models, PCF components, dataflows or custom connectors / integrations where necessary, and even apps for use inside of Microsoft Teams (and probably lot more).

***

**Workloads** are the comprehensive things we migrate to or build anew on the platform. The framework really seeks to avoid overusing the word "app" for a few reasons. First, Power Platform is about so much more than just "apps" (see above). Second, new technology and better ways of doing things mean that we may not find a 1:1 match between the solution we had and the solution we're now building on the platform. For example, in the past you may have crammed five different (mostly) unrelated use cases into the same Access database or SharePoint app because there wasn't a practical way to share data between them. But now, with Power Platform, we can migrate that data into Dataverse and create five purpose-built apps atop it. We can also automate some of the manual effort previously involved in those use cases, and visualize that data in Power BI. Power Platform is more than building apps... it's about building entire "workloads".

***

## Roadmap Track

The second track feeds the first. Power Platform is well suited for many types of workloads — large and small, simple and complex, enterprise-focused and small scale. The Power Platform enables the modernization of legacy technologies, ranging from do-it- yourself spreadsheets and Access databases to tangled enterprise deployments of InfoPath and SharePoint apps and enterprise-grade systems such as CRM and ERP. Therefore, it’s critical that we directly work with business owners, and users alike, to identify and analyze candidate workloads and to create a roadmap for adoption. These candidate workloads should be prioritized and re-prioritized on an on-going basis so that our Build Track activities remain focused on the most important next steps.

## Enterprise Management Track

Our third track is the foundation for the other two. Enterprise Management, which we will discuss in greater depth, is about the deployment, management, and governance of the platform at an enterprise level. It can be tempting to ask “why do we need enterprise management around no-code/low-code technology?” The answer is that enterprise management establishes guard rails for the platform within the enterprise so developers can build beautiful and useful things with the confidence that what was built will be managed, secured, and otherwise looked after in a compliant way, following best practices. Enterprise Management is about creating the environment--both technically and culturally speaking--in which your users can thrive.

# Going through a Phase

It’s useful to think about the timeline and the lifecycle for Power Platform adoption as a series of three phases.

![Phases of the Power Platform Adoption Framework](https://bn02pap001files.storage.live.com/y4mRJ9Mp64yCe4eCEE2-p_RFZY7dP-B1HUQQBfTxHupLnuu0qjKfiRoAqIoNF3S659htl-YwjtIAF41ZHtUnUsGAAiFmuahg-BhnOVWntQBE7iRw5Ht7as0q7dw6sMh5B3KJpnVGUGIikdZdkU1s-VmgpMiZiPNLlITNFBV4AkB7efr_NO0jsG34Z3cQOfhFNje?width=1024&height=427&cropmode=none)

**Quick Start.** We covered the Quick Start in more depth in a previous section, but suffice it to say, this is the quick start on the platform, where the goal is to get to value and plan for the future in a time-boxed period of about one to two months. The Power Platform Adoption Framework begins here.

**Agile Design-Build.** Work on the three tracks takes place in an agile fashion, which makes the Agile Design-Build phase different from Quick Start as it is ongoing throughout the life of the platform inside the organization. We consistently build new capabilities in the form of PowerApps, Power BI visualizations, and automation in Power Automate (Build). We are always laying out the roadmap for candidate workloads for build out and automation on the platform (Roadmap). We continue
to build and nurture the management of the platform at an enterprise level (Enterprise Management), either in terms of incorporating advances in the technology or in nurturing the user community and citizen developers within the organization.

**Transition.** When an app, visualization, or automation component is ready for deployment to production and general use within the organization, it’s important to transition that workload out of its design-build development and into its long-term home. Many IT organizations refer to this as “Operations and Maintenance” (O&M), though regardless of the naming, the idea is that apps transition from a mode where they are actively built to a mode where they are actively supported for end users. This includes what we traditionally think of as “GoLive” or “cutover”, but also includes post-GoLive support, tuning and optimization, and--importantly--the answer to the ever-persistent question in software: “Who does the user call if this thing breaks in the middle of the night?”