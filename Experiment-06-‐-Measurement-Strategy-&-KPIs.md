# Goal
In this experiment my aim is to establish a measurement strategy by identify Key Performance Indicators (KPI) that align with the business goals, and align those KPIs (and the stuff you want to measure) more strategically with you xAPI data collection requirements, reporting, and analysis. This will be followed by prototype or pseudo xAPI statements to represent what would fit the measurement strategy, followed up with the actual statement examples, once implementation and testing with the final systems are done.
> **Outcome**  
> - [x] Determine a draft SMART goal statement that will meet the desired business impact
> - [x] Determine draft SMART KPIs that alight with the SMART goal
> - [x] Map the SMART KPIs to measurement, making sure to note what questions are being answered by the data collected
> - [x] Create prototype/pseudo xAPI statements that would match the data collection requirements, reporting, and analysis of the measurement
> - [ ] Testing with the systems to see if the pseudo xAPI statements are reproducible, or if another type of data can meet the same data collection requirements, reporting, and analysis of the measurement
> - [ ] Documenting the final established xAPI statements that will make up the xAPI data configuration and design to meet our measurement strategy
> - [ ] Identify the target audience for the visualization, and the best methods to represent the data in a way that will help determine whether KPIs are meeting the goals.
  
**Prerequisites**  
* Knowledge and experience of SMART goal setting, business impact, and Key Performance Indicators will help, but I will provide short guidance and info to help with those aspects. 
* Understanding the structure of JavaScript Object Notation (JSON) that is used with the creation of xAPI statements 
* Understanding the xAPI specification will be needed in crafting prototype xAPI statements that more accurately represent the statement that will come out of the various systems
* Understanding the types of measurement used in the Learning & Development (L&D) industry will be needed to craft prototype statements that will actually help report, collect, and analyze the type of data that will meet the measurement strategy
* Quietly give thanks to Jason Haag, Becky Goldberg, Meg Fairchild, Zsolt Olah, and Amy Parent for coming up with this measurement strategy approach.


# SMART Goal 
## Scenario for this learning experiment
In the fictional scenario of this project a Software as a Service (SaaS) product team is focusing on Annual Contract Value (ACV) and New Units for the product, a Learning team creates the content to help customers learn and use the product effectively and with reduce friction. the SMART goal should aim to ensure customers can effectively use the product, leading to higher satisfaction, retention, and ultimately contributing to the growth of ACV and New Units.  
  
## Target audience
The primary target audience of the metrics will be:  
* Product Manager (PM) and Product Marketing Manager (PMM) of the product
* Chief Learning Officer (CLO) of the organization  
  
While not the primary focus of our metrics, secondary stakeholders—including:
* Learners/Users
* Content Creators
* Learning Delivery/Deployment Team
* Technology Team
* Subject Matter Experts (SMEs)
* Other Organizational Departments  
-remain crucial to our measurement strategy, playing significant roles in the broader context of our objectives. 
  
## Important note: SMART goals should be:  
* Specific - clear and focused on a particular business goal
* Measurable - quantifiable and able to show progress toward benchmark or completion
* Achievable - a target that is realistic and attainable
* Relevant - related to business impact
* Time-bound - applies to a specific date range or timeline
  
## The Draft Goal
For the draft, I went with the following: 
`Increase customer proficiency and product usage within the first 3 months of subscription to enhance customer retention and contribute to a 10% increase in ACV and New Units by the end of the fiscal year.`
  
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

## Community Forum
For the community forum, we're interested in tracking engagement with forum posts related to key product features, to understand if customers are discussing and using these features.
```
{
  "actor": {
    "objectType": "Group",
    "name": "New Customer Persona",
    "member": [{"name": "Persona: Engaged New User"}]
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/participated",
    "display": {"en-US": "participated"}
  },
  "object": {
    "id": "https://forum.example.com/posts/[post-id]",
    "definition": {
      "name": {"en-US": "Forum Post on [Feature Name]"},
      "description": {"en-US": "User participated in a discussion on [Feature Name]."},
      "type": "http://adlnet.gov/expapi/activities/discussion"
    }
  },
  "timestamp": "2024-03-27T12:00:00Z",
  "context": {
    "registration": "[unique-registration-id]",
    "platform": "Community Forum",
    "language": "en-US",
    "extensions": {
      "http://id.tincanapi.com/extension/topic": "[Feature Name]",
      "http://id.tincanapi.com/extension/engagement-level": "High"
    }
  }
}
```
This statement measures engagement levels in discussions on key features, directly contributing to KPI 01 by tracking which features are being used and discussed.
### Community Forum Breakdown  
  
