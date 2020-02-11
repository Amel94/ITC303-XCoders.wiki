Resource Allocation system
Revised Project Plan



Introduction
Resource allocation is a main part in managing any projects Resource allocation some recognizing the best available resources for the project, assigning them to company team and monitoring their workload throughout the work, and re-assigning resources if needed.
Resource allocation system project team members are
1.Amel 
2.K.L.P. Pramodya de Silva
In our process we used slack as our communication method. We had meetings in every week at the class. We discussed about the project and had plans to achieve this project goals.
In Human Resource Allocation project primary practitioners on the project use abstraction. The architect has a UML model, the analyst has a requirements model (use cases), the tester a test plan. The project plan is the equivalent tool for the project manager. It provides an abstraction or model for the project manager to work with, share with the team, and use to perform impact analysis. In the modern software development environment, it’s crucial to have a shared and dynamic vision of the project for the team to access and share. Finally, our “Human Resource Allocation system project plan performs these Qualities.
 • helps the manager plan the projects and schedule for the projects
• communicates what’s going to be delivered and when • identifies which resources should be available and when they’re required 
• helps the team know who’s doing what on the project /Assigning tasks for the Employees. •
• gives the planner some baseline to support replanning activities and Project manager management to see what went wrong when a project runs around.

“Human Resource Allocation project plan has these Characteristics.
	The plan is target based — that is, it identifies something that must be delivered on the project. If the plan is to be used as an aid to motivate the team toward a defined goal.
	  The plan enables the project manager to understand which team members are
	The plan provides many different views of the information, as required by (team members, and management)
	The plan is measurable from a time perspective as well as a project delivery perspective. Often when asked about progress by project manager employees can report how much time has been spent but can’t quantify how much of the system has been delivered. It’s important for the project manager and the entire team to know the current state of the project, which key deliverables have been completed, and which key deliverables are forthcoming.
	Planning Project with the Rational Unified Process The plan is up to date. It’s connected to the actual tasks being performed on the project and is the first place a project manager looks when assessing progress. If a project plan becomes secondary when assessing performance, it’s not being used correctly.

At the start of any software development project, Project manager require some sort of estimate of the time and budget that will be required. Estimating the size of a software project at the start is particularly difficult.\
1. Invisibility — In software development, progress isn’t visible.
 2. Complexity — Software development seems to be inherently more complex than other engineering processes. Planning Project with the Rational Unified Process.
 3. Flexibility — Software is inherently easy to change. This is often cited as one of its biggest benefits
Project Practices and Measurements
There are some technical practices used in the project. 
Such as Scrum, Lean (LN), Crystal, DSDM, Adaptive software development and Agile unified process. That process is the main agile technical practice we used throughout this project. Agile unified process is an iterative and incremental process consisting of four subprocesses or workflows. The components have been modified number of times to create number of variations. The unified process contains the rational unified process (RUP) and open unified process (Open UP). In our project Unified process is the main technical practise which we used.
Technical practices such as Iterative development is a way of breaking down large project into smaller parts and complete it. By Iterative development software will be quicker and early during the software life cycle. Also, it’s more flexible.
Continuous Integration is a development practise and it requires developers to integrate code into shared repository several times. This method verified each method by automated build. And it allows team to detect problems early. Independent testing is an inferential statistical test that determines whether there is a statistically significant difference between the means in two unrelated groups.
How we Track the process of the project are
First, we create Deadlines for each task so that we can track the progress of each task. 
In our project there are only two members. So, in our meeting we create project outline for track the project progress.
Checked regularly: we checked the project progress regularly, our communication mechanism slacked helped us in this process to track the progress.
Established goals and milestones Setting up tailored goals and milestones with each member of the team also goes a long way toward team satisfaction. It’s important to stress each team member’s role and how it will contribute to the success of the team. Keeping the big picture in mind is always important, even while implementing smaller goals and points of progress.
System Overview
ER Diagram Breakdowns	
An Initial breakdown of the ER diagram is allocating Employees for the project.
Project manager Allocate Employees.

 
Employee Manages project

 


Project manager Assign tasks for the employee 

Department Has HR


 

HR department manage the employees they create the payrolls for the employees which attend for the project.
 
