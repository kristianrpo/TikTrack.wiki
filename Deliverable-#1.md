# 1. Project Overview
## 1.1. Description of the problem and its software solution
Magneto, a leading platform for job posting and search in Colombia, faces a significant challenge in expanding the reach and visibility of its job listings in less well-known or hard-to-access cities. Despite leveraging advanced technology to streamline recruitment processes, many job opportunities fail to reach qualified candidates in these regions. This issue stems from:
- **Low visibility in local markets:** Job postings on Magneto are not always accessible to candidates in small or remote cities, where digital platform usage may be limited, infrequent, or unknown.
- **Difficulty in finding location-specific influencers:** In many cases, identifying influencers who are relevant to a specific region is challenging, limiting the effectiveness of job promotions in reaching local audiences.

This challenge not only affects companies posting job vacancies on Magneto but also restricts job opportunities for candidates in underdeveloped regions, creating a cycle of low recruitment effectiveness.

To address this issue, we propose the development of TikTrack, a platform that connects Magneto with local TikTok influencers to amplify the reach of job postings. The app’s core functionalities include:
- `Influencer search and classification` based on location and key engagement metrics.
- `Automated outreach mechanisms` to streamline the initial contact with influencers, saving time by utilizing AI for message refinement and templates to simplify message creation.
- `A quality assurance system` to detect and filter misclassified influencers, ensuring relevant and effective collaborations.

By implementing TikTrack, Magneto will significantly expand the reach of its job postings, allowing partner companies to connect with a broader audience and attract more candidates.

## 1.2. People and roles in the project

<div align="center">
<table>
<tr>
    <th> Name </th>
    <th> Email Address </th>
    <th> Role </th>
</tr>
<tr>
    <td>Paulina Cerón Mancipe </td>
    <td>pceronm@eafit.edu.co</td>
    <td>Scrum Master</td>
</tr>
<tr>
    <td>Sebastian Jimenez Mercado</td>
    <td>asjimenezm@eafit.edu.co</td>
    <td>Product Designer</td>
</tr>
<tr>
    <td>Kristian Restrepo Osorio</td>
    <td>krestrepoo@eafit.edu.co</td>
    <td>Architect</td>
</tr>
<tr>
    <td>Evelyn Zapata Tobón</td>
    <td>eazapatat@eafit.edu.co</td>
    <td>Tester</td>
</tr>
</table>
It is important to clarify that all team members are developers of the application.
</div>

## 1.3. Target public and context

<div align="center">
<img src = "https://github.com/user-attachments/assets/2eca9cb2-473f-4fbc-855e-ba12f0cb3aa0" width=900 alt="Context Diagram"/>

<a href="https://miro.com/welcomeonboard/Z2xlRExSODBrWTdKRGFtRXBHeE0xK0hXS1JBa0EzTWNrUDlRSTFRYnBEcEpueWxFZjlCY2NrWWpIbC9JcG5zV2M0YkJ0OUwyNFB0YWhDc1RLN2FkWXBpTnZaSUF6Y1JLYUFaMktYMlh4cGlrbXlOVXNPZUsySitqM1VYSlZNWXAhZQ==?share_link_id=579818863276"> You can find the context diagram here </a>
</div>

- **User (Magneto Worker - Recruiter or Marketing Analyst):** A Magneto employee who uses TikTrack to expand the reach of job offers in lesser-known cities through local influencers. Their interaction flow with the platform allows them to register by sending their user information to the app, as well as manage said information, search for and request influencer information based on location and engagement metrics, send contact messages using predefined templates or writing their own texts, and report misclassified influencers to improve the system's quality.  

- **Administrator (Magneto Manager or Supervisor):** A user with higher permissions within the platform. In addition to performing all the actions of a standard user, they have the ability to manage influencers by deleting those who have been reported as misclassified, ensuring that the information is accurate and relevant. They can also create and modify message templates to optimize recruiters’ communication with influencers, facilitating a more efficient and structured contact.  

- **AI Model:** An intelligent component within TikTrack responsible for improving the quality of messages sent to influencers. It receives as input the messages written by users or supervisors. Its function is to analyze and enhance the message content, ensuring a clearer and more effective tone before sending it. Once processed, the TikTrack application returns an improved version of the message to the user so they can use it for influencer communication.  

