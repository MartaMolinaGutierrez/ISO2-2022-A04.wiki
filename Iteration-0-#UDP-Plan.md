UDP Plan section explains the time estimations, the calendar and some decisions about the statement: composition of the work team, identifications of the functional requirements, mapping of the functional requirements with the use cases, mapping of the use cases with the iterations and identification of the actors of the system. Also the cost of the project is explained.

# 1. TEAM

The team is composed by 6 people with more or less the same competencies. This implies that the 6 of us will work in every part of the project, not having a specialized role in the different disciplines of a cycle. This decision was made because we all want to experience all the disciplines, and we all have more or less the same availability (This was discussed in Meeting#3).

The team will work in pairs (this was decided in Meeting#1). This is because in this way, decisions will be made by at least two different people. The couples are:

* Raúl Barba and Marina Prieto

* Elena Martín and Luis Javier

* Marta Molina and Ismael

 This means that all the commits from one person of the couple will correspond to the two people in the group.

Although there are no roles for the disciplines, we have decided to assign three different important roles to some people:

* Marta Molina Gutiérrez - Secretary (decided in Meeting#1). In charge of documentation.

* Ismael Pérez Nieves -  Product Manager (decided in Meeting#2).  In charge of taking some decisions when the group have any doubts with the especification of the problem.

* Raúl Barba Rojas - Configuration Control Board (decided in Meeting#6). In charge of accepting the pull requests.

# 2. FUNCTIONAL REQUIREMENTS

With the aim of chasing simplicity, we decided to catch big functional requirements (FR) which envolved several functionalities in order to map each of them to one use case (decided in Meeting#2). We divided them in three sections, depending on the actors that are related to the use cases mapped to these FR. The FR we have catched are:

All users:

* FR1. Login

Only the employees:

* FR2. Disease management

* FR3. Information campaign management

* FR4. Disease monitoring management

* FR5. Contact tracking management

* FR6. Vaccination management

Only the managers:

* FR7. Statistics generation

# 3. TYPE OF SYSTEM

Due to the fact that we have two different type of users that have to access and manipulate the same information, and because the environment of our application is going to be a web application, the type of system we have chosen is a client-server system, because we consider that this architecture is the most appropriate for our needs. As there are two different types of users, there will be two different clients, one for each actor’s functionality. There will also be one server (decided after the class of 18th of Oct, see Meeting#3).

# 4. USE CASES AND ITERATIONS

Each functional requirement is mapped to a use case, and each use case is mapped to an iteration (this limits the UDP potential but it advocates for simplicity). The priority is assigned according to the dependencies between the use cases. The use cases less dependent are the ones with more priority[1]. [1]1 is more priority than 2.

Priority 1:

* FR1- Login: this FR has priority 1 because it is the baseline of the program. To implement the other functionalities we need to know which type of user is logged. This FR does not depend on the other ones.

Priority 2:

* FR2 - Disease management: the information about campaigns, evolution, vaccines… everything we manage in our application depends on the diseases. This is why firstly we need to create Disease objects.

Priority 3:

* FR3 - Information campaign management.

* FR4 - Disease monitoring management.

These FR have the same priority because they depend on FR2, but they do not depend on each other.

Priority 4:

* FR5 - Contact tracking management. It has priority 4 because it depends on FR4.

* FR6 - Vaccination management. It has priority 4 because it depends on FR2 and FR4.

They both have the same priority because they do not depend on each other.
	
Priority 5:

* FR7 - Statistics generation.
	
It has priority 5 because it depends on FR2, FR3, FR4 and FR6.
	
In Table 1 can be seen the conclusions obtained:

|**FR#**|**UC**|**ITERATION**|**PRIORITY**|**DEFINITION**|
| :-: | :-: | :-: | :-: | :-: |
|**FR.1**|**UC1**|**It1**|1|Login|
|**FR.2**|**UC2**|**It2**|2|Disease management|
|**FR.3**|**UC3**|**It3**|3|Information campaign management|
|**FR.4**|**UC4**|**It4**|3|Disease monitoring management|
|**FR.5**|**UC5**|**It5**|4|Contact tracking management|
|**FR.6**|**UC6**|**It6**|4|Vaccination management|
|**FR.7**|**UC7**|**It7**|5|Statistics generation|

This was decided in Meeting#2 and Meeting #3.

We have also determined which iterations composed each phase for each cycle of UDP (decided in Meeting#6). In the inception phase we have included It0, which milestone is to define the life cycle goals. In the elaboration phase, we have included those iteration which will be the system architecture baseline. In the construction phase, we included the iterations which will build the product. And in transition phase, we included the last iteration, in charged of product delivery. In Table 2 it can be observed the conclusions obtained:

|**PHASE**|**INCEPTION**|**ELABORATION**|**CONSTRUCTION**|**TRANSITION**|
| :-: | :-: | :-: | :-: | :-: |
|**ITERATIONS INVOLVED**|It0|It1, It2|It3, It4, It5, It6, It7|It8 (last iteration)|

# 5. GENERAL USE CASE DIAGRAM

The general use case diagram was obtaing with the functional requirements and use cases caugth in Meeting #2. The diagram can be seen here:

![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/3f93246361944b88edc8b828c611a7f830082520/Iteration%200/p6.png)
![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/3f93246361944b88edc8b828c611a7f830082520/Iteration%200/p7.png)
![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/3f93246361944b88edc8b828c611a7f830082520/Iteration%200/p8.png)

# 6. TIME ESTIMATION

The effort for each discipline of an iteration was calculated by estimating the effort for each client and for the server. Then a functional grouping between the four tables was made (this tables were made for Meeting#4). Note that the effort was calculated in hours. Disciplines’ times were calculated for one pair (as we work in couples). The use of spring is also taken into account in the tables. The time was calculated based on our own experience with other projects.

*SERVER ESTIMATION*

|**Req#**|**UC**|**Definition**|**Priority**|**Reqs**|**Analysis**|**Design**|**Implementation**|**Testing**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**FR.1**|UC1|Login|1|3|7|13|25|8|
|**FR.2**|UC2|Disease management|2|3|8|15|30|9|
|**FR.3**|UC3|Information campaign management|3|2|5|9|17|4|
|**FR.4**|UC4|Disease monitoring management|3|3|7|8|20|5|
|**FR.5**|UC5|Contact tracking management|4|1|6|8|13|2|
|**FR.6**|UC6|Vaccination management|4|2|5|6|13|3|
|**FR.7**|UC7|Statistics generation|5|2|4|16|32|6|

*MANAGER ESTIMATION (client)*

|**Req#**|**UC**|**Definition**|**Priority**|**Reqs**|**Analysis**|**Design**|**Implementation**|**Testing**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**FR.1**|UC1|Login|1|1|3|5|10|4|
|**FR.2**|UC7|Statistics generation|5|2|2|4|10|4|

*EMPLOYEE ESTIMATION (client)*

|**Req#**|**UC**|**Definition**|**Priority**|**Reqs**|**Analysis**|**Design**|**Implementation**|**Testing**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**FR.1**|UC1|Login|1|1|2|3|4|2|
|**FR.2**|UC2|Disease management|2|2|5|6|10|4|
|**FR.3**|UC3|Information campaign management|3|1|3|5|10|2|
|**FR.4**|UC4|Disease monitoring management|3|2|4|6|12|3|
|**FR.5**|UC5|Contact tracking management|4|4|4|6|16|3|
|**FR.6**|UC6|Vaccination management|4|2|4|5|8|2|

*FUNCTIONAL GROUPING*

For the functional grouping we have added all the times for each phase and use case. For the implementation part, we decided to use Spring, so we estimate that it will save us like a 30% of Implementation time. So in this table, it can be appreciated that the implementation takes a lot less time.

|**Req#**|**UC**|**Definition**|**Priority**|**Reqs**|**Analysis**|**Design**|**Implementation**|**Testing**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|**FR.1**|UC1|Login|1|5|12|21|27|14|
|**FR.2**|UC2|Disease management|2|5|13|21|28|13|
|**FR.3**|UC3|Information campaign management|3|3|8|14|19|6|
|**FR.4**|UC4|Disease monitoring management|3|5|11|14|22|8|
|**FR.5**|UC5|Contact tracking management|4|5|10|14|20|5|
|**FR.6**|UC6|Vaccination management|4|4|9|11|15|5|
|**FR.7**|UC7|Statistics generation|5|4|6|20|29|10|

The total effort in hours needed is 437 hours. We made some parallelizations (this is possible because we have three couples in our team in charge of this project) The main goal is to end these iterations the December 15th. So we assume that we will expend 6 avaliable days (50 hours) for the last iteration. These means that the total length of the project is 487 hours.

For reducing internal fragmentation we have overlapped tasks as much as possible, however, we do not consider the cost and time losses  because we have other projects to work on. It can be seen in Image A the tasks distribution in hours and members. With the estimations we could obtain a releases calendar (see Image B).

*Image A*

![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/a2a7fa772f348c25484cd6eee37547e667d9a84a/Iteration%200/p1.png)
![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/a2a7fa772f348c25484cd6eee37547e667d9a84a/Iteration%200/p2.png)
![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/a2a7fa772f348c25484cd6eee37547e667d9a84a/Iteration%200/p3.png)
![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/ce7386a07d0a0765dd11f5853c04dd8a1be955be/Iteration%200/p4.png)

*Image B*

![](https://github.com/MartaMolinaGutierrez/ISO2-2022-A04/blob/25c07dc1c29979fd0a7394e67bdce776ac577fa3/Iteration%200/p5.png)

**THE FINAL RELEASE WOULD BE THE 23rd OF DECEMBER**

# 6. UDP BUDGET

For the cost we assume that each hour cost 20€ (decided in Meeting#3). So with the total of hours, the budget is 20\*487=9740€ worth. We decided to implement a LDAP service in order to make registrations and logins of the users. We assume that we will have 4 managers and 12 employees, which implies a total of 16 users accessing the application. The Google LDAP service is 2€ per user per month. So to the previous cost, we have to take into account that the maintenance cost will be 348€/year due to this service (see Meeting#4).

# 7. CONCLUSIONS

*How long will it take?*

The iteration 0 began the 1st of October and ends on the 12th of November. The total project hours, with the correspondant releases are 487 hours. We decided to begin iteration 1 on the 15th of November. It ends the 15th of December. The last iteration begins the 16th of December and ends the 23rd of December (as it is the delivery date).

*How much will it cost?*

The total budget is 9740€ for the whole project. The maintenance cost is related to the LDAP server, this cost will be 16 (users) x 2€ x 12 per year.