Payroll of the employees depend on the attendance of the employees for the project.

 
Full ER Diagram

 


DESCRIPTIVE USECASE
Title	Descriptive title for the use case of the project “resource allocation system.” 
Actors	Primary Actors (Secondary Actors)
Normal Flow	Project manager and employee’s login to the system.
After creation of a project resources employees are selected for the project and assigned to it.
Project manager Assign tasks of the project for the employees 
The project can also be cancelled by the manager.
Project Manager can login to the system and view the status of the projects sponsored by them
Project managers can update the project status based on project planning, implementation.
Employees can view the projects assigned to them, tasks under the projects.
Once tasks are assigned the resources can enter the estimated time for the task
Once task is completed project manager can check the errors and progress of the work done by employees.
HR department manage the employees.
Employees Payroll is done by HR Department.
Employees Payroll is depending on the attendance of the employees. 
An Alternate Flows	If the project proceedings are not successful, then the project manager can cancel the project

Sub flows	Obtain project information from the employees 
Pre- conditions	
Post-conditions	Project manager can check the progress of the project
	


Use Case Diagram Description
This use case describes the process involved in allocating resources to a project. It covers operations like creating a project, selecting and allocating resources to a project, updating project status and cancelling a project. The project manager performs all these operations. It also covers operations like viewing projects assigned to a resource, tasks covered under a project, entering actual and estimated time to complete a project. Also, business sponsors can view the status of the sponsored projects.

Actors
Employees, Project Managers, Manager
Pre-Conditions
The manager should initiate a request with the system to trigger the resource allocation process and resources should be available.

Normal Flow
1.	Project manager and employee’s login to the system.
2.	After creation of a project resources employees are selected for the project and assigned to it.
3.	Project manager Assign tasks of the project for the employees 
4.	The project can also be cancelled by the manager.
5.	Project Manager can login to the system and view the status of the projects sponsored by them
6.	Project managers can update the project status based on project planning, implementation.
7.	Employees can view the projects assigned to them, tasks under the projects.
8.	Once tasks are assigned the resources can enter the estimated time for the task
9.	Once task is completed project manager can check the errors and progress of the work done by employees.
10.	HR department manage the employees.
11.	Employees Payroll is done by HR Department.
12.	Employees Payroll is depending on the attendance of the employees. 


Actor	System
Project manager	Manages the employees
The use case ends.

Alternate Flows
If the project proceedings are not successful, then the project manager can cancel the project
Actor	System
Project manager	Manages the project

Sub flows
Obtain workers information.

Key Scenarios
 Key scenarios can be defined as any scenario that meets one of the following requirements Architecturally significant use case. Intersection of quality attributes with functionality. In this scenario key scenario is quality of the project.


Post-conditions
       Project manager check the progress and errors of each tasks done by an employee.


Special Requirements
Special requirements include these factors such as
	Legal and regulatory requirements
	Quality attributes of a system
             Ex: - usability, reliability, performance, and supportability
	operating systems and environments
operating systems and environments

Use case diagram Breakdowns

Project Manager Manage project
 

Project manager manage Employees
 

Employees Create Project
 




HR department manage the employees they create the payrolls for the employees which attend for the project.


 


Payroll of the employees depend on the attendance of the employees for the project.

 



 

 
Functional Requirements

1.	FR01: Provide a web interface that allows managers to view project and resource.
	FR01.1: Resource Utilize overview
	FR01.2: Project overview
	FR01.3: personnel Overview

2.FR02: Provide a web interface to allow Managers to modify personnel and project information
	FR02.1: Add new personnel to the project
	FR02.2: Edit project attributes
	FR02.3: Update project progress

3.FR03: Provide printable reports
	FR03.1: Resource Availability reports.
	FR03.2: Client programmed / project report

FR04: Interface with database to retrieve personnel information 
Non-Functional Requirements
•	NFR01: RAS Must be able to be accessed from any location with internet access.
•	NFR02: RAS must be able to scale as zirous grown in size.
•	NFR03: RAS must be an easier to use than the current spreadsheet solution
•	NRF04: RAS must be able to handle multiple concurrent users’ employees using the system.
•	NFR05: The web interface must be responsive to user input.
•	NFR06: RAS must be developed in a manner that makes it easy to maintain and improve the future.

