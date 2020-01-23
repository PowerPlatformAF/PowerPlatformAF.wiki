# Our Philosophy

More and more organizations are transforming their business in the cloud. They are modernizing legacy enterprise applications with enterprise-grade capabilities such as Microsoft’s Common Data Service (CDS), and they are bringing rogue IT and quasi-apps out of the shadows. Organizations are empowering citizen developers to connect siloed data, engage customers, and drive return on investment (ROI) with robust solutions in Power Apps, Power BI, Power Automate, Power Virtual Agents, CDS, and Dynamics 365.

***

**Citizen Developers** are the business users building components on Power Platform in service of their full-time job functions, but they're not full-time working on the platform. They don't work in IT. They use Power Platform to build apps, data data components, automations, chatbots and more using no-code / low-code tools. The Power Platform Adoption Framework helps to empower these citizen developers to work within the guardrails of sound enterprise management and governance of the platform.

***

We’ve seen it. Today, AIS’ clients are using the platform to recruit and onboard talent, create marketing opportunities for professional athletes, streamline reporting and planning across their businesses, manage complex cost-sharing across business units, bring new insurance products to market, and more.

People around the world are using Power Platform to improve the passenger experience at airports, make government more responsive to citizens, micro-target retail customers, streamline their consulting businesses, control the cost of fuel in transportation-focused businesses, connect their employees with volunteer opportunities, keep the trains running on time, and even give massages (in airport lounges).

Mature organizations understand that rigor, discipline, and best practices are required to fully adopt the platform at scale.

**The Power Platform Adoption Framework is the start-to-finish approach for adopting the platform at scale.**

It helps enterprise organizations:
* Get to value quickly
* Educate, train, and grow their community of citizen developers and power users
* Create durable partnerships between business, IT, and the user group community
* Continuously improve ROI on the platform by identifying and migrating new workloads
* Blend agile app development with rigorous enterprise management and governance

At AIS, we’ve studied and learned from our friends, partners, and colleagues around the world. We’ve built a long history with Power Platform’s predecessor technologies and we’ve transformed our clients’ businesses in the cloud. **We’re sharing our Power Platform Adoption Framework so everyone can use it as we believe it will help foster an already vibrant and thriving community of users around this technology.** We’ll continue to invest in, update, and share the framework as best practices evolve. We hope you’ll join us, build with us, learn from us, and teach us better ways to do things.

# How we think about Power Platform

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

## Scalability Matters

The Power Platform Adoption Framework is built on the idea of scale; in other words, implementing the platform across large organizations to solve a range of business problems, small and large. Scale matters on Power Platform for three reasons.

**Network Effect.** The magic of the Common Data Service is in its ability to establish
a single source of truth for the data stored within it, and then for app experiences to be built atop that data to address specific use cases. The more apps running on CDS, the more valuable that single source of truth becomes. The more users interacting with those apps and storing data in CDS, the richer that data source becomes.

**Standardization.** Once upon a time, organizations embraced the applications inside of Microsoft Office because they worked similarly and played well together. It was easier to train and support on a single platform. The same principle applies to Power Platform. Rather than leave our users’ everyday app interactions to a hodgepodge of spreadsheets, one-off databases, and third-party tools, IT organizations use Power Platform to establish a single sandbox in which dozens, hundreds, or even thousands of workloads can live, work, and be secured.

**Return on Investment.** This is about the math of license costs. Workloads running on separate platforms or applications incur separate license costs. If your organization pays X amount for a Power Apps license and runs one app, the cost to license that app is X. Adding a second workload reduces that cost to X / 2. Four workloads are X / 4. By the time we’ve migrated our twentieth workload to Power Platform, we’ve reduced the license cost per app by a factor of twenty. This is important because in the world of Azure, or other similar cloud infrastructure services, we pay for consumption. In other words, our costs rise the more we consume. On Power Platform, we’re incentivized to consume more so we can increase the ROI of our license investment. Migrating workloads onto the platform also allows us to retire them (and their license and support costs) elsewhere.