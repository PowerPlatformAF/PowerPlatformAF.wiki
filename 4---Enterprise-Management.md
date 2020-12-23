Let’s spend some time thinking about enterprise management and governance, one of the tracks in the Power Platform Adoption Framework.

Earlier we said that enterprise management is about establishing guard rails for the platform within the enterprise so developers can build beautiful and useful things with confidence that what they build will be managed, secured, and otherwise looked after in a compliant way following best practices.

# Pillars of Enterprise Management

So, what are those guard rails? The framework recommends five big categories--we call them "pillars"--each with a set of "dimensions" beneath them that need to be accounted for when implementing and maintaining enterprise management of the Power Platform. The five pillars and their 22 component dimensions are shown in the diagram below.

![Pillars of Enterprise Management for Power Platform](https://bn02pap001files.storage.live.com/y4maylUM9-4J37HH1si_zr41ymI-5tQRcKSpw9z4IpIpWKN-n-4wGvO4nzSPTH73WDV3eFj6Bmrul7bxsDqr0VRC4EKmWW3O9egeRSFK6ygbiw9IQd1QKpPSRz8kn6pWWAFk5Tl5hAMejI7yC9bsiKHTeBMUE0JdtlLWQuijrzDaAzxvbFqvAus9LAjliXuhO8T?width=1024&height=254&cropmode=none)

Microsoft partner companies and consultancies will often have developed specific approaches--"playbooks", we call them--to adopting and scaling Power Platform. So, if you're working with a partner, we recommend that you expect them to have experience using these best practice enterprise management dimensions whilst having also built their specific playbook around them.

## Understanding the Pillars and their Dimensions

We'll explain each of the five pillars and their 22 component dimensions below. Organizations may in some cases choose to set aside a particular dimension for a variety of reasons. What's important here is that you _account_ for each dimension, either making a specific plan to mature each one, or being explicit in determining that a particular dimension is not necessary in your circumstances.

### Platform Management

Which tools do we use to manage development, backlog, road map, and the platform itself? Will we deploy the CoE Starter Kit (yes!)? If so, do we intend to further customize it? What must we do organizationally in order to establish and maintain the Center of Excellence itself? How do we organize to use and expand the platform across the enterprise effectively? Here we’re talking about organizational relationships (i.e., who “owns” the platform at an enterprise level, how the platform is funded, and where will that responsibility / accountability / authority lives within the organization). The dimensions for this pillar are:

* **Project Tooling** used to manage Power Platform work (e.g. Azure DevOps or Github)
* **Backlog Management** to track enterprise management governance support
* **Road Mapping** with business stakeholders prioritizing solutions to be built on the platform
* **CoE Starter Kit** for monitoring, alerting, controlling, and securing Power Platform in the tenant
* **CoE Establishment** of product ownership, location, funding, staffing, responsibilities

### Enterprise Architecture

How do we set up Power Platform environments within the tenant, and use that architecture in order to support other pillars such as ALM and maturing our security model? How do we license and authenticate users? Which re-usable components shall we supply to developers (and how shall we supply them)? Are there other data sources in the organization's overall data ecosystem (e.g. data warehouse, Azure data services, etc.) for which we need to account and possible integrate? Here we’re primarily concerned with how the platform fits within the larger IT picture, from both a technical and governance perspective. The dimensions for this pillar are:

* **Authentication** to Power Platform using Azure Active Directory (AAD) and Microsoft 365
* **Environments** architected in accordance with the Environmental Architecture Model best practice (more on that to follow below)
* **License Management** and assignment within the Microsoft 365 tenant
* **Reusable Components** including base solution, templates and branding, standard controls, etc.
* **Data Ecosystem** of other data stores (e.g. data warehouse, other systems, etc.) we must consider

### Application Lifecycle Management

Who develops new and migrates existing workloads on the platform, i.e., citizen developers, Power Platform developers on the in-house IT staff or CoE, or with contracted support from a Microsoft partner (usually some combination of the three)? Which development best practices do we employ? How do we configure and manage the deployment pipeline and source control? Are we leveraging DevOps and CI/CD practices and tools? What does our configuration management look like, for example, how do we manage our enterprise-level data model to ensure consistency and integrity of our data? Here we’re concerned with the actual nuts-and-bolts of building apps, visualizations, and automations. The dimensions for this pillar are:

* **Developers** who will be creating solutions on the platform (full-time IT developers, citizen developers, or a combination?)
* **Developer Standards** (and enforcement) applied to those developing on the platform
* **Source Control** tools (e.g. Azure DevOps or Github) and automation that we will use for ALM of Power Platform solutions
* **Deployment Pipeline** tools (again, ADO or Github) and automation that we will use with our environmental architecture

### Mature Security Model

Are there security accreditation measures to which we must adhere? In the early days of platform adoption, we must take care to begin the work of adhering to these measures early enough in the process so that administrative matters don’t delay the deployment of our first workloads. How do we employ platform security within apps? Across apps? In the Common Data Service? What does our data loss prevention for data connectors look like? How are we configuring policies within the tenant to actualize our security model? Here we’re concerned with securing our data, apps, and users from a technical and a policy/administrative perspective. The dimensions for this pillar are:

* **Security Accreditation** via internal processes that many enterprise organizations require to certify the platform for use
* **Platform Security** best practices employed to secure Power Platform in the Microsoft 365 tenant, often via integration with existing models
* **User Management** platform security via user access, roles, and permissions
* **Data Loss Prevention** (DLP) strategy around data connectors implemented via DLP policies

### User Empowerment

Adopting Power Platform necessitates that user support go far beyond help desk services. How do we provide on-boarding and community management to our power users, citizen developers, and business owners? How do we grow and enable a vibrant user group community within the organization? Here we’re concerned with empowering users to achieve their best work, so they can take advantage of the no-code/low-code tools the platform offers. This is about a transitioning from a legacy model in which IT was the "giver of things" to a forward-thinking, user centric model in which IT is the "enabler of people". The dimensions for this pillar are:

* **Tiered Support** often via IT help desk in order to support end user help requests
* **Business Onboarding** of groups that we are targeting for the platform
* **Citizen Developers** potentially using Power Platform, and if so, what are our expectations of them?
* **Community Nurturing** best practices to grow support the internal Power Platform community over time

## Initial Strategies for Enterprise Management

Different organizations have different goals for the platform, at least initially. For example, some organizations initially seek to establish the platform to a minimal level required to begin operating. Others seek to establish it in support of a limited number of higher-criticality workloads, whilst yet others seek to establish the platform to support a wide range of many workloads. This variance of goals necessarily leads different organizations to value different enterprise management pillars and dimensions in the early stages of their Power Platform adoption. We have created several strategies aligned to real-world situations discussed below.

### Minimum Viable Platform (MVP) 
MVP seeks a base-level of maturity for the dimensions most essential to responsibly operate the platform. It is best suited for situations where time is of the essence such establishing the platform to meet rapidly emerging requirements such as those surrounding the COVID-19 pandemic, Return to Work, etc. or in cases where the technology is already in "shadow" use across the organization, and minimal governance is required in order to reduce risk in the immediate term. The MVP will almost always be expanded via a follow-on strategy to further mature enterprise management once the immediate need has been met. Recommended focus pillars and dimensions for this strategy are shown in the diagram below. Note that dimensions not considered essential for this strategy are greyed out and unbolded.

![Power Platform Minimum Viable Platform (MVP) Strategy](https://bn02pap001files.storage.live.com/y4mg87psYFJI2FKtoRnNU9CskvWbjnVE0Ecu5EspqnDgaJwen0faqqm8-W-dqsaEh0WHHcDEAbYuBOYlxtDLC0PB0qSA2zwHyPAz4Hn1F_6knRbLq_8fL5qYY20Lez7F9BtT4zdDGiYYwAfsrw_c6QplBqDw_UHGfehqeFVUi0faQEvofcIkwezs0UbFTGb17Rs?width=1024&height=255&cropmode=none)

### Limited High-Impact Deployment
This strategy seeks a more long-term, yet limited establishment of the platform to support higher-value workloads. It differs from the MVP concept in that it is more permanent, and is common in situations where the organization is deploying (e.g.) Microsoft Dynamics applications or a limited number of complex custom applications, but is not planning to open the platform for citizen developers. These types of deployments may, once complete, be matured into a "Whole-of-Platform" strategy as the organization's needs expand and/or the organization decides to open the platform for citizen developers. Recommended focus pillars and dimensions for this strategy are shown in the diagram below. Note that dimensions not considered essential for this strategy are greyed out and unbolded.

![Power Limited High-Impact Deployment Strategy](https://bn02pap001files.storage.live.com/y4mY6sicamoiQMU2aaPaUAArluC_U7Ycl-eAdhW3LMqAgZCr8ACmS-HzAWJrFGgNqhVWpkDTf8aLsTxB7lZsIEbabJlIMgTzwWB6Nxvc0tfe6YWq3F3z0f8YVRteDuW6O-9RagRsswPLKGp3VJDJYDBE2ono4FQSqNr8HFQfKUg1jOhDNH5r3WMrKA9S9zu6B5b?width=1024&height=255&cropmode=none)

*The **Data Ecosystem** dimension should be a focus of this strategy in all cases where integration with any other data source is required.

### Whole-of-Platform
The all-inclusive strategy seeks to fully deploy the platform to meet a wide range of needs. These could include the development and/or migration of many workloads to the platform, the inclusion of citizen developers, or a combination. The key characteristic is that we are enabling the platform for _many_ workloads and use cases over an extended period of time, and thus wish to fully account for most or all of the enterprise management dimensions.

All enterprise management pillars and dimensions (discussed previously) should be accounted for in Whole-of-Platform scenarios. As in all cases, the organization may opt to discard a dimension, but should at the very least consider every dimension and make a purposeful decision to mature or set aside each specific dimension. 

For example, it is possible that an organization employing a Whole-of-Platform strategy may wish to focus platform use on important or critical workloads developed by full-time, IT focused developers. In other words, the organization would be choosing to _not_ open the platform for citizen developer use. In this case, the organization might choose to set aside or delay work on the "Citizen Developers" and "Community Nurturing" dimensions.

# Who Owns This?

This is one of the most important questions that an organization must answer at or near the start of its platform adoption journey. Though IT organizations have traditionally “owned” new technology adoptions and long-term sustainment, Power Platform’s no-code/low-code tools make it appealing to those working in operational or functional roles within the organization (i.e., “business users” rather than “IT”). This shift in thinking presents the question of ownership, specifically who in the organization should be responsible for driving the adoption and managing the platform long-term. 

Best practice that first emerged amongst many early adopter organizations, but which is now standard both for Microsoft and for the adoption framework is that of a Power Platform “Center of Excellence” (CoE). The airline Virgin Atlantic, a noted and successful Power Platform early adopter, has named their CoE “IT Lite”. Whatever you call it, this core group of platform “owners” must possess several key characteristics.

* Be capable of developing quick wins, proofs of concept, and larger solutions for “customers” around the business.
* Build durable partnerships through end-to-end engagement with business owners and the IT organization.
* Create a high-performing, high-trust culture; the CoE will touch many areas of the organization and must be a trusted actor to drive adoption of new technology.

![Who owns this?](https://ukprdw.bn.files.1drv.com/y4mXDYCHdIgYPI0RzECbo5_GPb9LAoNh-oLNUg0o3nhWoMquezI6HFv014KKCg15XO_Ho-LdKr5Z8rmTgl2Fi6z08smuBwGdFE_lAx7vob8iB2jbzbrbv3XUl9WfVlk6wL3KuZ-n9hfFunyA6AKER_uIf7Yg8f4-HvnvyzZnjArIdM9i0j7LH2aSEPah_jxshDIq_xq_S_Gu6svb7wFlrWVBQ?width=2044&height=1084&cropmode=none)

Where this group lives on the organizational chart is to some extent a soft matter best left to the cultural characteristics of the larger organization itself. Some may find it fits naturally within an existing IT culture, while others may prefer to house the CoE somewhere within the “business” (e.g., inside of an early-adopter operating unit, or a business transformation/innovation/strategic initiatives group). In any case, this decision should be made early in the adoption, and the CoE must be empowered with authority to act on the platform’s behalf and a budget to support the adoption. 

There is significant risk in combining the duties of the Power Platform CoE with those of the organization’s Office 365 team. Often the divergent responsibilities of growing an application platform and supporting productivity functionality lead combined teams to perform poorly in one or both functions. Therefor the recommended best practice is to clearly divide responsibility here whilst creating the expectation that both teams will work together closely.

# Architecting for Scale

Enterprise management and governance of the platform cannot be effective if we've not architected the platform for scale within the organization. 

## Center of Excellence Starter Kit

Microsoft has created the "Center of Excellence Starter Kit" in order to provide the CoE (and IT management broadly) with a robust set of tools to manage and govern Power Platform within an organization's 365 tenant. The kit is itself a combination of Power Apps, Power Automate, and Power BI components. It is to be deployed into a Power Platform environment provisioned with Dataverse, so thus requires that the deploying organization have obtained some number of premium Power Apps licenses in order to manage the platform more broadly. This is the case even if the organization plans to focus overall Power Platform use on "productivity" applications (see "[Environmental Architecture Model](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management#environmental-architecture-model)" below) available via capabilities in Microsoft 365 licenses only.

The [CoE Starter Kit components are available to all on GitHub](https://github.com/microsoft/powerapps-tools/tree/master/Administration/CoEStarterKit). GitHub provides the authoritative source of information concerning the toolkit, so will not be "reprinted" here in the Power Platform Adoption Framework. However, the introduction below is current from that Microsoft-provided material as of 31 March 2020.

> The Center of Excellence (CoE) Starter Kit is a set of templates that are designed to help develop a strategy for adopting, maintaining and supporting the Power Platform, with a focus on Power Apps and Power Automate. The kit includes multiple Power Apps and Power BI analytics reports to view and interact with the data collected. The kit also provides several assets that provide templates and suggested patterns and practices for implementing CoE efforts. The assets part of the CoE Starter Kit should be seen as a template from which you inherit your individual solution or can serve as inspiration for implementing your own apps and flows.

The following additional best practices apply to the CoE Starter Kit.

**CoE Starter Kit ≠ Center of Excellence.** Power Platform must be secured in any case, even if the organization has chosen to not embrace the Center of Excellence Model (and therefor not create a CoE). The adoption framework strongly recommends against this, but it is important distinction in saying that the CoE Starter Kit should be deployed in order to provide IT the tools to manage and govern the platform regardless of whether a CoE has been established organizationally.

**Starter Kit is just the start.** Conversely, installing the CoE Starter Kit does not mean that you have established a fully functioning CoE. The most important word here is, perhaps, "starter". In other words, the kit provides a starting point and a toolset for beginning to manage and govern the platform, but absent configuration / customization in order to meet the needs of the organization, as well as human processes to govern the platform, the kit itself will be insufficient. Securing the platform / installing the "Starter Kit" does not mean that you've done what's necessary to actually adopt, manage, and govern the platform.

**Make the CoE Starter Kit part of your ALM.** The starter kit is deployed as a managed solution. Many organizations find it necessary to further customize the kit's components in order to meet their specific needs. It is therefor wise to build proper ALM in the form of a deployment pipeline around the kit. This means establishing environments for "CoE DEV", "CoE TEST", and "CoE PROD". The CoE Starter Kit solution should be deployed to each as a _managed_ solution. A "CoE Customizations" solution should then be established as _unmanaged_ in DEV; customizations to the starter kit should be made here. Those customizations should then be pushed as a _managed_ solution to TEST and then to PROD. It is feasible that the CoE solutions could be pushed to the organization's "Critical" PROD environment (see "[Environmental Architecture Model](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4---Enterprise-Management#environmental-architecture-model)" below) if a dedicated CoE PROD environment were not desired.

## Environmental Architecture Model

Organizations whose Power Platform footprint has grown quite large sometimes report struggling with a workable model architecting the platform across multiple environments. Questions such as “How do we ensure mission-critical workloads are not disturbed by citizen developers” and “Should an environment be owned by central IT or business units themselves” are common.

These challenges reinforce the importance of the “Enterprise Architecture” pillar in general and the importance of sound environmental planning from the very start of the adoption in particular.

It is important to segment all workloads by criticality. In other words, all production workloads across the organization should be categorized as either Productivity, Important, or Critical as shown below.

![Segmenting Power Platform Workloads by Criticality](https://wcs3pq.bn.files.1drv.com/y4miQ4U8zIcAphJv_Bqf0Ca8UUi8H-nQjyArf_srkCnnTH_PJ_PxL5SPHqPROVT8C9YNJ4_m4hcvdlqb22I00PccyY3WTIK_zdfUIHXbN237fFWtGD5P2MTHsboWHTwr24SjSx4M6c3jqO62hR50aZ6sZ0AybmPRF7jPqmzT19iDBGj-qwEno-Kq_atf5F9MvtK-LLsPKeaXIeK7WplAar3HA?width=1024&height=376&cropmode=none)

From there we can apply the Adoption Framework’s Environmental Architecture Model shown in the diagram below.

![Environmental Architecture Model](https://jglzva.bn.files.1drv.com/y4m20zMuxpMJ-4SX_sP8X-5Iwo1Vy-Hp415m0cCxJZzFwWqk7NBjLJXXvIN7TFgBwXi-Q3FHkl33bZYSQabieJL0GMCSpchfscr48H7VPW3aGSLXPDem3r4wafQFBWtuVp1TJNZiufXtXzG876Ch0Y9EameT1tws_3V8kf7on5ZLbs91G-3yxqn3oGTD6roHF-sFgSYraoBWvv8GxBDCkpoUg?width=3822&height=1838&cropmode=none)

Here we have “Centralized Responsibility” (less and more) running along the vertical axis. There are generally three levels of centralization of responsibility for an environment and the workloads that it contains:

* **Central IT**. These environments are proactively managed by a central IT organization. The definition of “central” might vary depending on the organization (e.g. quasi-independent subsidiaries may have their own “Central IT”), but the fundamental idea here is that these environments are wholly owned by an element of the organization focused on IT.

* **Business Group**. These environments are owned by the business units within the organization, though they are to be proactively managed by IT personnel embedded in those business units. In these scenarios, the central IT organization may have provisioned the environment or provided guidelines to business units in managing that environment, but the central premise is that them management and support of that environment is fundamentally the responsibility of the owning business unit.

* **Teams**. These environments are associated to a team within Microsoft Teams, and provide a relational data service known as "Dataverse for Teams" (formerly "Project Oakdale) upon which Power Apps may be built inside of Teams. Think of this data service as "Dataverse Light". These environments are "owned" by Central IT to the extent in which they may be managed in the Power Platform Admin Center (PPAC) and visible in the CoE Starter Kit, though they are directly managed as part of the team to which they are associated. They are therefor fundamentally the responsibility of the owning team.
	
* **Localized Productivity**. These environments are generally highly unmanaged, provisioned essentially for the purpose of providing citizen developers a place to deploy apps categorized as “Productivity”. Many organizations choose to use the Power Platform “Default” environment for this purpose, often re-naming that environment as “Productivity” or “Local Productivity”.

Beneath the tiers of responsibility we have the criteria of impact, complexity, and scope that we established above in segmenting workloads by criticality.

”Criticality of Workload” (lower to higher) runs along the horizontal axis. Environments should then be created in order to house apps that align the critical, important, and productivity categorization to ownership as shown in the diagram. Note that the three-stack of environments indicates that best practice here is establish application lifecycle management best practices (e.g. DEV > TEST > PROD)—-using automation where possible—-and to not ever commit changes directly in production.

Finally, the Environmental Architecture Model suggests best practice for data storage along the spectrum of criticality:

* Excel should be used sparingly, if ever, and only to provide data storage for the most basic and temporary workloads.
	
* SharePoint is an acceptable best practice data storage for productivity workloads built by citizen developers, but should be avoided for more advanced productivity and certainly for important and critical workloads.
	
* Common Data Service is the data source native to Power Platform, and should be considered the default data source for important, critical, and some more sophisticated productivity workloads. Note that "Dataverse for Teams" environments inside of Teams can be fundamentally thought of as "Dataverse Light" in that they offer a similar relational database experience to Dataverse, but do not offer the full schema, and are feature limited.
	
* Azure data services can provide an alternative to Dataverse in organizations with significant pre-existing Azure data investments / infrastructure. However, significant functionality--particularly within Power Apps (e.g. the ability to create model-driven apps)--is sacrificed when using Azure as a data source.

Microsoft has addressed this topic with additional guidance in a blog post of 30 October 2019: [Establishing an Environment Strategy for Microsoft Power Platform](https://powerapps.microsoft.com/en-us/blog/establishing-an-environment-strategy-for-microsoft-power-platform/).