CCRD use case Definition 

A “Use Case describes the interaction (triggered by an external actor in order to achieve a goal) between a system and its environment. A Use Case defines a goal-oriented set of interactions between external actors and the system under consideration. The term actor is used to describe the person or system that has a goal against the system under discussion. A primary actor triggers the 12 system behaviour in order to achieve a certain goal. A secondary actor interacts with the system but does not trigger the Use Case” CCRD Use case includes following characteristics..

C-Critical
C-Core
R-Risky
D- Difficult

Critical in the Use case Visualize the Critical things in the software development project.
Ex: - Project manager controls the projects and the employees. Core Functionalities of a system and Visualize the interaction of various things called as actors of the use case. 

CCRD  USECASE
Title	CCRD use case for the use case of the project “resource allocation system.” 
	Primary Actors (Secondary Actors)
Critical and Core	Project manager and employee’s login to the system.
After creation of a project resources employees are selected for the project and assigned to it.
Project manager Assign tasks of the project for the employees 
The project can also be cancelled by the manager.
Project Manager can login to the system and view the status of the projects sponsored by them
Project managers can update the project status based on project planning, implementation.
Employees can view the projects assigned to them, tasks under the projects.
Once tasks are assigned the resources can enter the estimated time for the task
Once task is completed project manager can check the errors and progress of the work done by employees.
HR department manage the employees.
Employees Payroll is done by HR Department.
Employees Payroll is depending on the attendance of the employees. 
Risk	If the project proceedings are not successful, then the project manager can cancel the project

	Obtain project information from the employees 
	
Difficult 	Project manager can check the progress of the project
	

Test Plan

Alpha Testing: - Alpha Testing is  type of software testing performed to identify bugs before releasing the product to real users or the public. It is a type of Acceptance testing. it is done early on, near the end of the development of the software, and before Beta Testing. The main objective of alpha testing is to refine the project by finding (and fixing) the bugs that were not discovered through previous tests.
 alpha testing takes place in the test lab environment on a separate system. In this technique, project manager teams up with the developer to define specific goals for alpha testing, and to integrate the results into evolving project plans.
Methods of processing the Alpha testing
•	Review the design specification and functional requirements
•	Develop comprehensive test cases and test plan
•	Execute test plan
•	Log defects
•	Retest once the issues have been fixed
Advantageous of Alpha Testing is to Better insight about the software's reliability at its early stages and Free up your team for other projects.


Unit Testing of the Project 
Unit Testing process of the “project is a level of software testing where individual units/ components of a software are tested”. Because unit testing is primarily focussed on the implementation, and requires an understanding of the design intent, it is much more efficiently done by the designers rather than by independent testers.
“Experience has shown that unit-level testing (and reviewing) is very cost effective. It provides a much greater reliability improvement for resources expended than system level testing. It tends to reveal bugs which are otherwise insidious and are often catastrophic, like the strange system crashes that occur in the field when something unusual happens”.
The test “strategy should identify the totality of testing which will be applied to the system − what types of testing will be performed, and how they will contribute to the overall quality and reliability of the product. A good test strategy will clearly scope each class of test and assign responsibility for it. Typically, an organisation will have some standard conventions to follow, but each project must identify aspects of the system which are critical or problematical, and clearly identify the how these will be tested and by whom. Ultimately the Project Plan (or some form of Master Test Plan) for each project will define what needs to be covered by unit testing on that project. This type of information works well presented” in a checklist.

“unit testing is primarily focussed on the implementation, and requires an understanding of the design intent, it is much more efficiently done by the designers rather than by independent testers”.

Unified Process
Unified in the RESOURCE ALLOCATION SYSTEM PROCESS project has these two primary aspects that are important to the project plan
 Unified process Resource allocation system project is iterative.
