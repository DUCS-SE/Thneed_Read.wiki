# Thneed_Read - System Inception Model
The System Inception Model provides a high level view of the Thneed_Read System. 
The Model encompasses the initial requirements model, risk analysis, technology plan, security assessment, and architecture for the system. 

- [Thneed_Read - System Inception Model](#thneed_read---system-inception-model)
  - [Requirements Model](#requirements-model)
    - [Product Users](#product-users)
    - [Backlog](#backlog)
    - [Use Case Diagram](#use-case-diagram)
  - [Technology Plan](#technology-plan)
  - [Risk Analysis](#risk-analysis)
  - [Effort Estimation](#effort-estimation)
    - [Normal Effort Calculation](#normal-effort-calculation)
    - [Effort Estimation](#effort-estimation-1)
  - [Initial Architecture](#initial-architecture) 

## Requirements Model
### Product Users
| User | Description |
| ---- | ----------- |
| Free User | The Free User is the free tier level of service. Users will maintain access to basic functions such as tree-estimation services.|
| Premium User |  The Premium User is a paid tier of service. It inherits all the functionality of the Free User and extends it to contain additional features. For example, this additional functionality includes the ability to manage collections of trees and to access up to date market information.
| Advertiser |  An Advertiser is a user of the system who wants to advertise tree services to Users and Premium Users. However, the Advertiser does not get the role Free User in the system or inherit their use-cases. For a fee they are given access to tools to advertise with more granular specificity and help them identify potential clients amongst the Thneed-Read Free Users and Premium Users.
| Administrator |  An Administrator of the system is a permissioned user who moderates and assists Free Users, Premium Users, and Advertisers in the successful operation of the system.|

### Backlog
| Label | User Story |
| ----- | ---------- |
| Evaluate Tree | As a free user, I would like to evaluate the value from a tree so that I can determine the monetary value for the tree |
| Input Lumber | As a free user, I would like to input the sizes and cuts of lumber so that I can use the raw materials from a scanned tree. |
| Unit Conversion | As a free user, I need a way to convert the units of measurement in the app so that I can see the amount of raw materials using metric or imperial units. |
| Market Metrics | As a premium user, I need a view of the current market so I can know when the best time to sell will be. |
| Analytics | As an administrator, I need a way to see statistics for how our app is being using so I can keep people using our app. |
| Advertisments | As an advertiser, I need a way to upload an advertisment so that I can promote my business inside of the app. |
| Store Scans | As a free user, I need a way to store trees that I have scanned so that I don't need to scan a tree every time I would like to view the details on that tree. Normal users can store a limited number of trees, while premium users can store an umlimited number of trees at a time. |
| Mark Chopped Trees | As a free user, I need a way to mark a tree as chopped down so that I can differentiate between trees that alive and those that have been fully utilized. |
| Personal Statistics | As a free user, I need a way to see personal statistics so that I can know at a glance how much raw materials I have produced. |
| Pre-cut | As a free user, I want to be able to input data on wood I already have and get an estimate on how much its worth. |
| Aesthetic Evaluation | As a free user, I want to be able to evaluate the aesthetic qualities of a tree so that I can more accurately evaluate the value of a tree. |
| Tree Collection | As a premium user I want to be able to manage my collection of current and former trees.|
| Projected Growth | As a premium user I want to be able to project future growth and estimate the future value of trees in my collection to help me determine the correct time to harvest. |
| Offer Tree Service | As an advertiser I want to be able to offer my services to users and premium users so that I can find new clients. |
| Assess Risk | As a premium user I want to be able to asses the risk of the tree not containing the projected cuts of lumber or value so that I can better assess the potential downside of harvesting a tree. |
| Moderate Advertisement | As an administrator I need to be able to moderate advertisements so that I can protect users from fraud or inappropriate material. |
| Target Advertisement | As an advertiser I need to be able to target my advertisement to users or premium users as well a types, location, and sizes of jobs so that I can find the clients that suit my business best. |
| Resetting Account | As an administrator I need to be able to assist clients, premium clients and advertisers in resetting their accounts so that we can assist them in account recovery so that they can have the best experience possible. |
| Authenticate Securely | As a free user, premium user advertiser, or administrator I need to authenticate securely to the service so that no malicious or fraudulent actors can impersonate me or the people I do business with. |
| Profile Information | As a free user, premium user, advertiser, or administrator I need to be able to store profile information so that my interactions with other participants of the service is made easier and more concise. |
| Direct Message | As a free user, premium user, advertiser, or administrator I need to be able to direct message other users to be able to interact or do business with them privately. |
| Pay for Services | As a premium user or advertiser I need to be able to pay for my service from the app so that it is as painless as possible. |

### Use Case Diagram
The following diagram provides a graphical depiction of the Thneed-Read App requirement model. Functional requirements are represented using a white background and non-functional requirements are represented using a yellow background.

<img src="Images/csci_371_thneed_read_use_case_diagram_UPDATED.png" alt="Use Case Diagram" width=512/>
<!-- ![Use Case Diagram](Images/csci_371_thneed_read_use_case_diagram.png "Use Case Diagram") -->

## Technology Plan
| Technology | Experience Rating |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |
| ---------- | ----------------- |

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

## Risk Analysis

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