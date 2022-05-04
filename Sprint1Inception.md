# Thneed-Read - Sprint 1 Inception Model
Sprint 1 of the Thneed-Read project looks at Secure Authentication and Volume Estimation. The functionality chosen will, while providing a minimum viable product (MVP), allow us to explore application development using ReactJS, a MySQL database and Artificial Intelligence using TensorFlow. This page presents the inception model for the sprint.

---
- [Thneed-Read - Sprint 1 Inception Model](#thneed-read---sprint-1-inception-model)
    - [Requirements](#requirements)
        - [Backlog](#backlog)
        - [Use Case Model](#use-case-model)
        - [Actor Details](#actor-details)
        - [Abuse Cases](#abuse-cases)
    - [Technology Plan](#technology-plan)
    - [Risk Analysis](#risk-analysis)
    - [Architecture for Sprint 1](#architecture-for-sprint-1)
---

## Requirements
### Sprint Backlog
| **User Story** | **Description** |
| -------------- | --------------- |
| Evaluate Tree  | As a user, I would like to evaluate the value of a tree so that I can determine its monetary value for the tree. |
| **Evaluate Tree Subtask** |  |
| Volume Estimation | As a free user, I would like to be able to receive an estimate of the volume of useable wood from a scanned tree. |
| **End of Evaluate Tree Subtask** |  |
| Authenticate Securely | As a user, premium user, advertiser, or administrator I need to authenticate securely to the service so that no malicious or fraudulent actors can impersonate me or the people I do business with. |
### Use Case Model
<img src="Images/csci_371_thneed_read_sprint_1_use_case.png" alt="Sprint 1 Inception Use Case Diagram" width=768/>

### Actor Details
| **Actor** | **Description** |
| ----- | ----------- |
| Free User | The Free User is the free tier level of service. Free users will maintain access to basic functions such as tree-estimation services.|
### Abuse Cases
| **Abuse Case** | **Story** |
| -------------------- | --------- |
| AI Bloat Attack | As a treat agent I want to submit falsified data in order to bloat the AI's Knowledge base to manipulate tree evaluation reports. |
| PITM Attack | As a threat agent I want to impersonate the server to sit in the middle of a connection for a legitimate user to Thneed Read server to observe for manipulate the data flow. |
| Client Device Attack | As a threat agent I want to gain access to valid tokens or passwords through attack on the client's mobile device. |
| Input Injection Attack | As a threat agent I want to be able to inject input into the system to gain access to secured information or get the system to behave in unaccounted for ways. (Stored XSS, SQL injection, Buffer Overflow) |
| Reflected XSS Attack | As a threat agent I would I like to send URL's containing malicious code to Thneed Read users and have the Thneed Read web server reflect that malicious code back to the user so that I can execute arbitrary code on users devices. |
| Denial of Service Attack | As a threat agent I would like to shut down service provided by the Application Backend Server by either flooding the service with so much traffic that it cannot handle valid user requests or by sending it information that crashes the server. |
| Brute Force Attack | As a threat agent I have access to a variety of dictionaries that contain potentially valid credentials and I would like to use these tools in order to brute force my way into an essential services or brute force my way into a user account. |

### Abuse Cases
| **Abuse Case** | **Story** |
| -------------------- | --------- |
| AI Bloat Attack | As a treat agent I want to submit falsified data in order to bloat the AI's Knowledge base to manipulate tree evaluation reports. |
| Input Injection Attack | As a threat agent I want to be able to inject input into the system to gain access to secured information or get the system to behave in unaccounted for ways. (Stored XSS, SQL injection, Buffer Overflow) |
| Denial of Service Attack | As a threat agent I would like to shut down service provided by the Application Backend Server by either flooding the service with so much traffic that it cannot handle valid user requests or by sending it information that crashes the server. |

## Technology Plan
| **Technology** | **Experience Rating** |
| -------------- | --------------------- |
| **Phone App Technologies** |
| iOS | Tutorial |
| Android | Small Scale |
| React Native | Small Scale |
| **Application & Web Development** |
| ReactJS | Small Scale |
| **Server Technologies** |
| Node.js | Tutorial |
| MySQL | Small Scale |
| **AI Technologies** |
| TensorFlow | None |

---

## Risk Analysis
| **Risk** | **Mitigation** |
| -------- | -------------- |
| Limited experience developing mobile applications. | Research and gain experience on relevant mobile technologies (React Native, Android, and iOS). |
| Limited experience in developing AI. | Research and gain experience on TensorFlow. |
| Limited experience in developing secure software. | Budget extra time to deal with developing and testing security. |

---

## Architecture for Sprint 1
<img src="Images/csci_371_sprint_1_architecture.png" alt="Architecture for Sprint 1" width=768/>