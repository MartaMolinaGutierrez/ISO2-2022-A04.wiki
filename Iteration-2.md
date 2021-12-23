Iteration 2 corresponds to UC2 and FR2. They have beed described as "Disease Management", which means that the system must be able to manage all the information related to a disease.

## REQUIREMENTS

Done by Marta and Ismael (16th November)

The employee will be the user in charge of the management of information of the infectious diseases registered by SESCAM. 

The employee must be able to: 

* Insert a new disease 
	
* Modify information of a disease 
	
The information of the diseases that must be recorded is the following one: 

    Disease(Name, Possible symptoms, Seasonality, Possible medicines approved, Possibility of confinement, Possible vaccinations (can be NULL), Possible vaccinations campaign (can be NULL))

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.3.0
>
> Aproved in Meeting #7.

## ANALYSIS

Done by Rául and Marina (18th November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_disease_controller and server_disease_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: Disease, which will involve the persistence.

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.6.0
>
> Aproved in Meeting #7.

## DESIGN

Done by Rául and Marina (23rd November)

For the design phase we decided to make a class diagram. 

* We have divided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
    *  In presentation we can find the interface.
		
    *  In domain we can find the class Disease_Emp, Disease object for the client, and Employee_Disease_Controller, a class to get, insert and update diseases.
	
* We have two package for the server system, the server_domain and the server_persistence.

    * In server domain we can find the class Disease, Disease object for the server, and server_Disease_Controller, a class to get, insert and update diseases.
	
In persistence we can find the class Disease_repository.

> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.12.0
>  
> Aproved in Meeting #8.

## IMPLEMENTATION

Done by Elena and Luis Javier (30th November)

Although we had to pull from main, as we decided in Meeting #7 not to merge any iteration with main until we uderstand Maven, we pull from iteration 1. Once we had iteration 1 in main, we pull from it.

Class versioning (decided in Meeting #8):

    UC2 - Implementation of Disease_repository (v0.1.0)
    UC2 - Implementation of Disease_controller (v0.4.0)
     * Basic functionalities (v0.1.0)
     * Function getPersistentDiseases() (v0.2.0)
 
    * Function addDisease(Disease disease) (v0.3.0)
 
    * Function updateDisease(Disease disease) (v0.4.0)

    UC2 - Implementation of Disease (v0.1.0)

    UC2 - Implementation of Employee_UI (v0.1.0)

    UC2 - Implementation of Employee_Disease_Controller (v0.4.0)
    
     * Basic Functionalities (v0.1.0) 

     * Function getDiseaseList (v0.2.0)
 
     * Function insertDisease (v0.3.0)

     * Function updateDisease (v0.4.0) 

    UC2 - Implementation of Disease_Emp (v0.1.0)

The pull request to main was made the 6th of December.

>Problems detected: no problems were detected during this phase. The implementation was on time although the pull request to main was later, this allows us to continue without delays.
> 
>System version: v0.2.0
> 
> Aproved in Meeting #9.

## TESTING

Not done.