Resource Allocation system Project progress is measured against clear milestones. 
Iterative Development of our project was done, iterative. The Unified Process is an incremental process whereby the overall project is broken down into phases and iterations. The iterations are risk driven, that is, oriented toward mitigating risks and each one should deliver executable software that’s demonstrable and testable against the project’s requirements and use cases. The project manager uses iteration plans to manage the project in the system of resource Allocation. 
Generally, work that falls outside of an iteration plan shouldn’t be undertaken. An iteration plan
• provides a detailed description of the upcoming phase of work, 
• defines the worker roles involved, necessary activities, and artefacts to be delivered in that iteration, 
• outlines a very clear set of measurement criteria by which progress can be assessed during the iteration and success can be measured at the end, 
• defines specific start/end dates and delivery dates of the tasks which assign for the employees. 
Clear Milestones The RUP identifies four phases for development in the Resource Allocation system project. Each phase focuses the project team on a aspect of the project and has associated with it a number of milestones. These milestones help the project manager assess project progress and ensure that the project will deliver required features and will have quality built in. The phases and what they focus on are as follows:
 1. Inception — The focus of this phase is understanding the scope of the project. 

2. Elaboration — The architecture as well as the requirements of the projects being built must be understood by the end of this phase.
 3. Construction — The projects must be construct by employees, the tasks assign by the project manager to the employees.
4. Transition — Each task must be rolled out to project manager during this phase. 
The Inception phase is “where you define the project scope and define the business case for the system. The initial use cases for your software are identified. Use cases are the industry standard technique for defining the functional requirements for systems, providing significant productivity improvements over traditional requirement documents because they focus on what adds value to users as opposed to product features. Basic project management documents are started during the Inception phase, including the initial risk assessment, the estimate, and the project schedule. As you would expect, key tasks during this phase include business modelling and requirements engineering, as well as the initial definition of your environment including tool selection and process tailoring”. 
The Elaboration phase “focuses on detailed analysis of the problem domain and the definition of an architectural foundation for your project. Because use cases aren’t enough for defining all requirements a deliverable called a Supplementary Specification is defined which describes all non-functional requirements for your system. A detailed project plan for the Construction Phase is also developed during this phase based on the initial management documents started in the Inception phase”. 
The Construction phase “often the heart of software projects (typically to their detriment) is where the detailed design for your application is developed as well as the corresponding source code. I say that projects focus on this phase to their detriment because organizations often do not invest enough resources in the previous two phases and therefore lack the foundation from which to successfully develop software that meets the needs of their users. The goal of this phase is to produce the software and supporting documentation to be transitioned to your user base”. The Transition phase is to “deliver the system to your user community. There is often a beta release of the software to your users, typically called a pilot release within most businesses, in which a small group of users work with the system before it is released to the general community. Major defects are identified and potentially acted on during this phase”. 
Finally, an assessment is made regarding the success of your efforts to determine whether another development cycle/increment is needed to further enhance the system.
In the context of iterative development, the milestones for a phase provide a focus for the iterations. Each iteration moves the project through certain milestones. For example, an iteration within the inception phase would be structured around the need to understand the scope of the project; the iteration would provide the management framework for the team to explore the system boundary, implications of a possible solution, and the size of that solution. The number of iterations would depend on how difficult it might be to define the scope of the project. If the scope were very hard to understand or could be grouped into easily defined pieces, more than one iteration might be needed. If, as is normally the case, it would take one clear piece of work to understand the scope, one iteration would be appropriate. The milestones defined in the RUP are of necessity quite general the project manager will need to refine the milestones, so they focus the team on the needs of the project in its particular organizational context. In addition, because the aim of an iteration is to mitigate risk, during an iteration the team will be resolving issues that apply not only to the focus of the phase but also to other disciplines, such as architecture, testing, change management, or construction. The manager combines the iterative, risk-oriented approach with the refined milestones to determine the structure of the project plan. This is The plan of our Resource Allocation system According to unified process.
Subject	Phase	Iteration	Dates	Primary objectives (risks and use case scenarios)
ITC303 – Software Development Project 1	Inception Phase	I-1	11/03 – 12/03	Establish Vision
Establish Initial Use Case Model
Complete Preliminary Non-functional Requirement Analysis
Identify/Document Candidate Architectures
Establish Version Control
		I-2	28/03 – 10/04	Establish Risk List
Complete Full Description for Critical Core Risky Difficult (CCRD)Use Case 
Implement Technical Competency Demonstrator
Create Test Plan
Establish Initial Project Plan
Deliver Life Cycle Objectives Milestone (LCOM)
Complete Inception Phase Project Assessment
	Elaboration Phase	E-1	11/04 – 24/04
