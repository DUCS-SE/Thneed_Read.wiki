# Thneed-Read - Sprint 1 Construction Model 
Sprint 1 of the Thneed-Read project looks at Secure Authentication and Volume Estimation. The functionality chosen will, while providing a minimum viable product (MVP), allow us to explore application development using ReactJS, a MySQL database and Artificial Intelligence using TensorFlow. This page presents the construction model for the sprint.

---
- [Thneed-Read - Sprint 1 Construction Model](#thneed-read---sprint-1-construction-model)
    - [Requirements](#requirements)
        - [Backlog](#backlog)
        - [Use Case Model](#use-case-model)
        - [Actor Details](#actor-details)
        - [Login and Evaluate Tree Construction Scenario](#login-and-evaluate-tree-construction-scenario)
    - 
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

### Authenticate Securely Construction Scenario
<img src="Images/csci_371_authenticate_user_construction_scenario.png" alt="Authenticate Securely Construction Scenario" width=1024/>

### Evaluate Tree Construction Scenario
<img src="Images/csci_371_volume_estimate_construction_scenario.png" alt="Volume Estimate Construction Scenario" width=2048/>

---
## Design
### Class Design (Static Structural Design)
<img src="Images/consruction_class_design.jpg" alt="Class Design Diagram" width=2048/>

### User Interface Design
Login Page

<img src="Images/loginUI.png" alt="Login page UI" width=512/>

Scan Tree Page

<img src="Images/scanUI.png" alt="Scan Page UI" width=512/>

Results View Page

<img src="Images/resultUI.png" alt="Results Page UI" width=512/>

### Data Design
The data for the volume estimation subtask of the tree evaluation task as well as the user login information stored on a MySQL Server.

<img src ="Images/sp1model.png" alt="Data Design" width=512/>

### Component and Deployment Design (Decomposition)

<img src ="Images/decomp.jpg" alt="Data Design" width=768/>
