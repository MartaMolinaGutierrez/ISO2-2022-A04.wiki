# MEETING #1 (01/10/2021)

A 20 minutes meeting for taking a first contact with the team and talk about our expectations with this teamwork.

**BUSINESS OF THE DAY**
 
    1. Secretary election
 
    2. Meetings 
 
       2.1. Date and Time 
 
       2.2. Tasks organization 
 
    3. Requests and questions 

***
 
**1. SECRETARY ELECTION**
 
The group has decided democratically with 6 votes in favour that, Marta Molina Gutiérrez would be the secretary. She will be in charge of creating the business of the day for every meeting and collect all the info in the wiki.
 
**2. MEETINGS**
 
_2.1. DATE AND TIME:_ 
 
We have decided to have control meetings on Fridays at 10:00 (this will be the predetermined date, but it can change depending on the availability) in order to have an overview of the status of the project and organize the tasks for the next week.  
 
_2.2. TASKS ORGANIZATION:_ 
 
We have asked people from previous years about this teamwork and we decided to take them as a reference and organize our team in subgroups in order to be able to overlap tasks. The subgroups decided are: 
 
* Elena Martín and Luis Javier Horcajada. 
 
* Marta Molina and Ismael Pérez. 
 
* Marina Prieto and Raúl Barba. 

**3. REQUESTS AND QUESTIONS**
 
Elena Martín told the group a little more information about the way of working of another group from the previous year. The notes taken are to have an organize wiki and store all the information and always worked as a team. 
 
**ATENDANTS**: Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute). 

***

# MEETING #2 (08/10/2021)
 
A meeting of 50 minutes with the aim of puting in common the requirements analysis and partial choice of use cases. We followed the next order of the day:
 
**BUSINESS OF THE DAY**
 
    1. Product Manager election
 
    2. Requirements analysis and partial choice of use cases
 
    3. Git-hub organization
 
    4. Tasks for next meeting
 
    5. Requests and questions
 
***
 
**1. PRODUCT MANAGER ELECTION**
 
The group has decided democratically that the Product Manager will be Ismael Pérez Nieves, with 6 votes in favour. He will be in charge of taking some decisions when the group have any doubts with the especification of the problem.
 
**2. REQUIREMENTS ANALYSIS AND PARTIAL CHOICE OF USE CASES**
 