Actor
```
{
  "objectType": "Group",
  "name": "New Customer Persona",
  "member": [{"name": "Persona: Engaged New User"}]
}
```
Purpose: Identifies who performed the action. In this context, instead of a specific user, a persona represents a segment of users, maintaining anonymity and focusing on user behavior patterns.
  
Significance: By using personas, the data analysis can generalize findings across similar user types, aiding in identifying broader trends and insights without compromising individual privacy.
  
Verb
```
{
  "id": "http://adlnet.gov/expapi/verbs/participated",
  "display": {"en-US": "participated"}
}
```
Purpose: Describes the action that the actor performed. "Participated" indicates active engagement within the forum.
  
Significance: This verb helps in measuring the level of user engagement and interaction with forum content, which is essential for understanding how effectively the forum fosters community engagement around key features.
  
Object
```
{
  "id": "https://forum.example.com/posts/[post-id]",
  "definition": {
    "name": {"en-US": "Forum Post on [Feature Name]"},
    "description": {"en-US": "User participated in a discussion on [Feature Name]."},
    "type": "http://adlnet.gov/expapi/activities/discussion"
  }
}
```
Purpose: The object of the statement specifies what was acted upon, in this case, a forum post discussing a specific feature of the product.
  
Significance: Tracking interactions with specific features' discussions allows for analyzing which aspects of the product are generating the most community engagement and conversation. This analysis can inform product improvements and support strategies.
  
Timestamp
```
"timestamp": "2024-03-27T12:00:00Z"
```
Purpose: Indicates when the activity occurred, using the ISO 8601 format for date and time.
  
Significance: The timestamp enables tracking of user engagement over time, essential for temporal analysis such as determining peak activity periods or measuring response times to new forum posts.
  
Context
```
{
  "registration": "[unique-registration-id]",
  "platform": "Community Forum",
  "language": "en-US",
  "extensions": {
    "http://id.tincanapi.com/extension/topic": "[Feature Name]",
    "http://id.tincanapi.com/extension/engagement-level": "High"
  }
}
```
Purpose: Provides additional contextual information about the activity, such as the platform used and specific details about the engagement.
  
Significance:
* Platform: Identifies the environment in which the activity took place, useful for distinguishing between various sources of data.
* Language: Ensures content understanding and inclusivity across different user demographics.
* Extensions:
  * Topic: Clarifies which product feature was discussed, crucial for linking engagement to specific features.
  * Engagement Level: Offers a qualitative measure of the user's participation intensity, enabling a deeper analysis of engagement quality beyond mere participation.

## Marketing Campaign Page
Here, the focus is on tracking visits to a marketing campaign page which promotes key product features or onboarding content.
```
{
  "actor": {
    "objectType": "Group",
    "name": "Prospective Customer Persona",
    "member": [{"name": "Persona: Interested Prospect"}]
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/accessed",
    "display": {"en-US": "accessed"}
  },
  "object": {
    "id": "https://campaign.example.com/[campaign-name]",
    "definition": {
      "name": {"en-US": "Marketing Campaign for [Feature Name]"},
      "description": {"en-US": "User accessed the marketing campaign page for [Feature Name]."},
      "type": "http://adlnet.gov/expapi/activities/marketing-campaign"
    }
  },
  "timestamp": "2024-03-27T15:00:00Z",
  "context": {
    "registration": "[unique-registration-id]",
    "platform": "Marketing Campaign Page",
    "language": "en-US"
  }
}

```
This statement tracks access to key feature promotions, helping to measure potential interest or awareness as part of KPI 01.

### Marketing campaign page breakdown 
  
Actor
```
{
  "objectType": "Group",
  "name": "Prospective Customer Persona",
  "member": [{"name": "Persona: Interested Prospect"}]
}
```
Purpose: Identifies the segment of users engaging with the marketing campaign. Here, the actor is not a specific individual but a group or persona representing prospective customers showing interest.
  
Significance: Utilizing personas allows for the aggregation and analysis of data based on user types or behaviors, rather than individual identities. This approach is beneficial for understanding broader user engagement trends and designing targeted marketing strategies.
  