- **TikTok Application:** The platform from which TikTrack obtains information about influencers. TikTrack connects to TikTok through the **TikTrack Scraper System**, which extracts user data based on city hashtags or specific influencer names. This information is then sent to the **Influencer Classification System**, which analyzes and categorizes it according to engagement metrics and geographic relevance. Finally, the classified data is stored in the **TikTrack Database**, allowing users and supervisors to access and use it in their contact strategies.  

- **TikTrack Database:** The central repository where all the information used by the platform is stored. It contains influencer data obtained from TikTok, user and supervisor information, as well as predefined message templates. It also records reports of misclassified influencers, allowing supervisors to review and delete them if necessary. Whenever a user requests information about an influencer or sends a message, the application accesses this database to retrieve the necessary information and complete the operation.  

- **TikTrack Scraper System:** The module responsible for collecting TikTok user information based on filters such as city hashtags, engagement metrics, or specific influencer names. Its main function is to extract public data from TikTok and send it to the **Influencer Classification System** to determine whether a user meets the criteria of a relevant influencer. Additionally, this system allows updating the information of previously identified influencers when specific names are provided. Once the extraction process is complete, the collected information is transmitted to the **Influencer Classification System**, ensuring that TikTrack has accurate and updated data.  

- **Influencer Classification System:** The module responsible for analyzing and categorizing the information obtained by the **Scraper System**. Its main function is to determine whether the extracted users meet the necessary characteristics to be considered influencers within TikTrack, evaluating metrics such as engagement, content type, and reach. Those who qualify as influencers are stored in the **TikTrack Database** for users and supervisors to access. Additionally, this system allows for information updates when the **Scraper System** retrieves new data from already identified influencers. It is also key in detecting misclassified influencers, allowing supervisors to remove incorrect records and improve the quality of information on the platform.




## 1.4. Description of the interaction process
To describe the interaction process, flow diagrams were made for each of the important elements of the application, one focused on the user and two focused on the operation of the system, which can be seen in the following points.
### 1.4.1. TikTrack Application
<div align="center">
<img src = "https://github.com/user-attachments/assets/8f970376-5866-4919-b33b-07dd699bd64c" width=900 alt="Flowchart TikTrack Application"/>

<a href="https://miro.com/welcomeonboard/Z2xlRExSODBrWTdKRGFtRXBHeE0xK0hXS1JBa0EzTWNrUDlRSTFRYnBEcEpueWxFZjlCY2NrWWpIbC9JcG5zV2M0YkJ0OUwyNFB0YWhDc1RLN2FkWXBpTnZaSUF6Y1JLYUFaMktYMlh4cGlrbXlOVXNPZUsySitqM1VYSlZNWXAhZQ==?share_link_id=579818863276"> If you want to detail the relations between components, you can find the flowchart here </a>
</div>

### 1.4.2. TikTrack Scraper System
<div align="center">
<img src = "https://github.com/user-attachments/assets/feaab342-c4e0-42b5-beb2-ba61708011d7" width=900 alt="Flowchart Scraper System #1"/>
<img src = "https://github.com/user-attachments/assets/a9125d8d-e392-4c76-a4a2-68584ecbb18b" width=900 alt="Flowchart Scraper System #2"/>

<a href="https://github.com/user-attachments/assets/1bb39a77-cb38-4b48-91dc-67e0e05f31b7"> If you want to detail the relations between components, you can find the flowchart here </a>
</div>

### 1.4.3. TikTrack Classification System
<div align="center">
<img src = "https://github.com/user-attachments/assets/feaab342-c4e0-42b5-beb2-ba61708011d7" width=900 alt="Flowchart Classification System"/>

<a href="https://miro.com/welcomeonboard/Z2xlRExSODBrWTdKRGFtRXBHeE0xK0hXS1JBa0EzTWNrUDlRSTFRYnBEcEpueWxFZjlCY2NrWWpIbC9JcG5zV2M0YkJ0OUwyNFB0YWhDc1RLN2FkWXBpTnZaSUF6Y1JLYUFaMktYMlh4cGlrbXlOVXNPZUsySitqM1VYSlZNWXAhZQ==?share_link_id=579818863276"> If you want to detail the relations between components, you can find the flowchart here </a>
</div>

### 1.4.4. Interface MockUps