During a conversation via WhatsApp, we decided that all members of the group had to read the statement and think about the possible requirements and use of cases. During the meeting, we read the statement and put in common the requirements and use of cases. They appeared two possibilities to catch the functional requirements. One was to catch big functional requirements which implied several functionalities, in order to map one FR to one Use Case. The other option was to catch smaller functional requirements, which will not imply several functionalities, and map several of them to one Use Case. We all agreed that the first option was more suitable for us, chasing simplicity. The final version of the FR is in [Functional Requirements](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23UDP-Plan#2-functional-requirements)
 
Although we decided the use of cases and the requirements, there are some pending questions for the teacher:
 
* Who is going to use the application and who are going to be the actors (we have made some assumptions for this, but we believe that the statement does not make it clear).
 
* What does it mean "record the network of contacts"? We have two interpretations, the actor in charged of this task, must record manually the network of contacts or we have to implent a kind of "Radar Covid" using Bluetooth tecnology in order to know all persons in contact with the patient.
 
* Which data is necessary to register in order to make a vaccination schedule? (Dates, ages for vaccination, sex of the patien...)
 
**3. GIT-HUB ORGANIZATION**
 
We are exploring Git-hub with the couples assigned the last meeting. With the information we have at this point, we decided:

* The wiki will be upload by Marta Molina Gutiérrez, although it will contain information from every member of the group.
 
* The tasks for each subgroup will be uploaded by just one person of the couple (to avoid duplications).

* We will create issues for the tasks that will appear along the development of the teamwork.
 
**4. TASK FOR NEXT MEETING**
 
* Couple of Marina and Raul: make the requirement diagram and the general use of cases diagram (taking into account the assumptions made by the group).
 
* Couple of Elena and Luisja: once Marina and Raul upload the diagrams, estimate the use of cases durations and project duration. Also estimat the cost.
 
* Couple of Marta and Isma: the same as Elena and Luisja but by their own, so we have two different versions for the estimations.
 
**5. REQUESTS AND QUESTIONS**
 
Neither requests nor questions in this meeting.
 
**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

***

# MEETING #3 (15/10/2021)
 
A 30 minutes meeting for taking a view on the progress of the teamwork.  
 
**BUSINESS OF THE DAY**
 
    1. Choice of the type of system and environment
 
    2. Review of the use case and requirement diagram
 
    3. Review of the project time estimate and budget
 
    4. Requests and Questions
 
***
 
**1. CHOICE OF THE TYPE OF SYSTEM AND ENVIRONMENT**
 
We have decided to use Visual Paradigm in version 16.2. We have also decided to use Java as the language of the Application. The version will be Java 8. We need to ask the teacher whether we have to implement a real client-server application. If so, we will use Spring for the development and TomCat for the deployment (UPDATE: in the lesson of 18th-Oct we were told that, although it is not needed to implement the software, we can design the problem as a client-server application, so we will simulate the use of Spring and TomCat).
 
**2. REVIEW OF THE USE CASE AND REQUIREMENT DIAGRAM**
 
From the requirements diagram we have detected that one requirement was missing, so we uploaded it. From the Use Case Diagram, we had a Generalization (the parent was the actor "Person" and the childrens were "Manager" and "Employee"). We have decided to remove the Generalization, because once the "Person" is logged, it becomes a "Manager" or an "Employee", so it cannot get logged again (UPDATE: we have to implement the diagrams taking into account that we have to implement a client-server application).
 
**3. REVIEW OF THE PROJECT TIME ESTIMATE AND BUDGET**
 
The couples of Elena Martín & Luis Javier Horcajada and Ismael Pérez & Marta Molina, brought two versions of the time and cost estimation. Both versions were pretty similars, so we mixed them. Each Funtional Requirement was mapped to a Use Case, and each Use Case is mapped to an Iteration. Marta & Ismael suggested to assign different roles for each discipline of a cycle. Elena & Luis Javier, suggested that as we all have more or less the same knowledge and availability, it would be better if we all work the same way, learning and experiencing every discipline of a cycle. After a discussion of the two different points of views, we all agreed to not assign specific roles.

The couple of Marina Prieto & Raúl Barba pointed that if the application is a server-client app, it can be possible that we will need to make one table for the client and another for the server. By the way, we need to ask the teacher whether if it necessary to make two tables (UPLOAD: in the lesson of 18th-Oct we learned about Funtional Grouping, so we will make the estimation with that strategy).
 
**4. REQUESTS AND QUESTIONS**
 
Neither requests nor questions in this meeting.
 
**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).
 
***

# MEETING #4 (30/10/2021)
 
A 50 minutes meeting for checking some aspects of the project, last version of the Use Case Diagram and time estimation and calendar. 
 
**BUSINESS OF THE DAY**
 
    1. Review of the Use Case Diagram
 
    2. Project time estimation and budget
      
       2.1. Time estimation and calendar
      
       2.2. Budget estimation
 
    3. Requests and questions
 
***
 
**1. REVIEW OF THE USE CASE DIAGRAM**

