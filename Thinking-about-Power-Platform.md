We can’t truly embrace what we don’t understand. Having a _common_ understanding is critical to determine _common_ best practices for adoption and beyond. Power Platform is a vastly capable technology, so many still struggle to put all of its pieces together in their mind. We’ll take a moment to change that here.

![Microsoft Power Platform](https://v09gha.bn.files.1drv.com/y4mrGRYZJwa3fAv6cj5TRVuDImWagK9VWGGm7Qvs0BpeolDAL-ANnCJyuNdd4etTRda8bG9RD0dFLialnCzdavvavhL-sAxrawz-8Bi66dH54pfNiOx-JVKpsO3M0ZU3Gm6eMwtTCb_Ry27OrxuZQtyM-QW4nhpLrYKrVzORYqJPZiK2nfyVOaIkhCEXVlZeYmh74UICwUhVbbNncrM4bJ4xg?width=2544&height=1334&cropmode=none)

Let’s start with the “app”. We find that’s what many people think of when they think of this technology, so we’ll begin there. These are Power Apps! Find them peeking out of the purple box in the diagram above. Full-time Power Platform developers and citizen developers alike use Power Apps to build applications that run natively in mobile, web, and desktop environments across any popular combination of devices and operating systems.

There are three flavors of Power Apps:
* **Custom mobile and web apps** are built specifically for your business by some combination of in-house Power Platform developers, citizen developers or power users of an organization, or Microsoft partners such as AIS.
* **Mission-focused COTS apps** (Commercial Off The Shelf), also known as “ISV Apps”, are built by Microsoft partners to meet specific yet common use cases. They run on the platform and are often made available in AppSource (think the app store for Power Platform).
* **Dynamics 365 (D365)** is Microsoft’s suite of large business applications that meet common requirements such as customer relationship management (CRM), marketing, talent management, and more. You can think of D365 as a suite of big Power Apps.

Each of these apps sits atop the CDS. If you’re familiar with XRM, or the underlying database in recent versions of Dynamics 365, then you already know CDS. Otherwise, what’s important to know here is that all of the data from all of the apps installed in an environment lives in CDS.

Put another way, CDS is the single source of truth for the data you use in your apps. Take geographic locations, for example. We often have a need to reference a physical place across many of our apps. But creating a different dataset of physical places living inside of a single app means that we often create different ways of representing or naming the same place. The United Kingdom or UK? West Virginia or WV? Or W.Va.? Kiev or Kyiv? With CDS, we create the data set once, and then make that data available across apps. Repeat the same trick with your employees, customers, products, and more. We create a single source of truth by separating the data source (CDS) and then building the transactional layer with which users interact (Power Apps) on top. Then we can secure it and automate its powerful built-in tools resident inside of CDS.

***

**It’s all about the data.** While Power Platform integrates well with Microsoft technologies such as SharePoint and Azure data storage options, the Common Data Service is Power Platform’s native data source. While there are use cases that make it appropriate to store data outside of CDS, it’s best to think of Power Platform as the best choice for relational data and business process automation.

***

Then we point Power BI at it. Power Platform’s answer to rich, visually compelling data visualization and business intelligence, Power BI consume all of the data stored in CDS and then integrates with data found across hundreds of third-party services via out of the box (or custom, if you need) connectors. The result is charts, dashboards, and other visualizations that are as aesthetically stunning as they are rich in content.

Those data connectors plug seamlessly back into Power Apps. This means we can easily and quickly mash up third-party data found anywhere from Facebook to Salesforce and beyond in both our visualization layer (Power BI) and our transactional layer (Power Apps).

Finally, Microsoft Power Automate serves as the connective thread that automates and drives business process throughout the platform and in integration with Office 365 and those hundreds of other data connectors.