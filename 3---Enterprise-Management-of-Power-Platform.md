Let’s spend some time thinking about enterprise management, our Track 3 in the Power Platform Adoption Framework.

Earlier we said that enterprise management is about establishing guard rails for the platform within the enterprise so professional and citizen developers can build beautiful and useful things with confidence that what they build will be managed, secured, and otherwise looked after in a compliant way following best practices.

# Pillars of Enterprise Management

So, what are those guard rails? Our framework proposes five big categories of items that need to be accounted for when implementing and maintaining enterprise management of the Power Platform.

**Program Management.** How do we organize to use and expand the platform across the enterprise effectively? Here we’re talking about organizational relationships (i.e., who “owns” the platform at an enterprise level, how the platform is funded, where that responsibility/accountability/authority lives within the organization) as well as staple concepts in business and IT such as project management and backlog management.

**Enterprise Architecture.** How do we set up our tenants and environments? What does our deployment pipeline look like? Are we leveraging DevOps and CI/CD practices and tools? How do we license and authenticate users? Here we’re primarily concerned with how the platform fits within the larger IT picture, from both a technical and governance perspective.

**Application Lifecycle Management.** How do we staff for the development of new workloads on the platform, i.e., citizen developers, in-house IT staff, or partner/contract support? Which development best practices do we employ? What does our configuration management look like? How do we manage our enterprise-level data model to ensure consistency and integrity of our data? Here we’re concerned with the actual nuts-and-bolts of building apps, visualizations, and automations.

**Mature Security Model.** Are there information assurance measures to which we must adhere? In the early days of platform adoption, we must take care to begin the work of adhering to these measures early enough in the process so that administrative matters don’t delay the deployment of our first workloads. How do we employ platform security within apps? Across apps? In the Common Data Service? What does our data loss prevention look like? How are we configuring policies within the tenant to actualize our security model? Here we’re concerned with securing our data, apps, and users from a technical and a policy/administrative perspective.

**User Empowerment.** Adopting Power Platform necessitates that user support go far beyond help desk services. How do we provide on-boarding and community management to our power users, citizen developers, and business owners? How do we grow and enable a vibrant user group community within the organization? Here we’re concerned with empowering users to achieve their best work, so they can take advantage of the no-code/low-code tools the platform offers. This is about a transitioning from a legacy model in which IT was the "giver of things" to a forward-thinking, user centric model in which IT is the "enabler of people".

# Nurturing the Community

Let’s consider the community for a moment as it is the user group community — particularly of citizen developers and power users — within an organization that makes Power Platform so compelling.

## Who Owns This?

This is one of the most important questions that an organization must answer at or near the
start of its platform adoption journey. Though IT organizations have traditionally “owned” new technology adoptions and long-term sustainment, Power Platform’s no-code/low-code tools make it appealing to those working in operational or functional roles within the organization
(i.e., “business users” rather than “IT”). This shift in thinking presents the question of ownership, specifically who in the organization should be responsible for driving the adoption and managing the platform long-term.
There are no indisputably correct answers here, though many early adopter enterprise-grade organizations have embraced the idea of building a Power Platform “Center of Excellence” (COE). The airline Virgin Atlantic, a noted and successful Power Platform early adopter, has named their COE “IT Lite”. Whatever you call it, this core group of platform “owners” must possess several key characteristics.

* Be capable of developing quick wins, proofs of concept, and larger solutions for “customers” around the business.
* Build durable partnerships through end-to-end engagement with business owners and the IT organization.
* Create a high-performing, high-trust culture; the COE will touch many areas of the organization and must be a trusted actor to drive adoption of new technology.

![Who owns this?](https://ukprdw.bn.files.1drv.com/y4mXDYCHdIgYPI0RzECbo5_GPb9LAoNh-oLNUg0o3nhWoMquezI6HFv014KKCg15XO_Ho-LdKr5Z8rmTgl2Fi6z08smuBwGdFE_lAx7vob8iB2jbzbrbv3XUl9WfVlk6wL3KuZ-n9hfFunyA6AKER_uIf7Yg8f4-HvnvyzZnjArIdM9i0j7LH2aSEPah_jxshDIq_xq_S_Gu6svb7wFlrWVBQ?width=2044&height=1084&cropmode=none)

Where this group lives on the organizational chart is a soft matter best left to the cultural characteristics of the larger organization itself. Some may find it fits naturally within an existing IT culture, while others may prefer to house the COE somewhere within the “business” (e.g., inside of an early-adopter operating unit, or a business transformation/innovation/strategic initiatives group). In any case, this decision should be made early in the adoption, and the COE must be empowered with authority to act on the platform’s behalf and a budget to support the adoption.

## Durable Partnerships

When we talk about durable partnerships, we’re distinguishing between many traditional software development projects that often treated partnerships between business units in a purely transactional way, versus the importance of creating partnerships around Power Platform that transcend a single app development effort.

In other words, a big part of the COE’s job is to build and nurture partnerships between business, IT, and the citizen developer user community on an ongoing basis rather than an ad hoc single-app-focused basis.

Best practices have emerged as to specific actions that may be undertaken to nurture these durable partnerships, and we expect that the global community around the platform will continue to grow and refine these in the future.

**Supporting IT**
* Use administrator dashboards, flows, and platform administrative data connectors to automate platform management and provide insights into platform usage
* Establish single archive (e.g., SharePoint) for technical white papers, development standards, transition/hand over documents, and other administrative material
* Keep abreast of technology advances, sharing updates and new features
* Host learning lunches and show and tell sessions to evangelize solutions within the organization
* Provide technical expertise to support Tier 3 help desk requests that cannot be solved via lower tiers of the IT help desk

**Supporting Business Units**
* Host drop-in hours to talk about business problems and technical challenges; these need not begin with Power Platform as the solution
* Facilitate road mapping (identification, analysis, and prioritization, i.e., “Track 2”) of candidate workloads for migration to the platform
* Lead co-design sessions wherein technical and business subject matter experts design PowerApps, Power BI, and Flow solutions to business-driven use cases
* Organize hackathons to solve business use cases in short, focused periods
* Keep abreast of technology advances, sharing updates and new features
* Host learning lunches and show and tell sessions to evangelize solutions within the organization

**Supporting the Community**
* Offer structured citizen developer onboarding training that provides newcomers with the baseline knowledge they need to be successful creators of no-code solutions within the organization; this may take the form of Microsoft’s App in a Day/Dashboard in a Day/Flow in a Day classes
* Develop re-usable components and templates that save time for citizen developers, and create technical and/or stylistic consistency throughout the organization
* Automate routine project management tasks, for example, if there are a series of things that every citizen developer must do before deploying a new app, automate the creation of those tasks in the new app creator’s Outlook task list
* Curate success stories of successful citizen creations, and encourage community growth and collaboration by sharing these throughout the organization
* Use Microsoft Teams to create a single communication, collaboration, and knowledge sharing hub for citizen developers across business units
* Establish learning paths for specific topics and disciplines through which citizen developers can further develop their skills

Perhaps most importantly, establish mentoring and coaching relationships amongst technical experts in the COE and the subject matter experts and citizen developers out in the business units. Citizen developers will be most successful (and their work will pose less risk being deployed to production) when they are mentored by technical experts when they are constantly able to reach back to solution architects and platform specialists to help them through thornier issues such as data modeling. Do not expect citizen developers to be technology experts; they are doing dabbling with the technology in service of their “day jobs”, not the other way around.