(Session Break)	Mitigate Highest Priority Risk(s)
Implement Highest Priority Architectural Element(s) to Support CCRD Use Case
Complete Development Testing for Highest Priority Architectural Element(s)
		E-2	25/4 – 8/05	Mitigate 2nd Highest Priority Risk(s)
Implement 2nd Highest Priority Architectural Element(s) to Support CCRD Use Case
Complete Development and Integration Testing for 2nd Highest Priority Architectural Element(s)
		E-3	9/05 – 22/05	Mitigate 3rd Highest Priority Risk(s)
Implement 3rd Highest Priority Architectural Element(s) to Support CCRD Use Case
Complete Development and Integration Testing for 3rd Highest Priority Architectural Element(s)
Deploy Executable Architecture in Trial Environment
Complete Internal User Acceptance Testing for CCRD Use Case in Trial Environment
		E-4	23/05 – 3/06	Contingency
Deliver Life Cycle Architecture Milestone (LCAM)
Complete Elaboration Phase Project Assessment
Mid-year Semester Break
 
Mid-year Semester Break
ITC309 – Software Development Project 2	Construction Phase	C-1	11/07 – 24/07	Implement 2nd Highest Priority Use Case(s)
Complete Development and Integration Testing for 2nd Highest Priority Use Case(s)
Complete Internal User Acceptance Testing for 2nd Highest Priority Use Case(s)
		C-2	25/07 – 7/08	Implement 3rd Highest Priority Use Case(s)
Complete Development and Integration Testing for 3rd Highest Priority Use Case(s)
Complete Internal User Acceptance Testing for 3rd Highest Priority Use Case(s)
		C-3	8/0 – 21/08	Implement 4th Highest Priority Use Case(s)
Complete Development and Integration Testing for 4th Highest Priority Use Case(s)
Complete Internal User Acceptance Testing for 4th Highest Priority Use Case(s)
		C-4 	22/08 – 4/09
(Session Break)	Contingency
Deliver Initial Operation Capability Milestone (IOCM)
Complete Construction Phase Project Assessment
	Transition Phase	T-1	5/09 – 18/09	Deploy Application in Trial Environment
Complete 1st Round External User Acceptance Testing
Resolve Any Identified Issues
		T-2	19/09 – 2/10	Complete 2nd Round External User Acceptance Testing
Resolve Any Identified Issues
		T-3	3/10 – 14/10	Contingency
Deliver Product Release Milestone (PRM)
Complete Final Project Assessment



Revised Risk List
Software project risk management in the project Resource Allocation System is crucial part for the software development project. It is used for project planning and control purposes during the project execution. Risk management will help reduce project failure. To manage software project risks, the first step is to identify a list of risks for checklist. To deliver good software risks must be reduced.
•	Lack of top management commitment to the project 
•	Lack of adequate user involvement
•	Failure to gain user commitment 
•	Lack of cooperation from users 
•	Changing scope / objectives 
•	Misunderstanding of the requirements 
•	Lack of frozen requirements 
•	Lack of effective project management skill 
•	No planning or inadequate planning
•	Artificial deadlines 
•	Lack of "people skill" in project leadership 
•	Development of wrong software functions 
•	Continuous requirement changes
•	Lack of required knowledge or skill 
•	Changes to membership on the project team
•	Organizational instability 
•	Insufficient resources 
•	Lack of an effective project management methodology
•	Lack of budget
•	Lack of time

Identifying and assessing project risks is an essential start-up task. The resulting artefacts will serve as the basis for risk mitigation and the development of iterations in the forthcoming elaboration and construction phases. 
 Identify potential risks that would decrease the likelihood that the development team will be able to deliver the project with the right features, the specified level of quality, on time and within budget. 
Analyse and prioritize the risks by estimating the impact of each and the likelihood of its occurrence to determine the risk exposure for each risk. 
Identify risk avoidance strategies to reorganize the project so that you can reduce or eliminate risks. 4. Identify risk mitigation strategies.
  Identify risk contingency strategies. 
Revisit risks frequently within iterations and subsequent phases.
