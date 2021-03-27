Let’s spend some time thinking about enterprise management and governance, one of the tracks in the Power Platform Adoption Framework.

Earlier we said that enterprise management is about establishing guard rails for the platform within the enterprise so developers can build beautiful and useful things with confidence that what they build will be managed, secured, and otherwise looked after in a compliant way following best practices.

# Pillars of Enterprise Management

So, what are those guard rails? The framework recommends five big categories--we call them "pillars"--each with a set of "dimensions" beneath them that need to be accounted for when implementing and maintaining enterprise management of the Power Platform. The five pillars and their 22 component dimensions are shown in the diagram below.

![Pillars of Enterprise Management for Power Platform](https://bn02pap001files.storage.live.com/y4maylUM9-4J37HH1si_zr41ymI-5tQRcKSpw9z4IpIpWKN-n-4wGvO4nzSPTH73WDV3eFj6Bmrul7bxsDqr0VRC4EKmWW3O9egeRSFK6ygbiw9IQd1QKpPSRz8kn6pWWAFk5Tl5hAMejI7yC9bsiKHTeBMUE0JdtlLWQuijrzDaAzxvbFqvAus9LAjliXuhO8T?width=1024&height=254&cropmode=none)

Microsoft partner companies and consultancies will often have developed specific approaches--"playbooks", we call them--to adopting and scaling Power Platform. So, if you're working with a partner, we recommend that you expect them to have experience using these best practice enterprise management dimensions whilst having also built their specific playbook around them.

Best practices around enterprise management and governance of grown substantially since the framework was first published in 2019. Therefor, beginning in 2021 each pillar will be broken into its own sub-section in order to cover several of the dimensions in greater depth. We'll explain each of the five pillars and their 22 component dimensions in the sections that follow. Organizations may in some cases choose to set aside a particular dimension for a variety of reasons. What's important here is that you _account_ for each dimension, either making a specific plan to mature each one, or being explicit in determining that a particular dimension is not necessary in your circumstances.

* [Platform Management](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4a-Platform-Management)
* [Enterprise Architecture](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4b-Enterprise-Architecture)
* [Application Lifecycle Management (ALM)](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4c-Application-Lifecycle-Mgmt)
* [Mature Security Model](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4d-Mature-Security-Model)
* [User Empowerment](https://github.com/PowerPlatformAF/PowerPlatformAF/wiki/4e-User-Empowerment)

# Initial Strategies for Enterprise Management

Different organizations have different goals for the platform, at least initially. For example, some organizations initially seek to establish the platform to a minimal level required to begin operating. Others seek to establish it in support of a limited number of higher-criticality workloads, whilst yet others seek to establish the platform to support a wide range of many workloads. This variance of goals necessarily leads different organizations to value different enterprise management pillars and dimensions in the early stages of their Power Platform adoption. We have created several strategies aligned to real-world situations discussed below.

## Minimum Viable Platform (MVP) 
MVP seeks a base-level of maturity for the dimensions most essential to responsibly operate the platform. It is best suited for situations where time is of the essence such establishing the platform to meet rapidly emerging requirements such as those surrounding the COVID-19 pandemic, Return to Work, etc. or in cases where the technology is already in "shadow" use across the organization, and minimal governance is required in order to reduce risk in the immediate term. The MVP will almost always be expanded via a follow-on strategy to further mature enterprise management once the immediate need has been met. Recommended focus pillars and dimensions for this strategy are shown in the diagram below. Note that dimensions not considered essential for this strategy are greyed out and unbolded.

![Power Platform Minimum Viable Platform (MVP) Strategy](https://bn02pap001files.storage.live.com/y4mg87psYFJI2FKtoRnNU9CskvWbjnVE0Ecu5EspqnDgaJwen0faqqm8-W-dqsaEh0WHHcDEAbYuBOYlxtDLC0PB0qSA2zwHyPAz4Hn1F_6knRbLq_8fL5qYY20Lez7F9BtT4zdDGiYYwAfsrw_c6QplBqDw_UHGfehqeFVUi0faQEvofcIkwezs0UbFTGb17Rs?width=1024&height=255&cropmode=none)

## Limited High-Impact Deployment
This strategy seeks a more long-term, yet limited establishment of the platform to support higher-value workloads. It differs from the MVP concept in that it is more permanent, and is common in situations where the organization is deploying (e.g.) Microsoft Dynamics applications or a limited number of complex custom applications, but is not planning to open the platform for citizen developers. These types of deployments may, once complete, be matured into a "Whole-of-Platform" strategy as the organization's needs expand and/or the organization decides to open the platform for citizen developers. Recommended focus pillars and dimensions for this strategy are shown in the diagram below. Note that dimensions not considered essential for this strategy are greyed out and unbolded.

![Power Limited High-Impact Deployment Strategy](https://bn02pap001files.storage.live.com/y4mY6sicamoiQMU2aaPaUAArluC_U7Ycl-eAdhW3LMqAgZCr8ACmS-HzAWJrFGgNqhVWpkDTf8aLsTxB7lZsIEbabJlIMgTzwWB6Nxvc0tfe6YWq3F3z0f8YVRteDuW6O-9RagRsswPLKGp3VJDJYDBE2ono4FQSqNr8HFQfKUg1jOhDNH5r3WMrKA9S9zu6B5b?width=1024&height=255&cropmode=none)

*The **Data Ecosystem** dimension should be a focus of this strategy in all cases where integration with any other data source is required.

## Whole-of-Platform
The all-inclusive strategy seeks to fully deploy the platform to meet a wide range of needs. These could include the development and/or migration of many workloads to the platform, the inclusion of citizen developers, or a combination. The key characteristic is that we are enabling the platform for _many_ workloads and use cases over an extended period of time, and thus wish to fully account for most or all of the enterprise management dimensions.

All enterprise management pillars and dimensions (discussed previously) should be accounted for in Whole-of-Platform scenarios. As in all cases, the organization may opt to discard a dimension, but should at the very least consider every dimension and make a purposeful decision to mature or set aside each specific dimension. 

For example, it is possible that an organization employing a Whole-of-Platform strategy may wish to focus platform use on important or critical workloads developed by full-time, IT focused developers. In other words, the organization would be choosing to _not_ open the platform for citizen developer use. In this case, the organization might choose to set aside or delay work on the "Citizen Developers" and "Community Nurturing" dimensions.

# Enterprise Management Maturity Model

It is important that we be able to assess the maturity of enterprise management and governance in order to evaluate where the organization has made progress and where it remains less mature. The less mature dimensions represent organizational risk and / or opportunity to unlock new capabilities, and should generally be a focus of investment.

We've developed the **Enterprise Management Maturity Model** as a common standard that can be applied to each dimension in order to determine the dimensions' relative maturity to one another, and therefor to identify those risks and opportunities to further mature management and governance. The model allows us to rate the current maturity of each dimension on the 5-point scale outlined in the table below, with "Evolutionary" being the most mature and "Unaware" being the least.

| Value | Maturity     | Description                                                                                                                                          |
|-------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| 5     | Evolutionary | Regular assessment, planning, and actions are taken in order to evolve this dimension to meet the needs of changing technology and business drivers. |
| 4     | Strategic    | Best-practice management and governance have been established in this dimension based on strategic and forward-thinking efforts.                     |
| 3     | Reactive     | Management and governance of this dimension driven by response to emerging situations, crises, or requests.                                          |
| 2     | Disarray     | The organization is aware of the importance and current status of this dimension, though has no means to manage or govern it.                        |
| 1     | Unaware      | There is a lack of awareness of the importance or current status of this dimension within the organization.                                          |

We can then determine the following indicators of overall enterprise management and governance health for Power Platform in an organization at any given time using a scale of 1-5 (with 1 being least mature / highest risk and 5 being most mature / lowest risk).

* **Aggregate Platform Maturity** (APM) = Sum of each dimensions' maturity divided by 22 (the total number of dimensions)

* **Pillar-level Maturity (PLM)** = Sum of the dimensions' maturity for a single pillar divided by that pillar's number of dimensions

These values are crucial metrics that allow the Center of Excellence (or other platform owner) team to demonstrate progress, IT leadership to assess risk, and for decision makers to set priorities and allocate resources.

The following guidance may generally be applied to qualify maturity rating at the dimension, pillar, or aggregate platform level:

* Ratings of less than "3" (disarray or lack of awareness) are high risk / high opportunity; address these immediately

* Ratings of "3" (reactive approach) are both a risk and opportunity for the organization; address these when possible

* Ratings of greater than "3" (strategic or evolutionary approach) are lower risk and areas of strength; protect them

So taking the "Enterprise Architecture" pillar as an example, we might assess each dimension

| Dimension           | Assessed Maturity                                                                                                                          | Value |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------|-------|
| Authentication      | Strategic <br>Best-practice management and governance have been established in this dimension based on strategic and forward-thinking efforts. | 4     |
| Environments        | Reactive Management and governance of this dimension driven by response to emerging situations, crises, or requests.                       | 3     |
| License Management  | Reactive Management and governance of this dimension driven by response to emerging situations, crises, or requests.                       | 3     |
| Reusable Components | Unaware There is a lack of awareness of the importance or current status of this dimension within the organization.                        | 1     |
| Data Ecosystem      | Disarray The organization is aware of the importance and current status of this dimension, though has no means to manage or govern it.     | 2     |
| PLM Rating          | High risk / high opportunity to be addressed immediately                                                                                   | 2.6   |

| Dimension           | Assessed Maturity                                        | Value |
|---------------------|----------------------------------------------------------|-------|
| Authentication      | Strategic                                                | 4     |
| Environments        | Reactive                                                 | 3     |
| License Management  | Reactive                                                 | 3     |
| Reusable Components | Disarray                                                 | 2     |
| Data Ecosystem      | Unaware                                                  | 1     |
| **PLM Rating**          | **High risk / high opportunity to be addressed immediately** | **2.6**   |

We will further explore context, best practices, and special considerations each pillar and their component dimensions in the five sub-sections that follow.