Verb
```
{
  "id": "http://adlnet.gov/expapi/verbs/accessed",
  "display": {"en-US": "accessed"}
}
```
Purpose: Specifies the action taken by the actor, which in this case is 'accessed'. This verb indicates that the user visited the marketing campaign page.
  
Significance: The use of "accessed" as a verb highlights the initial engagement with the marketing content, which is a critical step in the marketing funnel. Measuring access to campaign pages helps gauge interest levels and the effectiveness of marketing efforts in attracting potential customers.
  
Object
```
{
  "id": "https://campaign.example.com/[campaign-name]",
  "definition": {
    "name": {"en-US": "Marketing Campaign for [Feature Name]"},
    "description": {"en-US": "User accessed the marketing campaign page for [Feature Name]."},
    "type": "http://adlnet.gov/expapi/activities/marketing-campaign"
  }
}
```
Purpose: The object describes the target of the actor's action, which is the marketing campaign page dedicated to a specific feature of the product.
  
Significance: By specifying the campaign and feature, this component aids in assessing which marketing campaigns are more effective in drawing user attention. This analysis can inform future marketing strategies and content optimization for better engagement.
  
Timestamp
```
"timestamp": "2024-03-27T15:00:00Z"
```
Purpose: Records the exact date and time when the user accessed the marketing campaign page.
  
Significance: The timestamp allows for temporal analysis of marketing campaign performance, such as identifying peak times for engagement, understanding user behavior patterns over time, and measuring the immediate impact of campaign launches or updates.
  
Context
```
{
  "registration": "[unique-registration-id]",
  "platform": "Marketing Campaign Page",
  "language": "en-US"
}
```
Purpose: Provides additional details about the environment and circumstances of the activity. This includes the platform used (Marketing Campaign Page), the language of the content, and a unique registration ID for tracking purposes.
  
Significance:
* Platform: Knowing where the activity occurred helps differentiate between various marketing efforts and their respective platforms.
* Language: Language information ensures the content's relevance to the targeted audience, critical for global campaigns.
* Registration ID: A unique identifier for the session or user interaction, useful for correlating this activity with other actions taken by the same user or during the same session.

## Documentation Page
Tracking interactions with documentation can reveal if users are seeking help with features, which aligns with KPI 02.
```
{
  "actor": {
    "objectType": "Group",
    "name": "Troubleshooting Customer Persona",
    "member": [{"name": "Persona: Seeking Help"}]
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/viewed",
    "display": {"en-US": "viewed"}
  },
  "object": {
    "id": "https://documentation.example.com/features/[feature-name]",
    "definition": {
      "name": {"en-US": "Feature Documentation for [Feature Name]"},
      "description": {"en-US": "User viewed the documentation for [Feature Name]."},
      "type": "http://adlnet.gov/expapi/activities/documentation"
    }
  },
  "timestamp": "2024-03-27T18:00:00Z",
  "context": {
    "registration": "[unique-registration-id]",
    "platform": "Documentation Page",
    "language": "en-US"
  }
}

```
This statement helps to identify which features might be causing confusion or difficulties, addressing KPI 02 by tracking documentation views related to basic functionality and feature use.

### Documentation page breakdown
  
Actor
```
{
  "objectType": "Group",
  "name": "Troubleshooting Customer Persona",
  "member": [{"name": "Persona: Seeking Help"}]
}
```
Purpose: Identifies a group of users represented by a persona that is engaging with the documentation. This persona reflects users who are seeking assistance or troubleshooting information.
  
Significance: Using personas instead of individual user data allows for privacy-respecting aggregation of behaviors. It helps identify common patterns or issues that a particular user group encounters, informing targeted improvements in documentation and support.
  
Verb
```
{
  "id": "http://adlnet.gov/expapi/verbs/viewed",
  "display": {"en-US": "viewed"}
}
```
Purpose: Specifies the action that the actor performed, which is 'viewed'. This verb indicates that the user has looked at or read through a documentation page.
  
Significance: Tracking views on documentation pages is essential for understanding which resources are being utilized and which are overlooked. It helps assess the effectiveness of documentation in addressing user needs and identifying areas for enhancement.
Object
```
{
  "id": "https://documentation.example.com/features/[feature-name]",
  "definition": {
    "name": {"en-US": "Feature Documentation for [Feature Name]"},
    "description": {"en-US": "User viewed the documentation for [Feature Name]."},
    "type": "http://adlnet.gov/expapi/activities/documentation"
  }
}
```
Purpose: The object provides details about the specific documentation page that was viewed, related to a particular feature of the product.
  
