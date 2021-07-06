**This section is a work-in-progress, entirely new for the forthcoming _Power Platform Adoption Framework, Third Edition_. Please stick with us and share your own ideas as we continue to build it out.**

Which tools do we use to manage development, backlog, roadmap, and the platform itself? Will we deploy the CoE Starter Kit ("yes!")? If so, do we intend to further customize it (also, most likely "yes")? What must we do organizationally in order to establish and maintain the Center of Excellence itself? How do we organize to use and expand the platform across the enterprise effectively? Here we’re talking about organizational relationships (i.e., who “owns” the platform at an enterprise level, how the platform is funded, and where will that responsibility / accountability / authority lives within the organization). The dimensions for this pillar are:

* **Project Tooling** used to manage Power Platform work (e.g. Azure DevOps or Github)
* **Backlog Management** to track enterprise management governance support
* **Road Mapping** with business stakeholders prioritizing solutions to be built on the platform
* **CoE Establishment** of product ownership, location, funding, staffing, responsibilities
* **CoE Starter Kit** for monitoring, alerting, controlling, and securing Power Platform in the tenant

# Dimensions of Platform Management

## Project Tooling

Many IT organizations' first instinct here may be to manage their work with Power Platform using the same tooling (e.g. Azure DevOps, GitHub, Jira, etc.) through which they manage their work in other IT endeavors. There's nothing wrong with this, though there are some special considerations below that should be undertaken.

* At this level we are more concerned with overall portfolio management than we are with the tactical feature and user story level execution of app development. Consistency across enterprise-grade application development is surely important, but to scale your project tooling should also provide capabilities for workload road mapping across an entire portfolio of applications.

* As we will discuss in the [Application Lifecycle Management (ALM)](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4c-Application-Lifecycle-Mgmt) pillar, DevOps practices such as automated deployment pipelines and source control are facilitated for Power Platform via either Azure DevOps or GitHub. Therefor many organizations find it prudent to employ those tools in their project management approach as well.

* Some Microsoft partners have developed tooling specifically suited for managing and scaling Power Platform, so it is wise to investigate these options if and when selecting a partner with which to work.

## Backlog Management

There is an important distinction between backlog management for individual app development efforts and backlog management of the ongoing work to mature the organization's enterprise management and governance of Power Platform. Here we're mostly concerned about the latter, as in practice many larger organizations are quite decentralized in their management of the former. We applaud whatever extent to which consistency in development backlog management can be achieved across an organization, but here we're focusing on the matter at hand.

That said, the objective here is to establish mature tooling and business processes to handle work items needed to maintain and mature enterprise management. This includes some form of IT service management through which, for example, a business group might request that a new Power Platform environment be provisioned for them with certain access controls, data loss prevention, and other policies assigned.

## Road Mapping

The maturity (e.g. unaware, disarray, reactive, strategic, evolutionary) of the organization in this "Road Mapping" dimension is determined by the extent to which ongoing roadmap management as described in the framework's "[Business Value](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/5-Business-Value)" track is occurring. This dimension essentially assesses how well the organization is managing and progressing its roadmap, so refer to that section for guidance.

## CoE Establishment

Who Owns This?

This is one of the most important questions that _every_ organization must answer in its adoption journey. Though IT organizations have traditionally “owned” new technology and long-term sustainment, Power Platform’s no-code / low-code tools make it appealing to those working in operational or functional roles within the organization (i.e., “business users” rather than “IT”). This shift in thinking presents the question of ownership, specifically who in the organization should be responsible for driving the adoption and managing the platform long-term. 

Best practice that first emerged amongst many early adopter organizations, but which is now standard both for Microsoft and for the adoption framework is that of a Power Platform “Center of Excellence” (CoE). Whatever you call it, this core platform ownership must possess several key characteristics.

* Be capable of developing quick wins, proofs of concept, and larger solutions for “customers” throughout the organization.
* Build durable partnerships through end-to-end engagement with business owners and the IT organization.
* Create a high-performing, high-trust culture; the CoE will touch many areas of the organization and must be a trusted actor to drive adoption of new technology.