Marina and Raul made some changes to the diagrams taking into account preview considerations. The last version of it can be found here: [General use case diagram](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23UDP-Plan#5-general-use-case-diagram)
 
**2. PROJECT TIME ESTIMATION AND BUDGET**
 
_2.1. TIME ESTIMATION AND CALENDAR_
 
For this meeting, we review the time estimations made by Elena & Luisja and Marta & Ismael, they can be found here: [Time Estimation](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23UDP-Plan#6-time-estimation)

With this estimations, these two groups are required to make a calendar for the next meeting, so we can have a better overview of the project. For the calendar, it is neccessary to take into account that some parallelization are needed.
 
_2.2. BUDGET ESTIMATION_
 
The total cost of the project is: 9740€ worth. During a class, we asked the teaher about the functional requirement related to the Login, he suggested us to use an LDAP service. Elena Martín search for these kind of cost and discovered that the Google LDAP service is 2€ x user x month worth. Then we decided that the total users using the app will be 16, so, we have to add the maintenance cost which is: 348€/year. The budget of the project can be found here: [Budget](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23UDP-Plan#7-udp-budget)
 
**3. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.
 
**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #5 (09/11/2021)
 
The meeting was placed the 5th of November but it was delayed because of availability problems.

A 90 minutes meeting to close little aspects of the UDP plan and plan the versions of the project. 
 
**BUSINESS OF THE DAY**
 
    1. Calendar Review
 
    2. Definition of the branches
 
    3. Definition of the versions
 
    4. Requests and questions
 
***
 
**1. CALENDAR REVIEW**
 
The calendar was made by Elena & Luisja and Marta & Ismael. Marina & Raul agreed with the planification. The three groups will work a mean of 146 hours. For doing the calendar, we decided that some parallelization were needed. The parallelized plan, together with the task distribution and calendar can be found in the following link (scroll down to find them): [Time Estimation](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23UDP-Plan#6-time-estimation)
 
**2. DEFINITION OF THE BRANCHES*
 
* One branch for each iteration (since each iteration corresponds to one Use Case), these branches will be the development branches.
 
* One testing branch for each iteration branch. Here we will perform the testing.
 
* A main branch.
 
* A master branch.
 
* One branch for the alpha version and another one for the beta version (these will be used in the last iteration).

* One branch for documentation.
 
**3. DEFINITION OF THE VERSIONS**
 
The format of the versions are Major.Minor.Patch, the first version of the system will be the 0.0.0. The versions will change the following way:
 
*Major: it will change in each development cycle until we make the release.
 
*Minor: it will change once the implementation of an iteration is ended.
 
*Patch: it will change when bug and error fixes get done.

For the visual paradigm file, we will have one common file. The version will change each time a team upload a phase. For example: if we have uploaded UC1: Requirements, UC1: Analysis, UC2, Requirements and UC3: Requirements, we will be on version v1.4.0.

The versioning for pre-release versions will follow this format:

In order to provide semantic versioning in pre-release versions, we decided to use the following format: Major.Minor.Patch-alpha/beta. As alpha and beta versions could happen to be erroneous, we decided to introduce the possibility of incrementing the patch. Here, Raúl suggested 2 different ways:

1. Name the versions like: 1.0.1-alpha1

2. Name the versions like: 1.0.1-alpha

We al decided that it makes more sense to increment the “patch” version after error happen, and since we want to keep track of the errors that were solved, we decided to use a naming like “1.0.1-alpha”, “1.0.2-alpha” and so on (for the shake of simplicity and understandability).

**4. REQUESTS AND QUESTIONS**
 
Raúl suggested that we should do the configuration management plan. In addition, we have some doubts about the branches and versioning that we will ask to the teacher related to the versioning of the modules
 
**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).
 
***

# MEETING #6 (12/11/2021)

A 105 minutes meeting to clarify everyones tasks before starting iterating.

**BUSINESS OF THE DAY**
 
    1. CCB election
 
    2. CM Plan
 
    3. To-do for next week
 
    4. Requests and questions
 
***

**1. CCB ELECTION**

The group has decided that Raúl should performe the role of the CCB, he will be in charged of accepting or rejecting our change and pull requests.

**2. CM PLAN**

As Raúl suggested in the last meeting, we have to make at least a draft of our configuration management plan. During a conversation via WhatsApp we determined what it should contain:

* Branches definition

* Versioning of the system and the vpp files

* Transaction between branches, how we will merge

* Planification of the releases and releases versioning

* CCB election

He have already the branches, the versions of the vpp files, system and releases, and we have already done the CCB election. We had to determine transactions between branches. The group made the planning of transaction during this meeting. It can be found in: [Transaction between branches](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23Management-Configuration-Plan#3-transactions-between-branches). 

The final version of the CM plan can be found here: [CM Plan](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-0-%23Management-Configuration-Plan)

**3. TO-DO FOR NEXT WEEK**

Along with the calendar, we read together the tasks for that week and the date that the different diagrams should be submmited. Everybody agreed with their tasks, so no change in planification was needed.

**4. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #7 (19/11/2021)

A 90 minutes meeting to evaluate the progress of the week and determine the tasks for the next one.

**BUSINESS OF THE DAY**
 
    1. Overview of the week
 
    2. To-do for next week
 
    3. Requests and questions
 
***

**1. OVERVIEW OF THE WEEK**

Everybody did their commits well and the program is up to date at this point. The commits programmed for that date were confirmed to Marta via WhatsApp. This week we all agreed that we learned to trust the team. We also pointed that it was a good idea to work in pairs, to have two different points of view while working.

Raúl and Marina comented that they had a problem uploading the vpp during [UC3: Requirements](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-3#requirements) so they had to increment the version from v1.4.0 to v1.4.2, but they commented that it was not an important error and they could uploaded it on time.

We reviewed [UC5: Requirements](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-5#requirements) because Raúl suggested that to add contacts to an infected person we could do in two ways:

* Add contacts by hand (this is similar to the work of "Rastreadores" used in Spain during the pandemic).

* Add contacts simulating a "Radar Covid" app, which will imply the use of Bluetooth.

The chosen one was the first one, because our team did not have the knowledge neccessary for that task, and the timetable is very tight to invest it in learning time.

**2. TO-DO FOR NEXT WEEK**

Along with the calendar, we read together the tasks for that week and the date that the different diagrams should be submmited. Everybody agreed with their tasks, but Marta and Ismael asked the team to upload the [UC4: Analysis](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-4#analysis) on Tuesday instead of Monday because of availability issues and they all agreed. So no important change in planification is needed.

Elena asked about the implementation, because at this point we do not know a lot about Maven, and we are learning how to use it. We all determined that until we have the neccessary knowledge, we will not merge any iteration with main. However, the commits must be done on time to not provoque delays. If an iteration depends on other that has not been merged, we can merge between iterations. We hope that in iteration 3 this will not be neccesary.

**3. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #8 (26/11/2021)

A 150 minutes meeting to evaluate the progress of the week and determine the tasks for the next one.

**BUSINESS OF THE DAY**
 
    1. Overview of the week
 
    2. To-do for next week
 
    3. Requests and questions
 
***

**1. OVERVIEW OF THE WEEK**

Everybody did their commits well, but Marta and Ismael had a proble updating [UC4: Analysis](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-4#analysis) because they did not uploaded it to the correct branch, but it wasn't a big problem so the program is up to date at this point. 

During this week we also asked the teacher about testing and he said that he was planning something, so for that moment we were not doing it.

During a conversation betwee Elena and Marta, they noticed that we have missed the versioning of classes because we did not understood how it worked and we started iterating before learning, which was an error made by the team. So at this point we had two options:

* Made all the class versioning.

* Made the class versioning each week for the implementations of the week. 

We chose the second option because we were running a little out of time and the availability of the group to make a plan was low. So in order to not impair anyone and adapt to everyone's availability, we decided that it was the most suitable option for the team.

To keep a diary of the versioning of the classes, we will submit an issue for every class in each iteration, indicating the version that the class must get at the end of that iteration.

**2. TO-DO FOR NEXT WEEK**

Along with the calendar, we read together the tasks for that week and the date that the different diagrams should be submmited. Everybody agreed with their tasks, so no change in planification was needed.

We also planned the versioning for [UC1](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-1#implementation), [UC2](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-2#implementation), [UC3](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-3#design) and [UC4](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-4#implementation) (if you click on them you can find it).

**3. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

**3. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #9 (03/12/2021)

A 40 minutes meeting to evaluate the progress of the week and determine the tasks for the next one.

**BUSINESS OF THE DAY**
 
    1. Overview of the week
 
    2. To-do for next week
 
    3. Requests and questions
 
***

**1. OVERVIEW OF THE WEEK**

Everybody did their commits well, so the program is up to date at this point. Nothing special was commented.

**2. TO-DO FOR NEXT WEEK**

Along with the calendar, we read together the tasks for that week and the date that the different diagrams should be submmited. Everybody agreed with their tasks, so no change in planification was needed. Raúl and Marina asked to change [UC6: Design](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-6#design) because they did not know hoy to do it and Marta and Ismael changed [UC5: Design](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-5#requirements) with them.

We planned [UC6: Implementation](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-6#implementation)

**3. REQUESTS AND QUESTION**
 
Neither requests nor questions in this meeting.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #10 (10/12/2021)

A 100 minutes meeting to evaluate the progress of the week and determine the tasks for the next one.

**BUSINESS OF THE DAY**
 
    1. Overview of the week
 
    2. To-do for next week
 
    3. Requests and questions
 
***

**1. OVERVIEW OF THE WEEK**

Everybody did their commits well, so the program is up to date at this point. We have also merged iterations 1 to 3 with main.

During a converstation via whatsapp we commented that UC5 would be submitted after UC6, so UC6 will be version v0.5.0 and UC5 will be v0.6.0. As in the system versioning plan we had it the other way, for simplicity and because we were on time, we decided to upload it after iteration 5 merge with main.

**2. TO-DO FOR NEXT WEEK**

Along with the calendar, we read together the tasks for that week and the date that the different diagrams should be submmited. Everybody agreed with their tasks, so no change in planification was needed. For the next week every iteration must be merged with main and we will make the alpha release. The release is assign to everybody, although Marta is going to be the one in charge of upgrade the version and make the pull request. 

We planned [UC5: Implementation](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-5#implementation) and [UC7: Implementation](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/wiki/Iteration-7#implementation) 

**3. REQUESTS AND QUESTION**
 
Raúl said that we should have done the wuality characteristics, so he will be in charge of write them. The group decided to include confidentiality, functional correctness and functional completeness. We will reuse text from other projects we did in common.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).

# MEETING #11 (17/12/2021)

A 90 minutes meeting to evaluate the progress of the week and determine the tasks for the next one.

**BUSINESS OF THE DAY**
 
    1. Overview of the week
 
    2. Beta and Final release
 
    3. Requests and questions
 
***

**1. OVERVIEW OF THE WEEK**

We have all the program up to date and the alpha released was on time. We find dependency errors which were corrected on the alpha version, but after releasing it we found more dependency error which will be corrected in beta releasae this week. In commits we only had a one day delay, caused by the change between UC5 implementation and UC6 implementation, but this did not delayed our project.

**2. BETA AND FINAL RELEASE**

In beta version we will fix dependency errors detected in iteration 4 and iteration 7. During Final release we expect that we will not have to fix anything. We have to include a beta-testing branch and a commerzializable branch for these releases. 

**3. REQUEST AND QUESTIONS**

Marta asked about maintenance and the LDAP service. We all agreed that it was a mistake from Meeting #4 to determine that we will just have 16 users, so we have changed it to N.

**ATTENDANTS:** Raúl Barba Rojas, Luis Javier Horcajada Torres, Elena Martín Cantero, Marta Molina Gutiérrez, Ismael Pérez Nieves & Marina Prieto Pech. (Everyone of them has approved this Minute).