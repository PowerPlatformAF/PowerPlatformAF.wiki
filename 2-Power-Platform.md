We can’t truly embrace what we don’t understand. Having a _common_ understanding is critical to determine _common_ best practices for adoption and beyond. Power Platform is a vastly capable technology, but many still struggle to put all of its pieces together in their mind. We’ll take a moment to change that here.

# Power Platform Basics

![Microsoft Power Platform](https://tms3pq.bn.files.1drv.com/y4myXPHJONcCZpelWrVkBTgHlZxH-22r0tnNyd0yp1JoQs2LuSm2Si7R9y-lKk8QM6JOxIbTpkWBuA4unpLMvByXj6L1wpGJ9dJTfXujnKF7KLoyJnGTqI8yORzRxXz1cwcqd4ojouw_I87x0o3lhNmcXQLF3AqQqksGjtkHIVCK3xoDdHc1yZ4XYxgjDWKuEZ2cdUgj6CwP9z2d5l4DEhozw?width=1024&height=540&cropmode=none)

Let’s start with the “app”. We find that’s what many people think of when they think of this technology, so we’ll begin there. These are Power Apps! Find them peeking out of the purple box in the diagram above. Full-time Power Platform developers and citizen developers alike use Power Apps to build applications that run natively in mobile, web, and desktop environments across any popular combination of devices and operating systems.

There are three flavors of Power Apps:
* **Custom mobile and web apps** are built specifically for your organization by some combination of in-house Power Platform and citizen developers, or with Microsoft partners.
* **Mission-focused COTS apps** (Commercial Off The Shelf), also known as “ISV Apps”, are built by Microsoft partners to meet specific yet common use cases. They run on the platform and are often made available in AppSource (think the app store for Power Platform).
* **Dynamics 365 (D365)** is Microsoft’s suite of large business applications that meet common requirements such as customer relationship management (CRM), marketing automation, field service, and more. You can think of D365 as a suite of big Power Apps.

Let's also take a moment to discuss AI Builder. While not an app type itself, the AI models we create with this toolset allow us to build a variety of predictive and automated activities directly into our Power Apps. Among them:

* Form Processing, which allows us to read and save information from standard documents
* Object Detection, which recognizes and counts things in images
* Prediction as to whether something will happen (based on data, of course!)
* Text Classification by meaning so that text is easier to analyze

Power Virtual Agents, similarly, applies AI and automation in allowing us to create virtual agents--chatbots--in a no-code fashion similar to what we've come to expect elsewhere on the platform. These virtual agents allow organizations to automate elements of their engagement with customers (externally) and employees (internally). Experienced developers are able to extend Power Virtual Agents via the Azure Bot Framework. 

Each of these capabilities sit atop Microsoft Dataverse (formerly the "Common Data Service" or "CDS"). If you’re familiar with XRM, or the underlying database in recent versions of Dynamics 365, then you already know Dataverse. Otherwise, what’s important to know here is that all of the data from all of the apps installed in an environment lives in Dataverse.

Put another way, Dataverse is the single source of truth for the data you use in your apps. Take geographic locations, for example. We often have a need to reference a physical place across many of our apps. But creating a different dataset of physical places living inside of a single app means that we often create different ways of representing or naming the same place. The United Kingdom or UK? West Virginia or WV? Or W.Va.? Kiev or Kyiv? With Dataverse, we create the data set once, and then make that data available across apps. Repeat the same trick with your employees, customers, products, and more. We create a single source of truth by separating the data source (Dataverse) and then building the transactional layer with which users interact (Power Apps) on top. Then we can secure it and automate its powerful built-in tools resident inside of Dataverse.

***

**It’s all about the data.** Though Power Platform integrates well with Microsoft technologies such as SharePoint and Azure data storage options, Microsoft Dataverse is Power Platform’s native data source. While there are use cases that make it appropriate to store data outside of Dataverse, it’s best to think of Power Platform with Dataverse as the best choice for relational data and business process automation.

***

Then we point Power BI at it. Power Platform’s answer to rich, visually compelling data visualization and business intelligence, Power BI consume all of the data stored in Dataverse and then integrates with data found across hundreds of third-party services via out of the box (or custom, if you need) connectors. The result is charts, dashboards, and other visualizations that are as aesthetically stunning as they are rich in content.

Those data connectors plug seamlessly back into Power Apps. This means we can easily and quickly mash up third-party data found anywhere from Facebook to Salesforce and beyond in both our visualization layer (Power BI) and our transactional layer (Power Apps).

Finally, Microsoft Power Automate serves as the connective thread that automates and drives business process throughout the platform and in integration with Office 365 and those hundreds of other data connectors.

# Power Platform in Broader Context

Power Platform sits within a broader context as one of Microsoft’s “three clouds”. As organizations increasingly seek a wholesale path to modernization in the cloud, it is becoming likewise important to conceptualize Power Platform in conjunction with the rest of the Microsoft stack.

![Power Platform in Broader Microsoft Context](https://l2khgg.bn.files.1drv.com/y4mGj5H2CGRPnXWNAze-3lDx8_mjDGKqX0KlGtbSep5PDLdt94-6vwJB7vJAsqqX-RSWox0-Lf71oqavL8W95aiwWsx4cI0TTbq-1483q7lefaqCHnhmHy_oMCpiyM76SCsdnV14MIcXs7B4aA834OsIc-F4K5wipZyXyUmMPKgQFcyDO-DWVJq_iGXnNrqMwbXeRcELfZ-YB0K1B_rZ7_ydg?width=2222&height=1130&cropmode=none)

Power Platform sits to the right of the diagram. It's important to note here the different forms that Power Apps can take.

* Canvas Apps, which are the (generally) mobile applications built from the user interface level (e.g. "blank canvas",  visually speaking)
* Model-Driven Apps, which are apps built directly from the data model in Dataverse and rendered via a pre-defined user interface; Dynamics 365 applications are "model-driven"
* Power Apps Portals, which are portal websites that surface data from inside of Dataverse to internal or external users

Though it is native to the platform, Dataverse is not the only source of data from which Power Apps may be built. To the left of the chart we see that SharePoint lists may contain data atop which canvas apps are built. This is often the point of entry for citizen developers and less complicated use cases. It's well known what else lives in SharePoint (Office 365 data).

This sets us up for a nice spectrum (shown in grey) whereby "localized productivity" canvas apps meet lighter-weight, less complicated use cases and are often built by citizen developers using SharePoint (or even Excel) as a basic data repository. The workloads become more complex as we progress to the right of the spectrum using Dataverse for data and ultimately employing a combination of canvas, model-driven, and portal apps.

Returning to Office 365 for a moment we see that all of this can be surfaced and delivered to users via Teams (or as independently run applications, of course). Automation, workflow, and business process run through the entire stack via Power Automate.

Finally, because the entirety of the platform sits inside of Microsoft Azure, we're able to extent the functionality of our solutions to utilize the services available in Azure (including, as we'll discuss later, the ability to build apps directly from data in Azure).