<a href="https://app.visily.ai/projects/0e49213a-c39d-4771-bf5f-58dce6c42409/boards/1616223/presenter?play-mode=All+screens"> Check here the interactive interface MockUp </a>
</div>

## 1.5. Glossary of terms

- **TikTrack:**  
Platform developed to connect Magneto with local TikTok influencers, aiming to amplify the reach of job offers in lesser-known or hard-to-access cities.

- **Magneto:**  
A Colombian platform that allows job searching and posting across various labor sectors. It streamlines recruitment and selection processes using advanced technology and artificial intelligence.

- **Influencer:**  
Digital profile with a significant presence and a high level of reach and influence due to their reach, engagement, and credibility; whether as an individual, company, or brand.

- **Engagement:**  
A measure of audience interaction with an influencer's content on TikTok. It includes metrics such as likes, comments, shares, and views, indicating the level of connection with their followers.

- **Metrics:**  
Quantifiable data used to measure an influencer's performance, such as the number of followers, engagement rate, reach, and audience demographics.

- **Report:**  
An action taken by TikTrack users or supervisors to flag misclassified influencers or those who do not meet the established criteria. These reports are reviewed by supervisors, who can remove incorrect influencers.

- **Filters:**  
A set of parameters applied in TikTrack to efficiently search and classify influencers. Examples of filters include geographic location, engagement level, audience reach, and type of content published.

-  **Message Templates:**  
Predefined texts in TikTrack that administrators can use to send messages to influencers. These templates can be customized according to the needs of each campaign.

- **Reach:**  
The number of people who can view an influencer's content. In TikTrack, reach is a key metric for selecting suitable influencers.

- **Local Audience:**  
A group of people located in a specific region (city or geographic area) who follow an influencer on TikTok. TikTrack focuses on influencers with local audiences to promote job offers in those areas.

- **TikTrack Database:**  
The central repository where all information used by TikTrack is stored, including influencer data, metrics, messages, and reports.

- **Scraper System:**  
The TikTrack module responsible for collecting user information from TikTok based on filters such as city hashtags, engagement metrics, or specific influencer names. Its main function is to extract public TikTok data and send it to the Influencer Classification System to determine whether a user meets the criteria of a relevant influencer. It also allows updating information on previously identified influencers when specific names are provided.

- **Influencer Classification System:**  
A TikTrack component that analyzes the information gathered by the Scraper System and determines whether a user meets the criteria to be considered an influencer within the platform. It evaluates metrics such as engagement, content type, and reach. Those who qualify as influencers are stored in the TikTrack database for use by users and supervisors. Additionally, this system enables information updates when the Scraper System retrieves new data on already identified influencers. It also plays a key role in detecting misclassified influencers, allowing supervisors to remove incorrect records and improve the quality of information on the platform.

- **Supervisor (Magneto Administrator):**  
A user with advanced permissions in TikTrack who, in addition to performing the functions of a recruiter, can manage reported influencers and create message templates.

- **Recruiter (Magneto User):**  
A Magneto worker who uses TikTrack to find local influencers and contact them to promote job offers in less explored regions.

- **Message Optimization:**  
A process carried out by the AI Model within TikTrack, which improves the wording of messages sent by users to influencers to ensure clarity and effectiveness.

- **Data Storage:**  
The process through which the extracted and classified information in TikTrack is saved in the TikTrack Database, allowing access by recruiters and supervisors.

# 2. Determination of requirements
## 2.1. Functional requirements
The requirement elicitation technique used was the **MoSCoW** method. Using this approach—based on a prior brainstorming session to establish a general understanding of our application's context—we classified our user stories according to their level of relevance: Must-Have, Should-Have, Could-Have, and additionally identified what the application Wont-Have.

During the organization of user stories under this method, each team member was assigned a specific color of sticky note. Starting from the Must-Have category down to the Wont-Have, each member placed what they considered a necessary feature for the application according to the given classification.

This process took place on February 1, 2025, during a call lasting approximately 4 hours, 13 minutes, and 53 seconds. A significant portion of the call was dedicated to conducting this technique and the initial brainstorming session to ensure that all team members aligned on a shared understanding of the application requirements. The session was attended by all team members, with three participating synchronously and one asynchronously.

Attached Evidence:
- **Initial brainstorming** session to clarify the overall project context and functionalities.
<div align="center">
<img src = "https://github.com/user-attachments/assets/033c98cf-9d86-495a-8940-58b838aff350" width=800 alt="Brainstorming"/>
</div>

