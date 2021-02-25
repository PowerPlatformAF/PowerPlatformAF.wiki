**This section is a work-in-progress, entirely new for the forthcoming _Power Platform Adoption Framework, Third Edition_. Please stick with us and share your own ideas as we continue to build it out.**

In this section we'll focus on best practices for scaling the "Build Track", your migration of legacy workloads and creation of entirely new solutions on Power Platform. The goal here is to work from your roadmap whilst absorbing new and unforeseen workloads into your solution development activities.

# Solution Architecture

## Notional Architecture

## Practical Examples

# Best Practices

## Data Storage and Integration

### Microsoft Dataverse

As discussed previously, Dataverse is the enterprise scale data service native to Power Platform. Use it in solution development to enable fast iteration and build using out of the box security, data, storage, logic, and integration tools. Then package the data model and application together as a single deployable "solution", preferably using DevOps best practices and automation of deployment pipeline and source control in either Azure Active Directory or Github. Additionally, in cases where application data is sitting in existing cloud data stores such as Azure SQL, Dataverse can be used as an intermediary to expose that data in Power Platform solutions via Dataflows, virtual entities, or a combination of both depending on the use case. A typical scenario here is to create the primary data model in Dataverse, then migrate from or connect to legacy data sources, and build applications atop the data service.

### Data Connectors

Again as discussed previously, Data Connectors are no-code wrappers written around existing APIs that permit easy integration between Power Platform and external data stores. Though Microsoft provides hundreds of "out of the box" connectors, experienced developers can create custom connectors to any external data source offering an exposed API. In either case, the idea is that the connector is that once a connector has been created by an experienced developer, that connector may then be made available so that others may "no-code" snap them into their solutions to connect to the external source. In other words, this no-code re-usability across the platform enables exponential app development value. Data connectors also allow us to rapidly modernize applications whilst connecting with existing data stores where a full data migration is not possible, in other words, to leave data in place as we modernize the user-facing apps.

### Dataflows

Dataflows are an ETL tool embedded into Power Platform and connected to many common data services. They provide a low-code option for integrating Dataverse and external data sources using out of the box tools. They are typically used to perform either a one-time migration of data into Dataverse to retire legacy data sources, or to regularly synchronize data between sources in a more complex data ecosystem.

## Automation

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/57).

### Power Automate

### Azure Functions

### Power Automate RPA

## Back End Services

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/58).

### Power Automate

### Extensibility

### Azure Services

## User Interface

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/59).

### Canvas Apps

### Model-Driven Apps

### Power Apps Portals

## Applying Artificial Intelligence (AI)

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/60).

### Power Virtual Agents

### AI Builder (Low-Code AI)

### Dynamics Customer Insights

### Azure Cognitive Services

## Integrating Dynamics and ISV Solutions

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/61).

### Dynamics 365 CE

### Dynamics 365 ERP

### ISV Solutions

## Reporting, Data, and Analytics

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/62).

...thinking here is to tie this to the "Power Platform in a Modern Data Platform Architecture" concept found in Enterprise Management > Enterprise Architecture > Data Ecosystem.

## Integrating with the Broader Technical Ecosystem

This section is a work in progress. We'd love for others to contribute content to it [via comments on this thread](https://github.com/PowerPlatformAF/PowerPlatformAF/issues/63).

### Build and Deployment

### APIs Across Environments

### Event Hub