# Goal
In this experiment my aim is to establish a measurement strategy by identify Key Performance Indicators (KPI) that align with the business goals, and align those KPIs (and the stuff you want to measure) more strategically with you xAPI data collection requirements, reporting, and analysis. This will be followed by prototype or pseudo xAPI statements to represent what would fit the measurement strategy, followed up with the actual statement examples, once implementation and testing with the final systems are done.
> **Outcome**  
> - [ ] Determine a draft SMART goal statement that will meet the desired business impact
> - [ ] Determine draft SMART KPIs that alight with the SMART goal
> - [ ] Map the SMART KPIs to measurement, making sure to note what questions are being answered by the data collected
> - [ ] Create prototype/pseudo xAPI statements that would match the data collection requirements, reporting, and analysis of the measurement
> - [ ] Testing with the systems to see if the pseudo xAPI statements are reproducible, or if another type of data can meet the same data collection requirements, reporting, and analysis of the measurement
> - [ ] Documenting the final established xAPI statements that will make up the xAPI data configuration and design to meet our measurement strategy
  
**Prerequisites**  
* Knowledge and experience of SMART goal setting, business impact, and Key Performance Indicators will help, but I will provide short guidance and info to help with those aspects. 
* Understanding the structure of JavaScript Object Notation (JSON) that is used with the creation of xAPI statements 
* Understanding the xAPI specification will be needed in crafting prototype xAPI statements that more accurately represent the statement that will come out of the various systems
* Understanding the types of measurement used in the Learning & Development (L&D) industry will be needed to craft prototype statements that will actually help report, collect, and analyze the type of data that will meet the measurement strategy
* Quietly give thanks to Jason Haag, Becky Goldberg, Meg Fairchild, Zsolt Olah, and Amy Parent for coming up with this measurement strategy approach.


# SMART Goal statement
**The fictional scenario for this learning experiment**  
In the fictional scenario of this project a Software as a Service (SaaS) product team is focusing on Annual Contract Value (ACV) and New Units for the product, a Learning team creates the content to help customers learn and use the product effectively and with reduce friction. the SMART goal should aim to ensure customers can effectively use the product, leading to higher satisfaction, retention, and ultimately contributing to the growth of ACV and New Units.  
  
The primary target audience of the metrics will be:  
* Product Manager (PM) and Product Marketing Manager (PMM) of the product
* Chief Learning Officer (CLO) of the organization  
  
Secondary audiences that are important stakeholders who may still important but not the immediate target audience of the metrics:  
* Learners/Users
* Content Creators
* Learning Delivery/Deployment Team
* Technology Team
* Subject Matter Experts (SMEs)
* Other Organizational Departments  
  
**It is important to note SMART goals should be:**  
* Specific - clear and focused on a particular business goal
* Measurable - quantifiable and able to show progress toward benchmark or completion
* Achievable - a target that is realistic and attainable
* Relevant - related to business impact
* Time-bound - applies to a specific date range or timeline
  
For the draft, I went with the following: 
> Increase customer proficiency and product usage within the first 3 months of subscription to enhance customer retention and contribute to a 10% increase in ACV and New Units by the end of the fiscal year.
  
Let's break it down into the SMART goal components: 
* Specific `Increase customer proficiency and product usage`
* Measurable `and contribute to a 10% increase in ACV and New Units`
* Achievable `within the first 3 months of subscription`
* Relevant `to enhance customer retention`
* Time-bound `by the end of the fiscal year`
  
# SMART KPIs
From the SMART Goal we'll establish a few questions that may help determine the SMART KPIs: 
  
**Are they using it?**  
Increase the rate at which new customers engage with key features of the product by 25% within their first 90 days of subscription.
  
**Are they having difficulty using it?**  
Achieve a 15% reduction in support tickets related to basic functionality and feature use among new customers in their first 90 days.
  
**Did they complete it?**  
Increase the completion rate of the onboarding process for new customers to 90% within their first month of subscription.
  
**Did the learning help?**  
Increase the customer engagement score (based on feature use, onboarding completion, and interaction with learning content) by 15% within the first 3 months of subscription.

# KPIs Mapped to Measures
Now let's map the KPIs to measurements and pose the possible questions answered by the data:

  
| KPI # | Key Performance Indicator (KPI)                                                                                              | Measure(s)                                                                                   | Possible Questions Answered by the Data                              |
|-------|-------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| 01    | Increase the rate at which new customers engage with key features of the product by 25% within their first 90 days of subscription. | 1. Percentage of key features used by new customers within the first 90 days.                  | 1. Are customers using the most valuable features?<br>2. What features are they using or ignoring?        |
| 02    | Achieve a 15% reduction in support tickets related to basic functionality and feature use among new customers in their first 90 days. | 1. Number of support tickets filed by new customers related to basic functionality and feature use. | 1. Is the learning content reducing confusion and issues?<br>2. Which areas are still generating the most support requests? |
| 03    | Increase the completion rate of the onboarding process for new customers to 90% within their first month of subscription.       | 1. Percentage of new customers completing the onboarding process.                              | 1. Are customers engaging with and completing the onboarding process?<br>2. Where do most drop-offs occur? |
| 04    | Increase the customer engagement score (based on feature use, onboarding completion, and interaction with learning content) by 15% within the first 3 months of subscription. | 1. Composite score of feature use, onboarding completion, and learning content interaction.     | 1. How engaged are customers with the product and learning materials?<br>2. What correlates most strongly with increased engagement? |

# SMART KPIs
Based on the SMART KPIs, let's craft prototype xAPI statements for the different systems that would be sending data to the Learning Record Store (LRS). These statements will reflect the measures that support the identified KPIs. Though this won't be a complete list to start, following the implementation of the different systems and testing the xAPI or other data they can send, a complete set of measurements and xAPI statements will be included later in this page.

Systems planned to be used for this project initially:  
* **Community Forum:** Astro Framework used to create static sites that represent a forum 
* **Marketing Campaign Page:** Again, using Astro Framework to create the demo page of a marketing initiative
* **Documentation Page:** Again, using Astro Framework to create a demo documentation page for a feature in the product
* **Learning Management System (LMS):** Moodle's Open Source Learning Platform
* **Product Telemetry:** Using the Akaunting open source accounting application with the implementation of Pendo, the Digital Adoption Platform (DAP) to have an in product onboarding tutorial and reporting user activity in the product