- **MoSCoW** requirement elicitation process based on the initial brainstorming.
<div align="center">
<img src = "https://github.com/user-attachments/assets/16d389c7-1590-41a9-8da1-eb57efeee31f" width=800 alt="MoSCoW diagram"/>

<a href="https://miro.com/welcomeonboard/Z2xlRExSODBrWTdKRGFtRXBHeE0xK0hXS1JBa0EzTWNrUDlRSTFRYnBEcEpueWxFZjlCY2NrWWpIbC9JcG5zV2M0YkJ0OUwyNFB0YWhDc1RLN2FkWXBpTnZaSUF6Y1JLYUFaMktYMlh4cGlrbXlOVXNPZUsySitqM1VYSlZNWXAhZQ==?share_link_id=579818863276"> You can find the MoSCoW technique diagram here </a>

</div>

- Call duration and list of participants.
<div align="center">
<img src = "https://github.com/user-attachments/assets/c4756c41-3a8d-456a-9324-af747de28dc5" width=800 alt="Call and participants information"/>
</div>

## 2.2. Background exploration
### 2.2.1. HypeAuditor
[HypeAuditor](https://hypeauditor.com/) is a marketing intelligence and analytics platform focused on influencers and social media. Unlike our application, HypeAuditor requires influencers to register on the platform, making them available for businesses seeking partnerships for advertising campaigns. In contrast, our application utilizes influencer scrapping, allowing real-time access to up-to-date information. Additionally, HypeAuditor operates on a global scale and filters influencers by country, whereas our application, TikTrack, is designed exclusively for influencers in Colombia, with the ability to filter them by specific cities. It is also important to clarify that HypeAuditor gathers information from multiple platforms, such as Instagram and TikTok, whereas our platform exclusively utilizes data from TikTok.

<div align="center">
<img src = "https://github.com/user-attachments/assets/bc998830-471b-4ae1-9a7a-946ca9d4efa4" width=800 alt="HypeAuditor landing page"/>
<img src = "https://github.com/user-attachments/assets/72b0492f-ccd0-4595-8698-6404dfd57c68" width=800 alt="HypeAuditor list influencers"/>
<img src = "https://github.com/user-attachments/assets/d4bf8be2-8178-42e7-b48b-ca8ec11cca5c" width=800 alt="HypeAuditor detail influencer"/>
</div>

### 2.2.2. Upfluence
[Upfluence](https://www.upfluence.com/) is an influencer marketing platform that enables brands to discover, analyze, and manage collaborations with content creators on social media platforms like Instagram, TikTok, YouTube, and Twitch. The platform facilitates communication with influencers directly through its system, which may reduce credibility for some influencers who prefer to be contacted via the brand’s official social media account.

In contrast, TikTrack allows direct integration with a company’s official TikTok account, enabling businesses to send messages with a single click from their verified profile. Additionally, our application will also offer a comparison feature, allowing users to analyze and compare metrics for up to five influencers simultaneously.
<div align="center">
<img src = "https://github.com/user-attachments/assets/7aac3a3f-d83c-4256-8b5b-bf7dc640827f" width=800 alt="Upfluence landing page"/>
<img src = "https://github.com/user-attachments/assets/85c32111-a616-42a0-a42c-0dd143f4c95a" width=800 alt="Upfluence list influencers"/>
<img src = "https://github.com/user-attachments/assets/a02ad358-0d11-4cf8-8732-54215beb70fa" width=800 alt="Upfluence detail influencer"/>
<img src = "https://github.com/user-attachments/assets/3290a934-0f85-4739-82df-a042ed0f5062" width=800 alt="Upfluence comparison"/>
</div>

### 2.2.3. Social Blade
[Social Blade](https://socialblade.com/) is a platform for analyzing statistics and account growth on social media platforms like YouTube, TikTok, Instagram, and Twitter. It allows users to track followers, views, estimated earnings, and growth projections for content creators and brands.

However, this platform does not support automatic messaging to influencers, whether through templates or manually written messages. Additionally, it does not offer features to save or like influencers for future reference. It also does not allow filtering influencers by cities within Colombia.

<div align="center">
<img src = "https://github.com/user-attachments/assets/b2a19447-577e-4bb2-8972-429e52c28d2e" width=800 alt="Social Blade landing page"/>
<img src = "https://github.com/user-attachments/assets/d93188b5-b42c-4317-9b5a-6f191331219e" width=800 alt="Social blade list user platforms"/>
<img src = "https://github.com/user-attachments/assets/5e25dd25-97f0-4ab9-ab33-3ce1e0688576" width=800 alt="Social blade detail influencer"/>
</div>

# 3. User story mapping and product backlog

## 3.1. Story mapping
![TickTrack - Story Mapping](https://github.com/user-attachments/assets/f97a1551-743a-42fb-9c56-5901bace7927)
## 3.2. Backlog
To access TikTrack's backlog and review the user stories along with their respective epics (milestones), you can visit the following link:
🔗 [Product Backlog](https://github.com/users/kristianrpo/projects/3/views/1)

The user stories have been organized into the following epics (milestones):
- Account management
- Data management
- Influencers communication
- Influencers management
- Report management

## 3.3. Sprint #1 planning
The user stories in the backlog are organized and detailed by Sprint, ensuring structured execution and tracking.

Each user story includes:
- A comprehensive list of tasks to be completed
- Clearly defined acceptance criteria for validation
- Effort estimation to assess workload and complexity
- Assigned responsible to ensure accountability

You can access the detailed Sprint 1 backlog through the following link: 
🔗 [Sprint 1 - Backlog](https://github.com/users/kristianrpo/projects/3/views/1?VerticalGroupedBy%5BcolumnId%5D=165359054&filterQuery=iteration%3A%22Iteration+1%22+)

![image](https://github.com/user-attachments/assets/1095d2c5-2f22-4fb1-ac3b-2b9ce5569089)
![image](https://github.com/user-attachments/assets/2a12ff59-b3a1-4909-a8ef-dd195f3032e3)


# 4. Architecture design
## 4.1. Scope

The development of the TikTrack MVP (Minimum Viable Product) will focus on implementing the essential functionalities that validate the platform's value proposition and its impact on expanding the reach of Magneto's job offers through TikTok influencers. While the complete solution envisions a platform with multiple advanced automation and artificial intelligence capabilities, the MVP will be limited to critical functionalities that allow testing the concept and receiving early user feedback.

**Features included in the MVP:**

- **User registration and login**

  - Implementation of basic authentication for users and supervisors.
  - Account management (creation, editing, and deletion of profiles).

- **Search and visualization of influencers**

  - Influencer search system based on names and city hashtags.
  - Visualization of detailed influencer information obtained from TikTok.

- **Initial classification of influencers**

  - Integration of the TikTok scraper to extract public user information based on location hashtags and influencer names.
  - Basic influencer classification system based on engagement metrics.

- **Interaction with influencers**

  - Sending messages to influencers through the platform, with the option to use predefined templates.

- **Reporting and validation system for influencers**

  - Users can report misclassified influencers or those not interested in collaborations.
  - Supervisors can view and manage these reports, with the option to mark influencers as inactive.

- **Basic message management**

  - Creation and sending of personalized messages or predefined templates.
  - Storage of sent messages for future reference.


The MVP will serve as a functional first version of TikTrack, allowing its effectiveness to be evaluated and key information to be gathered for future iterations. Based on the results obtained, improvements and additional functionalities to be developed in later versions will be defined.



## 4.2. System dimensions and non-functional requirements

**System Dimensions**  
To estimate the size and capacity that TikTrack will need to handle, the following aspects are considered:  

- **Expected number of users:**  
  - There is no exact information on the number of users that Magneto may potentially provide, but it is estimated to be approximately **20 users**, including Magneto workers and supervisors.  

- **Expected system requests:**  
  - Each user is estimated to perform between **5 and 20 influencer searches per session**.  
  - In a high-load scenario, the system must handle between **20 and 50 requests per second** for database queries and message processing.  

- **Expected response time:**  
  - **Internal database queries:** <500ms per request.  
  - **Influencer search and filtering:** <2s under normal conditions.  
  - **AI-optimized message generation:** <5s depending on the model or integration used.  

**Non-Functional Requirements**  

 **Security:**  
- Implementation of authentication and authorization to protect access.  
- Encryption of sensitive data (users, messages, credentials).  
- Protection against SQL injection, XSS, and CSRF attacks.  
- Monitoring and detection of suspicious access.  

 **Scalability:**  
- Use of a service-based or modular architecture, allowing components to scale independently.  
- Optimized database with indexes and cache to reduce query times.  

 **Accessibility:**  
- Keyboard navigation options and support for screen readers.  
- Responsive design, ensuring compatibility with mobile devices and tablets.  

 **Usability:**  
- Intuitive platform with a simple and optimized navigation flow to minimize the learning curve.  
- Message and notification system that guides users through each step of the process.  
- Usability testing with real users to improve the experience.  


## 4.3. Domain modeling

<div align="center">
<img src = "https://github.com/user-attachments/assets/3e4cf738-a666-4e0b-8362-217e538d9079" alt="Domain modeling"/>

<a href="https://miro.com/app/board/uXjVLlMbMCE=/?moveToWidget=3458764616615033618&cot=14"> You can find the model here </a>
</div>

The domain model represents how the elements of the solution interact within the domain. This model structures communication, reporting, and moderation to ensure smooth platform operation.

A **user** searches for influencers, create messages, and can generate reports if issues arise.
A **message** is written by users and supervisors, and is received by influencers as part of their interaction.
An **influencer** has reports by users, is desactivated by supervisors and receives messages. 
A **report** is created by users to report misclasified influencers, or not interested influencers and is reviewed by supervisors.
A **supervisor** creates templates messages, reviews reports and can deactivate influencers if necessary.

## 4.4. System components diagram

<div align="center">
<img src = "https://github.com/user-attachments/assets/492b5628-c49e-4785-a2da-a2414bc29457" width=900 alt="Components modeling"/>

<a href="https://miro.com/app/board/uXjVLlMbMCE=/?moveToWidget=3458764616733369052&cot=14"> You can find the model here </a>
</div>

This diagram represents the TikTrack web application system, structured into three main components: Client, Server, and Data Management.

The Client section consists of the Web App Frontend, which enables users to register, search for influencers, send messages, and manage reports and profiles. It communicates with the backend via HTTP requests and responses.

The Server hosts the Web App Backend, which is responsible for user management, influencer searches, messaging, and report generation. It includes:
- User Management, which handles user profiles and authentication.
- Influencer Search Engine, which retrieves influencer data.
- Messaging Service, which processes user messages.
- Report Service, which generates and manages reports.

Additionally, the Server integrates external services:
- A Web Scraping Service that extracts influencer data.
- An AI Message Enhancement API that optimizes messages before sending.

The Data Management section contains three databases:
- Users Database (storing user profiles and authentication data).
- Influencers Database (storing scraped influencer data for searches).
- Templates Database (storing predefined message templates).
The Web App Backend interacts with the databases via direct SQL queries, ensuring efficient data retrieval and storage.

This architecture ensures a structured and efficient flow of data between users, the backend system, and external sources such as TikTok. Since this is an early-stage development diagram, it provides a high-level overview of the necessary components and remains subject to future modifications.


# 5. Prototype acceptance tests
## 5.1. User Story Table

| Case ID | Scenario | Testing steps | Expected result | 
|--------------------|---------------------------------------------|---------------|------------|
| US01-C01 | A TikTok user meets the predefined thresholds for being classified as an influencer | 1. Retrieve the user's follower count and engagement metrics. 2. Compare the retrieved metrics against the predefined thresholds for influencers. 3. Classify the user as an "Influencer" if they meet the required thresholds. | The user is successfully classified as an "Influencer" and stored in the database |
| US01-C02 | A user has been classified as an influencer, and their details must be saved in the database | 1. Classify a TikTok user as an influencer. 2. Finalize the evaluation process. 3. Store the specific data in the database| The influencer's information is correctly stored in the database, and the data can be retrieved for future use |
| US11-C01 | The user wants to see available filters when searching for influencers | 1. Navigate to the influencer search page. 2. View the search interface. 3. Verify that filter options such as follower count, engagement rate, and city are visible. | The influencer search page displays filter options for follower count, engagement rate, and city |
| US11-C02 | The user applies one or multiple filters to refine the search results | 1. Navigate to the influencer search page. 2. Select one or multiple filters (e.g., follower count and engagement rate). 3. Perform the search. 4.Verify that only influencers matching the selected filters are displayed. | The search results show only influencers that meet all selected filter criteria |
| US11-C03 | The user applies a filter but no influencers match the selected criteria | 1. Navigate to the influencer search page. 2. Select one or multiple filters (e.g., follower count and engagement rate). 3. Perform the search. 4.Verify that the message "No influencers found with the selected filters." is displayed | A message appears stating, "No influencers found with the selected filters." when no matching influencers are found|
| US03-C01| The user wants to see a list of influencers with their key details| 1. Navigate to the influencers listing page. 2. Wait for the page to load. 3.Verify that each influencer entry displays the determined details| The influencers listing page displays a list of influencers with their profile picture, name, follower count, and EVR. |
| US02-C01| The user wants to view detailed information about an influencer.| 1. Navigate to the influencer listing page. 2. Click on an influencer’s profile to open the detail page. 3. Verify that the page displays the determined account information, including performance metrics| The influencer detail page displays all relevant account information and performance metrics.|
| US10-C01|  The user searches for influencers using the search bar. | 1. Navigate to the influencer management page. 2. Locate the search bar at the top of the page. 3. Enter a valid search term (e.g., an influencer’s name or username). 4. Press "Enter" or click the search button. | The system displays a list of influencers matching the search term, showing relevant profile details |
| US11-C02| The user searches for an influencer that does not exist in the system. | 1. Navigate to the influencer management page. 2.Locate the search bar. 3. Enter a search term that does not match any influencer (e.g., a random or nonexistent name). 4. Press "Enter" or click the search button.| The system displays a message indicating that no influencers match the search criteria |
| US12-C01 | The system scrapes TikTok posts using predefined location-based hashtags | 1.Provide a specific location for the search. 2. Trigger the system to search for TikTok content using predefined hashtags. 3. Verify that the system collects relevant posts. 4. Check that each post includes the post URL, creator username, number of likes, number of comments, and post timestamp | The system successfully collects and stores relevant posts containing the required data fields |
| US12-C02 | The system extracts profile details from identified TikTok users | 1. Ensure the system has collected relevant posts. 2. Identify unique content creators from the collected posts. 3. Retrieve the creator’s profile name, bio/description, profile URL, and follower count. 4. Verify that all retrieved profile data is accurate and stored in the system.| The system extracts and stores profile details of TikTok content creators |
| US12-C03 | The system analyzes a creator’s recent activity | 1. Ensure the system has retrieved the creator’s profile information. 2. Access the last 20 posts from the creator’s TikTok profile. 3. Extract engagement metrics, including the number of likes, comments, shares, saves, and views for each post. 4. Verify that all engagement data is correctly stored in the system. | The system successfully extracts engagement-related metrics from the creator’s last 20 posts |
| US15-C01 | A new user registers with an email and password | 1. Open the registration page. 2. Enter a valid email and password. 3. Submit the registration form. 4. Verify that the system validates the email and password. 5. Confirm that the account is created successfully. | The system validates the credentials and creates the user's account. |
| US15-C02 | The system saves user details after successful registration | 1. Complete the user registration process. 2. Verify that the database stores the user’s email, hashed password, role, and registration date. 3. Ensure that no plaintext passwords are stored. | The system securely saves user data, including email, hashed password, role, and registration date |
| US19-C01 | A user logs in with correct credentials | 1. Open the login page. 2. Enter a valid email and password. 3. Click the "Login" button. 4. Verify that the system authenticates the credentials. 5. Ensure the user is redirected to their dashboard. |  The system grants access to the user's dashboard upon successful authentication |
| US19-C02 | A user enters incorrect login credentials. | 1. Open the login page. 2. Enter an invalid email or password. 3. Click the "Login" button. 4. Verify that the system rejects the login attempt. 5. Check that an error message is displayed.| The system prevents access and displays an error message |
| US18-C01 | A supervisor accesses the user management panel to view account details | 1. Log in as a supervisor. 2. Navigate to the user management panel. 3. Verify that a list of users is displayed. 4. Check that each user entry includes email, role, and last login date. | The system displays a list of users with their email, role, and last login date |
| US18-C02 | A supervisor selects a user to view more details | 1. Log in as a supervisor. 2. Navigate to the user management panel. 3. Click on a specific user from the list. 4. Verify that additional details, such as activity logs and assigned permissions, are displayed. | The system shows the selected user's detailed information, including activity logs and assigned permissions |

 
 
 

 