Significance: This allows for granular tracking of user interest and difficulties with specific product features. By understanding which features require users to seek out documentation, the team can pinpoint areas where the product may need to be more intuitive or where additional instructional materials could be beneficial.
  
Timestamp
```
"timestamp": "2024-03-27T18:00:00Z"
```
Purpose: Records the exact moment the documentation page was accessed.
  
Significance: Timestamps are vital for temporal analysis, such as identifying trends in documentation usage over time, peak periods of documentation access, and measuring the impact of documentation updates on user engagement.
  
Context
```
{
  "registration": "[unique-registration-id]",
  "platform": "Documentation Page",
  "language": "en-US"
}
```
Purpose: Offers additional context about the interaction, including the platform (Documentation Page), the content language, and a unique session or user identifier.
  
Significance:
* Platform: Distinguishes the source of the activity, allowing for analysis across different content delivery platforms.
* Language: Ensures content accessibility and relevance to the audience, highlighting the importance of language-specific documentation.
* Registration ID: Facilitates tracking the user's journey through the documentation, enabling correlation with other actions or patterns of engagement.

## Learning Management System (LMS) - Moodle
Tracking course completion rates in Moodle can address the onboarding process completion rate (KPI 03).
```
{
  "actor": {
    "objectType": "Group",
    "name": "Learning Enthusiast Persona",
    "member": [{"name": "Persona: Committed Learner"}]
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {"en-US": "completed"}
  },
  "object": {
    "id": "https://lms.example.com/courses/[course-id]",
    "definition": {
      "name": {"en-US": "Onboarding Course for [Product Name]"},
      "description": {"en-US": "User completed the onboarding course for [Product Name]."},
      "type": "http://adlnet.gov/expapi/activities/course"
    }
  },
  "timestamp": "2024-03-27T20:00:00Z",
  "context": {
    "registration": "[unique-registration-id]",
    "platform": "LMS",
    "language": "en-US"
  }
}
```
This statement directly supports KPI 03 by measuring completion rates of the onboarding process.

### Learning Management System (LMS) Breakdown
  
Actor
```
{
  "objectType": "Group",
  "name": "Learning Enthusiast Persona",
  "member": [{"name": "Persona: Committed Learner"}]
}
```
Purpose: Represents the group of users engaging with the LMS, characterized by a specific learner persona. This persona reflects individuals highly engaged in completing courses.
  
Significance: Personas enable the analysis of learning behaviors and patterns across similar types of users, offering insights into how different segments interact with educational content. This approach respects user privacy while providing valuable data for improving learning pathways and materials.
  
Verb
```
{
  "id": "http://adlnet.gov/expapi/verbs/completed",
  "display": {"en-US": "completed"}
}
```
Purpose: Specifies the action taken by the actor, indicating the completion of a course. This verb conveys achievement and progression.
  
Significance: Tracking course completions is critical for measuring the effectiveness of learning content and pathways. It helps identify which courses are effectively meeting learning objectives and which might need adjustments to improve learner engagement and success rates.
  
Object
```
{
  "id": "https://lms.example.com/courses/[course-id]",
  "definition": {
    "name": {"en-US": "Onboarding Course for [Product Name]"},
    "description": {"en-US": "User completed the onboarding course for [Product Name]."},
    "type": "http://adlnet.gov/expapi/activities/course"
  }
}
```
Purpose: Details the specific course within the LMS that the user completed, providing context for the action.
  
Significance: This component allows for the tracking of engagement and completions at a granular level, helping to understand which courses are most effective at onboarding new users and contributing to their proficiency with the product. It supports targeted improvements to course content and structure, enhancing the overall learning experience.
  
Timestamp
```
"timestamp": "2024-03-27T20:00:00Z"
```
Purpose: Marks the exact time when the course was completed, ensuring precise tracking of user progress and course effectiveness over time.
  
Significance: The inclusion of timestamps in learning data is vital for temporal analyses, such as understanding how long it takes users to complete courses and identifying trends in learning engagement across different times or seasons.
  
Context
```
{
  "registration": "[unique-registration-id]",
  "platform": "LMS",
  "language": "en-US"
}
```
Purpose: Provides additional contextual details about the learning activity, including the platform (Moodle LMS), the language of the course content, and a unique identifier for the session or user.
  