### Alignment within the Organization

Where this group lives on the organizational chart is to some extent a soft matter best left to the cultural characteristics of the larger organization itself. Some may find it fits naturally within an existing IT culture, while others may prefer to house the CoE somewhere within the “business” (e.g., inside of an operating unit or a business transformation/innovation/strategic initiatives group). In any case, this decision should be made early in the adoption, and the CoE must be empowered with authority to act on the platform’s behalf and a budget to support the adoption. 

There is significant risk in combining the duties of the Power Platform CoE with those of the organization’s Microsoft 365 / Modern Workplace team. Often the divergent responsibilities of growing an application platform and supporting productivity functionality lead combined teams to perform poorly in one or both functions. Therefor the recommended best practice is to clearly divide responsibility here whilst creating the expectation that both teams will work together closely.

### Alignment of Responsibilities

The CoE's organization should be aligned closely with the Enterprise Management Maturity Model in order to ensure that responsibilities are clear and that each of the pillars is properly looked after. Most organizations follow one of three approaches to CoE organization and assignment of responsibilities. 

These approaches do not suggest that a single person will be doing all of the work to support and mature each dimension, rather that there are clear lines of responsibility and accountability within the CoE and broader IT organization. For example, "Tiered Support" concerns the ability of an IT help desk to resolve to Power Platform cases; these needs will most often be met through an existing help desk operation. Similarly, both "License Management" and "User Management" are likely already accounted for via existing employee on-boarding and group management policies, so it may be best to integrate Power Platform provisioning into that process. The provisioning and maintenance of "Environments" and "Data Loss Prevention" policies may be best carried out by an existing cloud infrastructure team. These considerations are highly specific to each individual organization, so we'll not further belabor them here.

#### Approach A: Individual Pillar Responsibility

Assign a different yet specific person (or team, in larger organizations) responsibility for each pillar, i.e. a single person "owns" Platform Management, another Enterprise Architecture, etc. This is an ideal and tidy arrangement, but is often impractical due to budget constraints or pre-existing organizational dynamics.

