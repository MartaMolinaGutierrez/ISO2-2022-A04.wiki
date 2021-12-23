Iteration 4 corresponds to UC4 and FR4. They have beed described as "Disease Monitoring Management" (it can also be seen as "Manage pandemic" because of an error in documentation), which means that the system must be able to keep in track the state of people with respect of a disease.

## REQUIREMENTS

Done by Marta and Ismael (16th November)

The employee will be the user in charge of the monitoring management of diseases. The system must store information with respect to different infectious diseases. The employee must be able to: 

* Insert a Person into the system 
	
* Modify a Person state 
	
The information of the people that must be recorded is the following one: 

    Person(Name, ID, Mobile Phone (can be None), State of the person with respect to a disease. It can be{ 
	
    * Sick. If True, we need to know if: 
		
     - needs quarantine 
			
     - care level (ex. isolation, non isolation)
			 
    * Healthy
		
    * Healthy in quarantine
		
    * Sick in quarantine. If True, we need to know:
	
     - quarantine length })

> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.5.0
>  
> Aproved in Meeting #7.

## ANALYSIS

Done by Marta and Ismael (23rd November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_ManagePandemic_controller and server_ManagePandemic_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: ManagePandemic, which will involve the persistence.

Problems detected: Marta and Ismael did the commit wrong, he uploaded it into main by mistake, but he noticed it when it happened and the error did not has any consequence.

Visual paradigm version: v1.11.0

Aproved in Meeting #8.

## DESIGN

Done by Rául and Marina (29th November)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
    * In presentation we can find the interface.
		
    *  In domain we can find the class Patient_ Emp which is the parent of SichQuarantine_Emp, Sick_Emp and Healty_Emp, classes for the client. and Employee_Patient_Controller class, a class to get, insert and update information about the state of patients.
	
* We have two package for the server system, the server_domain and the server_persistence.

    * In server domain we can find the class Patient which is the parent of SichQuarantine, Sick and Healty, classes for the client. and Server_Patient_Controller class, a class to get, insert and update information about the state of patients.
	
    * In persistence we can find the class Sick_repository, Sick_Q_repository, Healthy_Q_repository and Patient_repository.

> Problems detected: no problems were detected during this phase.
>
> Visual paradigm version: v1.17.0
>
> Aproved in Meeting #9.

## IMPLEMENTATION

Done by Marta and Ismael (2nd December)

Although we had to pull from main, as we decided in Meeting #7 not to merge any iteration with main until we uderstand Maven, we pull from iteration 3. Once all of them were merged into main, we pull from main.

Class versioning (decided in Meeting #8):

    UC4 - SERVER PERSISTENCE - Patient repository (v0.1.0)

    UC4 - SERVER DOMAIN - Patient (v0.1.0)
    
    UC4 - SERVER DOMAIN - Sick (v0.1.0)

    UC4 - SERVER DOMAIN - Sick_Quarantine (v0.1.0)

    UC4 - SERVER DOMAIN - Healthy_Quarantine (v0.1.0)

    UC4 - SERVER DOMAIN - Patient_Controller (v0.4.0)

     * Class Patient_Controller: basic functionalities (v0.1.0)
 
     * Class Patient_Controller: getPersistentPatients() (v0.2.0)
 
     * Class Patient_Controller: addPatient() (v0.3.0)
 
     * Class Patient_Controller: updatePatient() (v0.4.0)

    UC4 - EMPLOYEE DOMAIN - Patient_Emp (v0.1.0)

    UC4 - EMPLOYEE DOMAIN - Sick_Quarantine_Emp (v0.1.0)

    UC4 - EMPLOYEE DOMAIN - Sick_Emp (v0.1.0)

    UC4 - EMPLOYEE DOMAIN - HealthyQ_Emp (v.1.0)

    UC4 - EMPLOYEE DOMAIN - Employee_Patient_Controller (v0.4.0)

     * Basic fucntions (v0.1.0)
     * getPatientList (v0.2.0)
     * insertPatient (v0.3.0)
     * updatePatient (v0.4.0)

    UC4 - EMPLOYEE UI - EmployeeUI

The pull request was made the 13th of December.

> Problems detected: no problems were detected during this phase. The implementation was on time although the pull request to main was later, this allowed us to continuo without delays.
>
> Visual paradigm version: v1.17.0
>
> Aproved in Meeting #9.

## TESTING

Not done