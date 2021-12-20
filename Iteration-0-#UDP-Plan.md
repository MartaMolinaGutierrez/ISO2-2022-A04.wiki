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

	4. USE CASES AND ITERATIONS
Each functional requirement is mapped to a use case, and each use case is mapped to an iteration (this limits the UDP potential but it advocates for simplicity). The priority is assigned according to the dependencies between the use cases. The use cases less dependent are the ones with more priority[1]. [1]1 is more priority than 2.
	- Priority 1:
		○ FR1- Login: this FR has priority 1 because it is the baseline of the program. To implement the other functionalities we need to know which type of user is logged. This FR does not depend on the other ones.
	- Priority 2:
		○ FR2 - Disease management: the information about campaigns, evolution, vaccines… everything we manage in our application depends on the diseases. This is why firstly we need to create Disease objects.
	- Priority 3:
		○ FR3 - Information campaign management.
		○ FR4 - Disease monitoring management.
	These FR have the same priority because they depend on FR2, but they do not depend on each other.
	- Priority 4:
		○ FR5 - Contact tracking management. It has priority 4 because it depends on FR4.
		○ FR6 - Vaccination management. It has priority 4 because it depends on FR2 and FR4.

	They both have the same priority because they do not depend on each other.
	
	- Priority 5:
		○ FR7 - Statistics generation.
	
	It has priority 5 because it depends on FR2, FR3, FR4 and FR6.
	
In Table 1 can be seen the conclusions obtained:

|FR|	UC|	ITERATION|	PRIORITY|	DEFINITION|

|---------------------------------------------------------|

|FR.1|	UC1|	It1|	1|	Login|

|FR.2|	UC2|	It2|	2|	Disease management|

|FR.3|	UC3|	It3|	3|	Information campaign management|

|FR.4|	UC4|	It4|	3|	Disease monitoring management|

|FR.5|	UC5|	It5|	4|	Contact tracking management|

|FR.6|	UC6|	It6|	4|	Vaccination management|

|FR.7|	UC7|	It7|	5|	Statistics generation|