![Power Platform CoE alignment of responsibilities, Approach A](https://bn02pap001files.storage.live.com/y4mzV7CgUOa58dsnSVIrpgmUuEHv4Tsqwra3novHoFlD3wfETMhHsCufZ6FAy1xV_UePeH7hcYuqculi28JevzLBPPZXCIaj1QIKYVf7sUKPfaS9lyX6HxvteVMng-hoDpOlkCnVOYtQ0ewzqpbPrJjyTI2IaKhfazRJKJsxGZSUf_cpJS99PCZe-_Gp8p0efOA?width=1024&height=465&cropmode=none)

#### Approach B: Combined Pillar Responsibility 

A smaller number of individuals or teams each own one or more pillars, i.e. someone owns Platform Management, someone else owns both Enterprise Architecture and Application Lifecycle Management, etc.

_Note that the diagram below is illustrative only, and that each organization will want to delineate responsibilities in a way that makes sense given its own circumstances._

![Power Platform CoE alignment of responsibilities, Approach B](https://bn02pap001files.storage.live.com/y4mp_wg8C6xZpXSV6lcEFyHLeAIen631btdgzIS9-PXWYzM0KbL3sAWRhZfiqOE6k1YjrVTKT18YwwgQ3zatRdURlyCLbgYAgA0tSjwsjZt14ePMXEH1kralaf1xFFIi9RKyjVDfCS5u54HkkIGxYmDeC50ksio03cwQ-3IFfJyLTJRxXnudEqBWFlmoqK_9e75?width=1024&height=465&cropmode=none)

#### Approach C: Individual Dimension Responsibility

When pillar by pillar ownership is not practical, each dimension is assigned out so that an individual or team might own just one dimension, or conversely might own multiple dimensions from several different pillars. This approach is most common in practice, requiring dimension-by-dimension assignment of responsibilities based on expertise, budget imperatives, or pre-existing roles. It’s important to sort this out and keep it current.

_Note that the diagram below is illustrative only, and that each organization will want to delineate responsibilities in a way that makes sense given its own circumstances._

![Power Platform CoE alignment of responsibilities, Approach C](https://bn02pap001files.storage.live.com/y4mUrrxssLPpjolaOnXUkvZgeSFdxL3_Lv88XkBE5oI_fO2rllCiKys00RciMX1mvax5wmRnFWyuoANdlS_UA6dADyZdR6iLub7Nip5eoxZ4CF9bJLChO1e_qMQRDqE_AF-COXFPdiFEDSuOcsewiFpaOCyXOwQdofn33Z9FIj2VSmqa_5uoSXNT5f0ECAP7QWG?width=1024&height=465&cropmode=none)

## CoE Starter Kit

Microsoft's "Center of Excellence (CoE) Starter Kit" provides the CoE (and IT management broadly) with a robust set of tools to manage and govern Power Platform within an organization's tenant. The kit is itself a combination of Power Apps, Power Automate, and Power BI components. It is to be deployed into a Power Platform environment provisioned with Dataverse, so thus requires that the deploying organization have obtained some number of premium Power Apps licenses in order to manage the platform more broadly. This is the case even if the organization plans to focus overall Power Platform use on "productivity" applications (see "[Environmental Architecture Model](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4b-Enterprise-Architecture#environments)") available via capabilities in Microsoft 365 licenses only.

The [CoE Starter Kit components are available to all on GitHub](https://github.com/microsoft/powerapps-tools/tree/master/Administration/CoEStarterKit). GitHub provides the authoritative source of information concerning the toolkit, so will not be "reprinted" here in the Power Platform Adoption Framework. However, the introduction below is current from that Microsoft-provided material as of 31 March 2020.

> The Center of Excellence (CoE) Starter Kit is a set of templates that are designed to help develop a strategy for adopting, maintaining and supporting the Power Platform, with a focus on Power Apps and Power Automate. The kit includes multiple Power Apps and Power BI analytics reports to view and interact with the data collected. The kit also provides several assets that provide templates and suggested patterns and practices for implementing CoE efforts. The assets part of the CoE Starter Kit should be seen as a template from which you inherit your individual solution or can serve as inspiration for implementing your own apps and flows.

The following additional best practices apply to the CoE Starter Kit.

**CoE Starter Kit ≠ Center of Excellence.** Power Platform must be secured in any case, even if the organization has chosen to not embrace the Center of Excellence Model (and therefor not create a CoE). The adoption framework strongly recommends against this, but it is important distinction in saying that the CoE Starter Kit should be deployed in order to provide IT the tools to manage and govern the platform regardless of whether a CoE has been established organizationally.

**Starter Kit is just the start.** Conversely, installing the CoE Starter Kit does not mean that you have established a fully functioning CoE. The most important word here is, perhaps, "starter". In other words, the kit provides a starting point and a toolset for beginning to manage and govern the platform, but absent configuration / customization in order to meet the needs of the organization, as well as human processes to govern the platform, the kit itself will be insufficient. Securing the platform / installing the "Starter Kit" does not mean that you've done what's necessary to actually adopt, manage, and govern the platform.

**Make the CoE Starter Kit part of your ALM.** The starter kit is deployed as a managed solution. Many organizations find it necessary to further customize the kit's components in order to meet their specific needs. It is therefor wise to build proper ALM in the form of a deployment pipeline around the kit. This means establishing environments for "CoE DEV", "CoE TEST", and "CoE PROD". The CoE Starter Kit solution should be deployed to each as a _managed_ solution. A "CoE Customizations" solution should then be established as _unmanaged_ in DEV; customizations to the starter kit should be made here. Those customizations should then be pushed as a _managed_ solution to TEST and then to PROD. It is feasible that the CoE solutions could be pushed to the organization's "Critical" PROD environment (see "[Environmental Architecture Model](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4b-Enterprise-Architecture#environments)") if a dedicated CoE PROD environment were not desired.