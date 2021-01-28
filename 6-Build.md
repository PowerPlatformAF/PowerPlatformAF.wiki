**This section is a work-in-progress, entirely new for the forthcoming _Power Platform Adoption Framework, Third Edition_. Please stick with us and share your own ideas as we continue to build it out.**

In this section we'll focus on best practices for scaling the "Build Track", your migration of legacy workloads and creation of entirely new solutions on Power Platform. The goal here is to work from your roadmap whilst absorbing new and unforeseen workloads into your solution development activities.

# Solution Architecture

## Notional Architecture

## Practical Examples

# Best Practices

## Data Storage

**Microsoft Dataverse**, as discussed previously, is the enterprise scale data service native to Power Platform. Use it in solution development to enable fast iteration and build using out of the box security, data, storage, logic, and integration tools. Then package the data model and application together as a single deployable "solution", preferably using DevOps best practices and automation of deployment pipeline and source control in either Azure Active Directory or Github. Additionally, in cases where application data is sitting in existing cloud data stores such as Azure SQL, Dataverse can be used as an intermediary to expose that data in Power Platform solutions via Dataflows, virtual entities, or a combination of both depending on the use case. A typical scenario here is to create the primary data model in Dataverse, then migrate from or connect to legacy data sources, and build applications atop the data service.

## Automation

## Back End Services

## User Interface

## Applying Artificial Intelligence (AI)

## Integrating Dynamics and ISV Solutions

## Reporting, Data, and Analytics

## Integrating with the Broader Technical Ecosystem