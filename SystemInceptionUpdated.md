# Thneed_Read - Updated System Inception Model
The System Inception Model provides a high level view of the Thneed_Read System. 
The Model encompasses the initial requirements model, risk analysis, technology plan, security assessment, and architecture for the system. 
This page is the updated version of the page from our initial System Inception, 

- [Thneed_Read - System Inception Model](#thneed_read---system-inception-model)
  - [Requirements Model](#requirements-model)
    - [Product Users](#product-users)
    - [Backlog](#backlog)
    - [Use Case Diagram](#use-case-diagram)
  - [Technology Plan](#technology-plan)
  - [Risk Analysis](#risk-analysis)
    - [Business Goals](#business-goals)
    - [Business Risks](#business-risks)
    - [Business Risk Ratings](#business-risk-ratings)
    - [Technical Risks](#technical-risks)
    - [Technical Risk Severity](#technical-risk-severity)
    - [Mitigation Strategy](#mitigation-strategy)
    <!-- - [Mitigation Strategy With Severity](#mitigation-strategy-with-severity) -->
  - [Effort Estimation](#effort-estimation)
    - [Normal Effort Calculation](#normal-effort-calculation)
    - [Effort Estimation](#effort-estimation-1)
  - [Initial Architecture](#initial-architecture) 

## Requirements Model
### Product Users
| User | Description |
| ---- | ----------- |
| Free User | The Free User is the free tier level of service. Free users will maintain access to basic functions such as tree-estimation services.|
| Premium User |  The Premium User is a paid tier of service. It inherits all the functionality of the Free User and extends it to contain additional features. For example, this additional functionality includes the ability to manage collections of trees and to access up to date market information.
| Advertiser |  An Advertiser is a user of the system who wants to advertise tree services to Users and Premium Users. However, the Advertiser does not get the role Free User in the system or inherit their use-cases. For a fee they are given access to tools to advertise with more granular specificity and help them identify potential clients amongst the Thneed-Read Free Users and Premium Users.
| Administrator |  An Administrator of the system is a permissioned user who moderates and assists Free Users, Premium Users, and Advertisers in the successful operation of the system.|

### Backlog
| Label | User Story |
| ----- | ---------- |
| Evaluate Tree | As a free user, I would like to evaluate the value from a tree so that I can determine the monetary value for the tree |
| **Evaluate Tree Subtasks** |  |
| Volume Estimation | As a free user, I would like to be able to receive an estimate of the volume of useable wood from a scanned tree. |
| Aesthetic Evaluation | As a free user, I would like to be able to receive an estimate of the volume of useable wood from a scanned tree. |
| Projected Growth | As a premium user, I want to be able to project future growth and estimate the future value of trees in my collection to help me determine the correct time to harvest. |
| Assess Risk | As a premium user, I want to be able to assess the risk of the tree not containing the projected cuts of lumber or value so that I can better assess the potential downside of harvesting a tree. |
| **End Evaluate Tree Subtasks** |  |
| Unit Conversion | As a free user, I need a way to convert the units of measurement in the app so that I can see the amount of raw materials using metric or imperial units. |
| Market Metrics | As a free user, I need a view of the current market so I can know when the best time to sell will be. |
| **Market Metrics Subtasks** |  |
| Lumber Value Estimation | As a free user, I want to be able to input data on wood I already have and get an estimate on how much it's worth. |
| **End of Market Metrics Subtasks** |  |
| Tree Collection | As a premium user, I want to be able to manage my collection of current and former trees.|
| **Tree Collection Subtasks** |  |
| Lumber Estimation | As a premium user, I want to see if I can create specific cuts of lumber out of my tree collection. |
| Input Lumber Dimensions | As a premium user, I would like to input the sizes and cuts of lumber so that I can use the raw materials from a scanned tree. |
| Mark Chopped Trees | As a premium user, I need a way to mark a tree as chopped down so that I can differentiate between trees that alive and those that have been fully utilized. |
| **End of Tree Collection Subtasks** |  |
| Advertisments | As an advertiser, I need a way to upload an advertisment so that I can promote my business inside of the app. |
| Offer Tree Service | As an advertiser, I want to be able to offer my services to free users and premium users so that I can find new clients. |
| Target Advertisement | As an advertiser, I need to be able to target my advertisement to users or premium users as well a types, location, and sizes of jobs so that I can find the clients that suit my business best. |
| Analytics | As an administrator, I need a way to see statistics for how our app is being using so I can keep people using our app. |
| Moderate Advertisement | As an administrator, I need to be able to moderate advertisements so that I can protect users from fraud or inappropriate material. |
| Resetting Account | As an administrator, I need to be able to assist clients, premium clients and advertisers in resetting their accounts so that we can assist them in account recovery so that they can have the best experience possible. |
| Authenticate Securely | As a free user, premium user advertiser, or administrator I need to authenticate securely to the service so that no malicious or fraudulent actors can impersonate me or the people I do business with. |
| Profile Information | As a free user, premium user, advertiser, or administrator, I need to be able to store profile information so that my interactions with other participants of the service is made easier and more concise. |
| Direct Message | As a free user, premium user, advertiser, or administrator I need to be able to direct message other users to be able to interact or do business with them privately. |
| Pay for Services | As a premium user or advertiser, I need to be able to pay for my service from the app so that it is as painless as possible. |

### Use Case Diagram
The following diagram provides a graphical depiction of the Thneed-Read App requirement model. Functional requirements are represented using a white background and non-functional requirements are represented using a yellow background. We updated this when going back through and reorganizing the backlog.

<img src="Images/csci_371_thneed_read_use_case_diagram_for_updated_page.png" alt="Use Case Diagram" width=512/>
<!-- <img src="Images/csci_371_thneed_read_use_case_diagram_UPDATED.png" alt="Use Case Diagram" width=512/> -->
<!-- ![Use Case Diagram](Images/csci_371_thneed_read_use_case_diagram.png "Use Case Diagram") -->

## Technology Plan
| **Technology** | **Experience Rating** |
| -------------- | --------------------- |
| **Phone App Technologies** |
| iOS | Tutorial |
| Android | Small Scale |
| React Native | Small Scale |
| **Third Party APIs** |
| Google Maps | Tutorial |
| Third Party Payment Providers | None |
| **Application & Web Development** |
| HTML 5 | Small Scale |
| ReactJS | Small Scale |
| CSS | Small Scale |
| **Server Technologies** |
| Node.js | Tutorial |
| SQL Server | Small Scale |
| **IDEs** |
| Visual Studio Code | Moderate |
| Xcode | Tutorial |
| Android Development Studio | Small Scale |
| **AI Technologies** |
| TensorFlow | None |

## Risk Analysis

### Business Goals
| **ID** | **Business Goal** | **Description** |
| ------ | ----------------- | --------------- |
| Bus-Mkt | Create a market for the Thneed Read application. | We will create a market for the Thneed Read application and generate a profit from it. To accomplish this we need to provide valuable tools and relationships to users and advertisers so that they can offload their trees to the global lumber market with a lower barrier of entry. |
| Bus-Usrs | Users should be able to interact with the application clearly and intuitively. | Users should be able to successfully operate the application with minimal training and instruction. Where possible, the application should operate in ways in which the target users have had previous experience. Additionally, the application should present information to the user in the most accurate and understandable format possible. |
| Bus-Advt | Create a successful ad space that contains the tools required for advertisers to identify potential clients and offer them services. | Advertisement is both a form of monetization as well as source of value for the other system users. Successfully connecting users with trees to users who are willing to harvest those trees is essential to the value proposition of Thnead Read. |
| Bus-Val | To stratify users of the system into different groups and to monetize each group. | Every tier of Thneed Read user will have different needs and expectations.  The system should both provide value to each group and find ways to generate revenue from each group without destroying the overall value proposition of the system. |

### Business Risks
| **ID** | **Business Risk** | **Description** |
| ------ | ----------------- | --------------- |
| Bus-R-1 | The application fails to capture the requirements or implement correctly one or more of the essential services. | The essential services are the backbone of the application and a failure to capture and implement them correctly could destroy the value proposition of the system. This would negatively impact our stated business goals Bus-Mkt and Bus-Advt. |
| Bus-R-2 | The alteration of 3rd party services could cause interruptions in application availability. | Third Party API’s and code libraries will be required to implement the essential services and to satisfy the goals of this project. A modification, without prior notice, of one or more of these services could negatively impact our ability to provide them to our users. |
| Bus-R-3 | Failure or unintended behavior by the AI. | Large variations in the estimated material or value of a tree versus the actual material or value of said tree from the AI could result in reputational damage to the platform and negatively impact our ability to satisfy business goals Bus-Mkt and Bus-Advt. |
| Bus-R-4 | The application does not satisfy the goal of deployment on all relevant platforms. | If the application does not function adequately on all relevant platforms or if it is not released on one of the major application stores then it could negatively impact our ability to satisfy business goals Bus-Mkt, Bus-Usrs and Bus-Advt and cause reputational harm to our business. |

### Business Risk Ratings
| **ID** | **Business Risks** | **Likelihood** | **Impact** | **Severity** |
| ------ | ------------------ | -------------- | ---------- | ------------ |
| Bus-R-1 | The application fails to capture the requirements or implement correctly one or more of the essential services. | M | M | M |
| Bus-R-2 | The alteration of 3rd party services could cause interruptions in application availability. | M | H | M |
| Bus-R-3 | Failure or unintended behavior by the AI. | M | H | M |
| Bus-R-4 | The application does not satisfy the goal of deployment on all relevant platforms. | M | VH | H |
| **Legend** |
| Very High | VH |
| High | H |
| Medium | M |
| Low | L |
| Very Low | VL |

### Technical Risks
| **ID** | **Technical Risks** | **Likelihood** |
| ------ | ------------------- | -------------- |
| Tech-R-1 | Limited experience developing mobile apps. | VH |
| Tech-R-2 | Limited experience in developing AI. | VH |
| Tech-R-3 | Limited experience implementing third-party APIs. | H |
| Tech-R-4 | Limited experience in developing secure software. | H |
| Tech-R-5 | Wide scope of app makes testing very complicated. | H |
| Tech-R-6 | Limited experience developing advertising space. | H |
| Tech-R-7 | The application architecture, implementation, or chosen technologies cannot scale to meet demand. | M |
| Tech-R-8 | The app is susceptible to cross-site scripting attack. | VH |
| Tech-R-9 | The app is susceptible to a PITM attack. | M |
| Tech-R-10 | The backend application is susceptible to a buffer overflow attack. | M |
| Tech-R-11 | The database is susceptible to a SQL injection attack. | VH |

### Technical Risk Severity
| **ID** | **Technical Risk** | **Bus-Mkt** | **Bus-Usrs** | **Bus-Advt** | **Bus-Val** |
| ------ | ------------------ | ----------- | ------------ | ------------ | ----------- |
| Tech-R-1 | Limited experience developing mobile applications. | M | VH | H | H |
| Tech-R-2 | Limited experience in developing AI. | H | - | - | VH |
| Tech-R-3 | Limited experience implementing third-party APIs. | M | - | - | M |
| Tech-R-4 | Limited experience in developing secure software. | H | - | - | H |
| Tech-R-5 | Wide scope of app makes testing very complicated. | - | M | H | - |
| Tech-R-6 | Limited experience developing advertising space. | - | H | VH | H |
| Tech-R-7 | The application architecture, implementation, or chosen technologies cannot scale to meet demand. | H | - | L | - |
| Tech-R-8 | The app is susceptible to cross-site scripting attack. | M | - | - | M |
| Tech-R-9 | The app is susceptible to a PITM attack. | H | - | - | H |
| Tech-R-10 | The backend application is susceptible to a buffer overflow attack. | H | - | - | H |
| Tech-R-11 | The database is susceptible to a SQL injection attack. | VH | - | - | H |

### Mitigation Strategy
| **ID** | **Technical Risk** | **Mitigation** |
| ------ | ------------------ | -------------- |
| Tech-R-1 | Limited experience developing mobile applications. | Choose widely used tools and technologies to help ease the process of finding help and learning new technologies. |
| Tech-R-2 | Limited experience in developing AI. | Partner with AI companies who have specialties in this area and can provide us AI services. |
| Tech-R-3 | Limited experience implementing third-party APIs. | Try to use API services from as few different sources so that the services we do use are more standardized. |
| Tech-R-4 | Limited experience in developing secure software. | Budget extra time to deal with developing and testing security. |
| Tech-R-5 | Wide scope of app makes testing very complicated. | Partner with vendors where possible to make sure the scope of our project is achievable. |
| Tech-R-6 | Limited experience developing advertising space. | Set aside time for training and study how other industries use the data they generate to target potential customers. |
| Tech-R-7 | The application architecture, implementation, or chosen technologies cannot scale to meet demand. | Build tools to generate realistic traffic and help test the limits of our application at scale. |
| Tech-R-8 | The app is susceptible to cross-site scripting attack. | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. |
| Tech-R-9 | The app is susceptible to a PITM attack. | Use public key encryption to verify identities of all parties involved. |
| Tech-R-10 | The backend application is susceptible to a buffer overflow attack. | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. |
| Tech-R-11 | The database is susceptible to a SQL injection attack. | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. |

<!-- ### Mitigation Strategy With Severity
| **ID** | **Technical Risk** | **Bus-Mkt** | **Bus-Usrs** | **Bus-Advt** | **Bus-Val** | **Mitigation** |
| ------ | ------------------ | ----------- | ------------ | ------------ | ----------- | -------------- |
| Tech-R-1 | Limited experience developing mobile applications. | M | VH | H | H | Choose widely used tools and technologies to help ease the process of finding help and learning new technologies. |
| Tech-R-2 | Limited experience in developing AI. | H | - | - | VH | Partner with AI companies who have specialties in this area and can provide us AI services. |
| Tech-R-3 | Limited experience implementing third-party APIs. | M | - | - | M | Try to use API services from as few different sources so that the services we do use are more standardized. |
| Tech-R-4 | Limited experience in developing secure software. | H | - | - | H | Budget extra time to deal with developing and testing security. |
| Tech-R-5 | Wide scope of app makes testing very complicated. | - | M | H | - | Partner with vendors where possible to make sure the scope of our project is achievable. |
| Tech-R-6 | Limited experience developing advertising space. | - | H | VH | H | Set aside time for training and study how other industries use the data they generate to target potential customers. |
| Tech-R-7 | The application architecture, implementation, or chosen technologies cannot scale to meet demand. | H | - | L | - | Build tools to generate realistic traffic and help test the limits of our application at scale. |
| Tech-R-8 | The app is susceptible to cross-site scripting attack. | M | - | - | M | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. |
| Tech-R-9 | The app is susceptible to a PITM attack. | H | - | - | H | Use public key encryption to verify identities of all parties involved. |
| Tech-R-10 | The backend application is susceptible to a buffer overflow attack. | H | - | - | H | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. |
| Tech-R-11 | The database is susceptible to a SQL injection attack. | VH | - | - | H | Sanitize all input taken from users thoroughly and build specific test cases for this attack vector. | -->

## Effort Estimation

### Normal Effort Calculation
| Screens | Complexity | Object Points | Notes|
| ------- | ---------- | ------------- | ---- |
| Scan Tree | Simple | 1 | Screen will be camera view for user to take picture(s) of a tree |
| Input Lumber | Simple | 1 | Screen will have fields for input, used in tree evaluation |
| Direct Message | Simple | 1 | Screen will display of text between users | 
| Advertisements | Simple | 1 | Screen will have field for image and text input |
| Moderation | Medium | 2 | Screen will provide an admin with tools for administrative use |
| Payment | Medium | 2 | Screen will interface with a payment provider |
| Input Pre-Cut | Simple | 1 | Screen will have fields for input, used for pre-cut lumber evaluation |
| **Total Screens Object Points** | | 9 | |
| **Reports** |  |  |  |
| Profile Info | Simple | 1 | Report will have text fields for user to see all info in application |
| Tree Collections | Simple | 1 | Report will show trees the user has scanned | 
| Market Metrics | Simple | 1 | Report will have test and graphical display for current metrics |
| **Reports Object Points** | | 3 | |
| **3GL Components** |  |  |  |
| Projected Growth | Very Hard | 20 | Future predictions of tree value | 
| Tree Evaluation | Very Hard | 20 | Estimation of tree value based off of images |
| Aesthetic Evaluation | Hard | 10 | Estimation on how aesthetic the tree is |
| Assess Risk | Hard | 10 | Assessment on volume of tree to compare with lumber sizes |
| Payment Interactions | Hard | 10 | Interactions with a payment provider|
| **Total 3GL Object Point** | | 70 | |
| **Total Object Points** |  | 82 |  |

### Effort Estimation
Assumptions
- Productivity (PROD)
  - PROD estimate is very low (4)
  - Justification: Little to no experience with technologies in the technology plan.
- No code reuse is anticipated os Adjusted Effort = Nominal Effort(NOP) = 82 object points
- Effort Estimate in person months (PM)
  - Effort(PM) = 82/4 = 20.5 PM
- Effort in Calendar Schedule
  - 4 Developers @ 6 hours per week
  - 96 hours per month on the project
  - 29.9 months - (140 hours/person month x 20.5 person month)/ 96 hours/month

## Initial Architecture
<img src="Images/csci_371_thneed_read_architectural_design fixed.png" alt="Initial Architechture" width=1000/>