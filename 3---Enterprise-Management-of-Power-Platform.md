Let’s spend some time thinking about enterprise management, our Track 3 in the Power Platform Adoption Framework.

Earlier we said that enterprise management is about establishing guard rails for the platform within the enterprise so professional and citizen developers can build beautiful and useful things with confidence that what they build will be managed, secured, and otherwise looked after in a compliant way following best practices.

# Pillars of Enterprise Management

So, what are those guard rails? Our framework proposes five big categories of items that need to be accounted for when implementing and maintaining enterprise management of the Power Platform.

**Program Management.** How do we organize to use and expand the platform across the enterprise effectively? Here we’re talking about organizational relationships (i.e., who “owns” the platform at an enterprise level, how the platform is funded, where that responsibility/accountability/authority lives within the organization) as well as staple concepts in business and IT such as project management and backlog management.

**Enterprise Architecture.** How do we set up our tenants and environments? What does our deployment pipeline look like? Are we leveraging DevOps and CI/CD practices and tools? How do we license and authenticate users? Here we’re primarily concerned with how the platform fits within the larger IT picture, from both a technical and governance perspective.

**Application Lifecycle Management.** How do we staff for the development of new workloads on the platform, i.e., citizen developers, in-house IT staff, or partner/contract support? Which development best practices do we employ? What does our configuration management look like? How do we manage our enterprise-level data model to ensure consistency and integrity of our data? Here we’re concerned with the actual nuts-and-bolts of building apps, visualizations, and automations.

**Mature Security Model.** Are there information assurance measures to which we must adhere? In the early days of platform adoption, we must take care to begin the work of adhering to these measures early enough in the process so that administrative matters don’t delay the deployment of our first workloads. How do we employ platform security within apps? Across apps? In the Common Data Service? What does our data loss prevention look like? How are we configuring policies within the tenant to actualize our security model? Here we’re concerned with securing our data, apps, and users from a technical and a policy/administrative perspective.

**User Empowerment.** Adopting Power Platform necessitates that user support go far beyond help desk services. How do we provide on-boarding and community management to our power users, citizen developers, and business owners? How do we grow and enable a vibrant user group community within the organization? Here we’re concerned with empowering users to achieve their best work, so they can take advantage of the no-code/low-code tools the platform offers. This is about a transitioning from a legacy model in which IT was the "giver of things" to a forward-thinking, user centric model in which IT is the "enabler of people".

# Who Owns This?

This is one of the most important questions that an organization must answer at or near the start of its platform adoption journey. Though IT organizations have traditionally “owned” new technology adoptions and long-term sustainment, Power Platform’s no-code/low-code tools make it appealing to those working in operational or functional roles within the organization (i.e., “business users” rather than “IT”). This shift in thinking presents the question of ownership, specifically who in the organization should be responsible for driving the adoption and managing the platform long-term. 

Best practice that first emerged amongst many early adopter organizations, but which is now standard both for Microsoft and for the adoption framework is that of a Power Platform “Center of Excellence” (COE). The airline Virgin Atlantic, a noted and successful Power Platform early adopter, has named their COE “IT Lite”. Whatever you call it, this core group of platform “owners” must possess several key characteristics.

* Be capable of developing quick wins, proofs of concept, and larger solutions for “customers” around the business.
* Build durable partnerships through end-to-end engagement with business owners and the IT organization.
* Create a high-performing, high-trust culture; the COE will touch many areas of the organization and must be a trusted actor to drive adoption of new technology.

![Who owns this?](https://ukprdw.bn.files.1drv.com/y4mXDYCHdIgYPI0RzECbo5_GPb9LAoNh-oLNUg0o3nhWoMquezI6HFv014KKCg15XO_Ho-LdKr5Z8rmTgl2Fi6z08smuBwGdFE_lAx7vob8iB2jbzbrbv3XUl9WfVlk6wL3KuZ-n9hfFunyA6AKER_uIf7Yg8f4-HvnvyzZnjArIdM9i0j7LH2aSEPah_jxshDIq_xq_S_Gu6svb7wFlrWVBQ?width=2044&height=1084&cropmode=none)

Where this group lives on the organizational chart is to some extent a soft matter best left to the cultural characteristics of the larger organization itself. Some may find it fits naturally within an existing IT culture, while others may prefer to house the COE somewhere within the “business” (e.g., inside of an early-adopter operating unit, or a business transformation/innovation/strategic initiatives group). In any case, this decision should be made early in the adoption, and the COE must be empowered with authority to act on the platform’s behalf and a budget to support the adoption. 

There is significant risk in combining the duties of the Power Platform COE with those of the organization’s Office 365 team. Often the divergent responsibilities of growing an application platform and supporting productivity functionality lead combined teams to performing poorly in one or both functions. Therefor the recommended best practice is to clearly divide responsibility here whilst creating the expectation that both teams will work together closely.