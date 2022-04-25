# Thneed-Read - Sprint 1 Elaboration Model 
Sprint 1 of the Thneed-Read project looks at Secure Authentication and Volume Estimation. The functionality chosen will, while providing a minimum viable product (MVP), allow us to explore application development using ReactJS, a MySQL database and Artificial Intelligence using TensorFlow. This page presents the elaboration model for the sprint.

---
- [Thneed-Read - Sprint 1 Elaboration Model](#thneed-read---sprint-1-elaboration-model)
    - [Requirements](#requirements)
        - [Backlog](#backlog)
        - [Use Case Model](#use-case-model)
        - [Actor Details](#actor-details)
    - [Requirements Analysis](#requirements-analysis)
        - [Evaluate Tree and Volume Estimation Stories](#evaluate-tree-and-volume-estimation-stories)
            - [Object Analysis (Volume Estimation)](#object-analysis-volume-estimate)
        - [Authenticate Securely](#authenticate-securely)
            - [Object Analysis (Authenticate Securely)](#object-analysis-authenticate-securely)
    - [Design](#design)
        - [Elaboration Class Diagram](#elaboration-class-diagram)
        - [Elaboration Architecture](#elaboration-architecture)
    - [Sprint 1 Acceptance Plan](#sprint-1-acceptance-plan)
        - [Functionality Tested](#functionality-tested)
        - [Testing Methodology](#testing-methodology)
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

---

## Requirements Analysis

### Evaluate Tree and Volume Estimation Stories
#### Object Analysis (Volume Estimate)
<img src="Images/volumecommunicationdiagram_final.jpg" alt="Volume Estimation Communication Diagram" width=768>

### Authenticate Securely
#### Object Analysis (Authenticate Securely)
<img src="Images/authcommunicationdiagram_final.jpg" alt="Authenticate Securely Communication Diagram" width=768>

---

## Design
### Elaboration Class Diagram
<img src="Images/elaboration_class_diagram.jpeg" alt="Elaboration Class Diagram" width=768/>

### Elaboration Architecture
<img src="Images/csci_371_thneed_read_elaboration_architecture.png" alt="Elaboration Architecture Diagram" width=768/>

--- 

## Sprint 1 Acceptance Plan

### Functionality Tested

*Log in securely and scan a tree*

After the completion of Sprint 1 the following functionality of Log in securely and scan a tree will be implemented:

* A user will be able to log in securely
* Once logged in open camera application.
* Scan a tree.
* Add tree to tree collection.
* After scan give estimated volume of the useable wood from the tree.

### Testing Methodology
An alpha test will be conducted by the developers to verify that each of the functionalities listed are implemented. A test user will be added to the application to test logging in securely. For the tree scan test a single tree, with a known volume estimation will be used.