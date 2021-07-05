We can’t truly embrace what we don’t understand. Having a _common_ understanding is critical to determine _common_ best practices for adoption and beyond. Power Platform is a vastly capable technology, but many still struggle to put all of its pieces together in their mind. We’ll take a moment to change that here.

# Power Platform Basics

The diagram below depicts Power Platform within the Microsoft ecosystem, beginning with the **Data Layer** (bottom), the **Extensibility Layer** (middle), and the **Product Layer** (top).

![Microsoft Power Platform](https://bn02pap001files.storage.live.com/y4m_wX161aJLYqI20_jx6fUnuroB3dDOvNYUCzFij8Df20O1E0heinG5vfcSoJmyUnTXQjVD9XPByXrL4utHxlycCB5cEAlh5NlXMCTDL_bB1TSKtNe6TRo9stUhpG6pgFjs5sAuXZN5-8BtH_ADFU7k7meUkAMUsgh5JnZaqun1PXzP1E4QJGHHqdH_X3ftwP0?width=2482&height=1400&cropmode=none)

There are five primary means of storing data for use in Power Platform.

* **Data Connectors**. Approximately 400 data connectors are available out of the box, allowing Power Platform services to connect to both Microsoft and third-party data services. The idea here is that a connector is built once to allow—say—a mobile application to connect to the API of a third-party data source, and that connector can then be quickly snapped into the app without the need for writing additional code.

* **SharePoint** (and Microsoft Lists). For less complex data storage needs, data may be stored within a SharePoint list or the recently released Microsoft Lists product, and then accessed via solutions built-in Power Platform.

* **Dataverse for Teams**. This technology provides a user-friendly relational data source upon which applications may be built directly within Microsoft Teams. It is the ideal data service for team and business group productivity applications that do not require the more full-featured Common Data Service (CDS).

* **Dataverse**. Power Platform’s “native” data source, we think of Dataverse not just as a data “source”, but as a fully-featured service for relational data while enabling extensive capabilities such as mobile offline access, the common data model (CDM), business process logic and calculations, data management tools (e.g., integration with external sources, export service, export to Azure Data Lake, API access, etc.), security controls (e.g. roles, field level, teams and business units, auditing, hierarchical, sharing, etc.), application lifecycle management (ALM), and a vast ecosystem of third-party tooling and COTS applications. Put another way, Dataverse is the single source of truth for the data you use in your apps. Take geographic locations, for example. We often have a need to reference a physical place across many of our apps. But creating a different dataset of physical places living inside of a single app means that we often create different ways of representing or naming the same place. The United Kingdom or UK? West Virginia or WV? Or W.Va.? Kiev or Kyiv? With Dataverse, we create the data set once, and then make that data available across apps. Repeat the same trick with your employees, customers, products, and more. We create a single source of truth by separating the data source (Dataverse) and then building the transactional layer with which users interact (Power Apps) on top. Then we can secure it and automate its powerful built-in tools resident inside of Dataverse.

* **Azure SQL**. Power Platform solutions may be built directly atop data living in Microsoft Azure, thus providing a low-code approach to developing applications using data traditionally accessible only by custom-developed software.

***

**It’s all about the data.** Though Power Platform integrates well with Microsoft technologies such as SharePoint and Azure data storage options, Microsoft Dataverse is Power Platform’s native data source. While there are use cases that make it appropriate to store data outside of Dataverse, it’s best to think of Power Platform with Dataverse as the best choice for relational data and business process automation.

***

Power Platform itself provides four core toolsets for low-code solution development. These tools are used by both citizen developers (i.e., those who develop low-code productivity solutions to enable their primary job function) and Power Platform developers (i.e., full-time, professional software developers) to create a wide range of solutions from personal productivity through those critical to the functioning of the enterprise.

* **Power Apps** allow for the rapid development of incredible mobile and web applications. Our diagram depicts these as “canvas apps,” “model-driven and portal apps,” and AI Builder (low-code AI tools) because the canvas apps may be built atop any of the data sources shown, while model, portal, and AI builder are dependent on Dataverse.

* **Power Automate** enables business process automation, robotic process automation (RPA), and the automation of actions within Power Apps (and across much of the rest of the Microsoft stack).

* **Power Virtual Agents** provide a low-code capability for developing chatbots through which employees and customers may engage conversationally with your business data.

* **Power BI** is the industry-leading business intelligence and data visualization engine. It is widely deployed across the three Microsoft clouds and is native to Power Platform.

Let's also take a moment to discuss AI Builder. While not a stand-alone Power Platform service itself, the AI models we create with this toolset allow us to build a variety of predictive and automated activities directly into our Power Apps. Examples include form processing (read and save information from standard documents), object detection (recognize and count things in images), prediction as to whether something will happen (based on data, of course), and text classification by meaning so that text is easier to analyze.

Finally, the “Product Layer” of our diagram shows a range of cloud products built atop of or integrated with Power Platform. The capabilities contained within the Microsoft 365 and Azure clouds integrate seamlessly with Power Platform (Teams, SharePoint, Data Lake, etc.). Dynamics 365 is a suite of Microsoft-built Power Apps designed to provide specific business functionality, such as sales automation or customer service. You need not deploy these applications to take advantage of the Return to the Workplace solution, or even to use the platform long-term, but they are there in the event you later wish to use the platform to meet those specific use cases.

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