Significance:
* Platform: Identifies the LMS as the source of the activity, useful for integrating data across various learning platforms.
* Language: Ensures the relevance and accessibility of learning content to diverse user groups.
* Registration ID: Allows for the correlation of this specific learning activity with other actions or courses completed by the same user, enabling a comprehensive view of the learner's journey.

## Product Telemetry (Akaunting with Pendo)
Capturing interactions within the product can inform on both feature use and engagement levels, supporting KPIs 01 and 04.
```
{
  "actor": {
    "objectType": "Group",
    "name": "Active User Persona",
    "member": [{"name": "Persona: Active Feature User"}]
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/interacted",
    "display": {"en-US": "interacted"}
  },
  "object": {
    "id": "https://product.example.com/features/[feature-name]",
    "definition": {
      "name": {"en-US": "[Feature Name] Interaction"},
      "description": {"en-US": "User interacted with [Feature Name] in the product."},
      "type": "http://adlnet.gov/expapi/activities/feature"
    }
  },
  "timestamp": "2024-03-27T22:00:00Z",
  "context": {
    "registration": "[unique-registration-id]",
    "platform": "Product Telemetry",
    "language": "en-US",
    "extensions": {
      "http://id.tincanapi.com/extension/feature-use-frequency": "Daily",
      "http://id.tincanapi.com/extension/engagement-score": "[calculated-score]"
    }
  }
}
```
This statement is crucial for understanding feature interaction and engagement, relevant to KPIs 01 and 04, by tracking how often features are used and the engagement score based on interactions.
  
### Product Telemetry Breakdown
Actor
```
{
  "objectType": "Group",
  "name": "Active User Persona",
  "member": [{"name": "Persona: Active Feature User"}]
}
```
Purpose: Represents a collective user persona engaging with the product. This persona encompasses users characterized by active interaction with specific features, capturing a broad spectrum of user behaviors without identifying individual actions.
  
Significance: Personas allow for the analysis of aggregated user behavior, facilitating the identification of patterns in feature use. This strategic approach supports product development decisions and user experience optimizations while maintaining user anonymity.
  
Verb
```
{
  "id": "http://adlnet.gov/expapi/verbs/interacted",
  "display": {"en-US": "interacted"}
}
```
Purpose: Describes the user's action within the product, specifically their interaction with a feature. This verb encompasses a wide range of activities, from simple clicks to complex sequences of actions.
  
Significance: Understanding the nature and frequency of interactions with product features is crucial for evaluating feature engagement levels. It helps identify which features are most valuable to users, which may require additional guidance or improvement, and informs onboarding and tutorial strategies.
  
Object
```
{
  "id": "https://product.example.com/features/[feature-name]",
  "definition": {
    "name": {"en-US": "[Feature Name] Interaction"},
    "description": {"en-US": "User interacted with [Feature Name] in the product."},
    "type": "http://adlnet.gov/expapi/activities/feature"
  }
}
```
Purpose: Specifies the particular feature within the product that the user interacted with, providing clear context for the action.
  
Significance: This detailed identification of the feature involved in the interaction allows for granular analysis of user engagement across the product's ecosystem. It aids in recognizing which features drive the most user engagement and satisfaction, guiding the prioritization of development and optimization efforts.
  
Timestamp
```
"timestamp": "2024-03-27T22:00:00Z"
```
Purpose: Indicates the exact moment of the interaction, ensuring precise temporal tracking of user activities.
  
Significance: Timestamps are essential for temporal analysis, such as understanding user behavior patterns over time, assessing the immediate impact of new features or updates, and optimizing feature accessibility based on user activity peaks.
  
Context
```
{
  "registration": "[unique-registration-id]",
  "platform": "Product Telemetry",
  "language": "en-US",
  "extensions": {
    "http://id.tincanapi.com/extension/feature-use-frequency": "Daily",
    "http://id.tincanapi.com/extension/engagement-score": "[calculated-score]"
  }
}
```
Purpose: Provides additional details about the interaction, including the platform used (Product Telemetry), the language setting, and specific metrics like feature use frequency and engagement score.
  
Significance:
* Platform: Identifies the digital environment where the interaction occurred, distinguishing between different contexts of use.
* Language: Highlights the importance of localized user experiences and content accessibility.
* Extensions:
* Feature Use Frequency: Offers insights into how often users engage with specific features, which is invaluable for identifying core functionalities and potential areas for enhancement.
* Engagement Score: A calculated metric providing a quantitative measure of user engagement with the feature, aiding in the evaluation of feature effectiveness and user satisfaction.