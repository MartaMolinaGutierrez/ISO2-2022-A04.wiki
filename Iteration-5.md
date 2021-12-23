Iteration 5 corresponds to UC5 and FR5. They have beed described as "Contact traking management" or "Add contacts", which means that the system must be able to get the patient's network of contacts in order to determine the state of them.

## REQUIREMENTS

Done by Elena and Luis Javier (18th November)

The employee will be the person in charge to add some contacts to a person.

The employee must be able to:

* Add contacts to an infected person.  There were two options to interpretate this:

    * Add contacts by hand (this is similar to the work of "Rastreadores" used in Spain during the pandemic).
	
    * Add contacts simulating a "Radar Covid" app, which will imply the use of Bluetooth.
	
The chosen one was the first one, because our team did not have the knowledge neccessary for that task, and the timetable is very tight to invest it in learning time (decided in Meeting #7).

> Problems detected: no problems were detected during this phase, only the decision comented before.
>  
> Visual paradigm version: v1.7.0
>  
> Aproved in Meeting #7.

## ANALYSIS

Done by Marta and Ismael (23rd November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_AddContacts_controller and server_AddContacts_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: AddContacts, which will involve the persistence.

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.13.0
>
> Aproved in Meeting #8.

## DESIGN

Planned for Marta and Ismael (7th Decemer). Done by Marina and Raul (7th December) (decided in Meeting #9)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
    *  In presentation we can find the interface.
		
    *  In domain we can find the class Patient_Emp (implemented before in it4) and Employee_Contact_Controller class, a class to insert and remove contacts of patients.
	
* We have two package for the server system, the server_domain and the server_persistence.

    * In server domain we can find the class Patient (implemented before in it4) and Server_Contact_Controller class, a class to insert and remove contacts of patients.
	
    * In persistence we can find the class Patient_repository.
		
> Problems detected: no problems were detected during this phase. 
>
> Visual paradigm version: v1.19.0
>
> Aproved in Meeting #10.

## IMPLEMENTATION

Done by Marta and Ismael (13th December)

We pull from main in order to implement UC5.

Class versioning (decided in Meeting #10)

    UC5 - SERVER_PERSISTENCE - PatientRepository (v0.1.0)

    UC5 - SERVER_DOMAIN - ContactController (v0.3.0)

     * basic functionalities (v0.1.0)
    
     * addContact (v0.2.0)

     * removeContact (v0.3.0)

    UC5 - EMPLOYEE_DOMAIN - Employee_Contact_Controller (v0.3.0)

     * basic functionalities (v0.1.0)
    
     * addContact (v0.2.0)

     * removeContact (v0.3.0)

    UC5 - EMPLOYEE_UI - Employee_UI (v0.1.0)

The pull reques was made the 14th of December (we do not consider the delay of one day). 

> Problems detected: no problems were detected during this phase. 
>
> System version: v0.5.0
>
> Aproved in Meeting #11.

## TESTING

Not done.