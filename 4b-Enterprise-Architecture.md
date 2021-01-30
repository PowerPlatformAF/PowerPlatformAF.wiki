**This section is a work-in-progress, entirely new for the forthcoming _Power Platform Adoption Framework, Third Edition_. Please stick with us and share your own ideas as we continue to build it out.**

# Overview of Enterprise Architecture

Enterprise management and governance of the platform cannot be effective if we've not architected the platform for scale within the organization.

How do we set up Power Platform environments within the tenant, and use that architecture in order to support other pillars such as ALM and maturing our security model? How do we license and authenticate users? Which re-usable components shall we supply to developers (and how shall we supply them)? Are there other data sources in the organization's overall data ecosystem (e.g. data warehouse, Azure data services, etc.) for which we need to account and possible integrate? Here we’re primarily concerned with how the platform fits within the larger IT picture, from both a technical and governance perspective. The dimensions for this pillar are:

* **Authentication** to Power Platform using Azure Active Directory (AAD) and Microsoft 365
* **Environments** architected in accordance with the Environmental Architecture Model best practice
* **License Management** and assignment within the Microsoft 365 tenant
* **Reusable Components** including base solution, templates and branding, standard controls, etc.
* **Data Ecosystem** of other data stores (e.g. data warehouse, other systems, etc.) we must consider

# Dimensions of Enterprise Architecture

## Authentication

## Environments

The **Environmental Architecture Model** is the standard organizations whose Power Platform footprint has grown quite large and report struggling with a workable model architecting the platform across multiple environments. Questions such as “How do we ensure mission-critical workloads are not disturbed by citizen developers” and “Should an environment be owned by central IT or business units themselves” are common.

These challenges reinforce the importance of the “Enterprise Architecture” pillar in general and the importance of sound environmental planning from the very start of the adoption in particular.

It is important to segment all workloads by criticality. In other words, all production workloads across the organization should be categorized as either Productivity, Important, or Critical as shown below.

![Segmenting Power Platform Workloads by Criticality](https://wcs3pq.bn.files.1drv.com/y4miQ4U8zIcAphJv_Bqf0Ca8UUi8H-nQjyArf_srkCnnTH_PJ_PxL5SPHqPROVT8C9YNJ4_m4hcvdlqb22I00PccyY3WTIK_zdfUIHXbN237fFWtGD5P2MTHsboWHTwr24SjSx4M6c3jqO62hR50aZ6sZ0AybmPRF7jPqmzT19iDBGj-qwEno-Kq_atf5F9MvtK-LLsPKeaXIeK7WplAar3HA?width=1024&height=376&cropmode=none)

From there we can apply the Adoption Framework’s Environmental Architecture Model shown in the diagram below.

![Environmental Architecture Model](https://bn02pap001files.storage.live.com/y4mnzhczdgRe7pfbLVeRK0194DrV8DVDI7soCq3xCuaO_QrClj5S-ObGzUpeEUmE0_qxU86iUGTMZbfEBo8Dw-xXyHAKzXUbre7lm-pIm7uThLpJ6MmI_3UKkANv7r4zKKfG3oLJk5Bx2PgyGkc8kd13ehEeJTfm69FDQMjRtk5Dn_dRScUMBwEGdeMYUf6BUDB?width=1024&height=491&cropmode=none)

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
	
* Microsoft Dataverse is the data source native to Power Platform, and should be considered the default data source for important, critical, and some more sophisticated productivity workloads. Note that "Dataverse for Teams" environments inside of Teams can be fundamentally thought of as "Dataverse Light" in that they offer a similar relational database experience to Dataverse, but do not offer the full schema, and are feature limited.
	
* Azure data services can provide an alternative to Dataverse in organizations with significant pre-existing Azure data investments / infrastructure. However, significant functionality--particularly within Power Apps (e.g. the ability to create model-driven apps)--is sacrificed when using Azure as a data source.

Microsoft has addressed this topic with additional guidance in a blog post of 30 October 2019: [Establishing an Environment Strategy for Microsoft Power Platform](https://powerapps.microsoft.com/en-us/blog/establishing-an-environment-strategy-for-microsoft-power-platform/).

## License Management

## Reusable Components

## Data Ecosystem