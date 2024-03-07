# Purpose
This [repository](https://github.com/bilarikan/learning-experiments-xapi/branches), [wiki](https://github.com/bilarikan/learning-experiments-xapi/wiki), and [plan](https://github.com/users/bilarikan/projects/3) are designed as an educational project focused on utilizing xAPI to visualize how a browser-based application measures customer enablement.  
  
It will involve the learning of xAPI functionality, evaluating how it integrates with various platform architectures, and determining practices for reporting the data. It will also cover the identification of effective measurement methods and visualization practices to complete this process. The project encompasses a full cycle of implementation, testing, integration, and confirmation of the successful implementation and insightful data represented to visualize how a browser-based application could measure customer enablement.

# Current Landscape of the project scenario
Analysis of existing systems and measurement methods, with a brief look into the challenges and limitations with the current approach.

+----------------+    +-----------------------+    +------------------+
| Community Forum |    | Marketing Campaign Pages |    | LMS Activity    |
+----------------+    +-----------------------+    +---------||-------+
                                                                   ||
+----------------+                                                 || xAPI Statements
| Documentation Pages |                                         || ----------------> +-----+
+----------------+                                                 ||                                 | LRS |
                                                                   ||                                  +-----+
+------------------+                                                ||
| Product Telemetry |                                               ||
+------------------+    +--------------+                     +------------+
                         | BI Reporting     |                     | Data Modeling |
                         +--------------+                     +------------+



# Proposed approach to the project scenario
Introduction to the proposed solution for aligning the different systems into a common platform.

# Initial Milestones Established
This section outlines the key milestones for the project, each representing a critical phase in the development and implementation process. The milestones cover everything from the initial setup and integration of technologies like xAPI, LMS, DAP, and BI tools, to the creation of fictional content for testing, and finally, to comprehensive system testing.

**1. Static Site Statement**  
Create and configure a static webpage using the Astro framework to send xAPI statements based on user interactions to a testing endpoint.

**2. xAPI from LMS**  
Set up Moodle as the Learning Management System, incorporating xAPI to track and report on learning activities, and ensure correct data transmission to an LRS.

**3. xAPI from DAP**  
Integrate Pendo with Akaunting to track user interactions, configuring it to generate and send xAPI statements for engagement analytics.

**4. LRS Setup**  
Install and configure an SQL-based Learning Record Store (LRS) to receive, store, and manage xAPI statements from various sources.

**5. BI Tool Setup**  
Select and configure a Business Intelligence (BI) tool to connect with the SQL LRS for data analysis and visualization through dashboards.

**6. Measurement Strategy & KPIs**  
Identify and document key metrics and KPIs relevant to customer engagement and learning outcomes, planning their visualization and ongoing tracking.

**7. Data Model & Collection**  
Develop a comprehensive data model supporting the project's measurement strategy, and implement mechanisms for data collection across all systems.

**8. Application Segment for Scenario**  
Choose a segment of Akaunting for a fictional scenario, setting up user interaction tracking and xAPI reporting for customer usage measurement.

**9. Fictional LMS Course Content**  
Create course content within Moodle that includes xAPI activities, focusing on Akaunting use, and test for correct xAPI data generation and sending.

**10. Fictional Documentation Article**  
Develop a documentation article on an Astro-based page, designed to send xAPI statements for reader interactions, relevant to project goals.

**11. Fictional Video Enablement Content**  
Produce video content for the documentation page to enhance user enablement, incorporating xAPI tracking for interaction analysis.

**12. Fictional DAP Onboarding Content**  
Design and implement onboarding content within Pendo for the Akaunting product, configuring xAPI tracking for user interaction insights.

**13. LRS Data Integration**  
Ensure all data sources (webpage, LMS, DAP) are correctly configured and integrated to send xAPI statements to the SQL LRS, conducting tests for data flow accuracy.

**14. BI Integration & Data Model**  
Complete the integration of the BI tool with the LRS, ensuring data accuracy in dashboards and reports, and refine the data model based on initial insights.

**15. System Testing**  
Conduct thorough testing of all systems and integrations to validate the reliability and accuracy of data capture, reporting, and the effectiveness of the measurement strategy.

# Reading List
**Astro** The web framework for content driven sites
* Home page [link](https://astro.build/)
* Documentation [link](https://docs.astro.build/en/getting-started/)
* Astro prerequisites [link](https://docs.astro.build/en/install/auto/)
* Starlight theme for Astro [link](https://github.com/withastro/starlight/tree/main/examples/basics)
* Build an Astro site with Docker [link](https://docs.astro.build/en/recipes/docker/)

**xAPI** The Experience API (or xAPI) is a new specification for learning technology that makes it possible to collect data about the wide range of experiences a person has (online and offline).  
* xAPI.js Communicate over xAPI using JavaScript [link](https://www.xapijs.dev/)
* TinCanJS JavaScript library for xAPI [link](https://rusticisoftware.github.io/TinCanJS/)
* XAPI.com Helping you understand and implement xAPI [link](https://xapi.com/)
* ADL xAPI Experience API (xAPI) Standard [link](https://adlnet.gov/projects/xapi/)
* xAPI specification [link](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#datatransfer)
* xAPI 2.0 specification, documentation, and source code [link](https://opensource.ieee.org/xapi/about)
* cmi5 specification [link](https://adlnet.gov/projects/cmi5-specification/)
* cmi5 best practice guide [link](https://adlnet.gov/assets/uploads/cmi5%20Best%20Practices%20Guide%20-%20From%20Conception%20to%20Conformance.pdf)
* Large list of xAPI resources by Jason Haag [link](https://veracity.it/xapi_developer_ultimate_resource_list) 
* xAPI launch [link](https://github.com/adlnet/xapi-launch?tab=readme-ov-file#the-xapi-launch-algorithm)
* xaAPI wrapper [link](https://github.com/adlnet/xAPIWrapper)
* Intro to Developing Web-based xAPI Content [link](https://github.com/adlnet/Intro-to-Developing-Web-based-xAPI-Content)
* xAPI wrapper 1.11.0 reference [link](https://adlnet.github.io/xAPIWrapper/#xapiwrapper)

**Docker** Provides the ability to package and run an application in a loosely isolated environment called a container
* Documentation [link](https://docs.docker.com/get-docker/)

**SQL LRS** The Apache 2.0 open source xAPI Learning Record Store from Yet Analytics  
* Github [link](https://github.com/yetanalytics/lrsql)
* Overview [link](https://github.com/yetanalytics/lrsql/blob/main/doc/overview.md)
* Docker image [link](https://github.com/yetanalytics/lrsql/blob/main/doc/docker.md)
* Configuration Variables [link](https://github.com/yetanalytics/lrsql/blob/main/doc/env_vars.md)

**PostHog** A site analytics platform
* Documentation [Link](https://posthog.com/tutorials/astro-analytics)

