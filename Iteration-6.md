Iteration 6 corresponds to UC6 and FR6. They have beed described as "Vaccination Management", which means that the system must be able to manage all the possible information (dates, diseases involved…) about a vaccination campaign.

## REQUIREMENTS

Done by Elena and Luis Javier (19th November)

The employee will be in charge of managing the vaccination campaigns. 

The employee must be able to:

* Create schedules following the guidelines. 
	
     * The employee must follow the guidelines and doses established by the WHO. 
	
* Record vaccine supply forecasts. 
	
     * The employee must have an estimation of the available materials for the campaigns. 
		
* Access to personal information of clients. 
	
     * The employee will select the client he/she wants the information from. The server will show the employee the client's information. 
	
> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.10.0
>  
> Aproved in Meeting #7.

## ANALYSIS

Done by Marta and Ismael (29th November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_MngVaccinationsCampaign_controller and server_MngVaccinationsCampaign_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: MngVaccinationsCampaign, which will involve the persistence.

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.16.0
>
> Aproved in Meeting #9.

## DESIGN

Planned for Rául and Marina (7th December). Done by Marta and Ismael (7th December) (decided in Meeting #9)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
     *  In presentation we can find the interface.
		
     *  In domain we can find the class VaccCampaign_Emp which has Sechedule_Emp, Patient_Emp, Vaccine_Emp and Disease_Emp and Employee_MV_Controller class, a class to create Schedules, obtain vaccination forecast and select patients of a vaccination campaign.
	
* We have two package for the server system, the server_domain and the server_persistence.

     * In server domain we can find the class VaccCampaign which has Sechedule, Patient, Vaccine and Disease and Server_MV_Controller class, a class to create Schedules, obtain vaccination forecast and select patients of a vaccination campaign.
	
     * In persistence we can find the class VaccCampaign_repository.
		
> Problems detected: no problems were detected during this phase. 
>  
> Visual paradigm version: v1.20.0
>  
> Aproved in Meeting #10.

## IMPLEMENTATION

Done by Rául and Marina (10th December)

We pull from main in order to implement UC6.

Class versioning (decided in Meeting #9)

    UC6 - SERVER PERSISTENCE - VaccCampaign_Repository (v0.1.0)

    UC6 - SERVER DOMAIN - VaccCampaign (v0.1.0)

    UC6 - SERVER DOMAIN - Vaccine (v0.1.0)

    UC6 - SERVER DOMAIN - Server_MV_Controller (v0.4.0)

     * basic functionalities (v.0.1.0)

     * createScheduling (v.0.2.0)

     * obtainVaccForecast (v.0.3.0)

     * selectPatients (v.0.4.0)   

    UC6 - EMPLOYEE DOMAIN - VaccCampaign (v0.1.0)

    UC6 - EMPLOYEE DOMAIN - Vaccine (v0.1.0)

    UC6 - EMPLOYEE DOMAIN - Employee_MV_Controller (v0.4.0)

     * basic functionalities (v.0.1.0)
 
     * createScheduling (v.0.2.0)
 
     * obtainForecast (v.0.3.0)
 
     * selectPatients (v.0.4.0)

    UC6 - EMPLOYEE UI - EmployeeUI (v0.1.0)

The pull reques was made the 14th of December (we do not consider the delay because the commented stuff in Meeting #10). 

Problems detected: no problems were detected during this phase. 

System version: v0.6.0

Aproved in Meeting #11.

## TESTING

Not done.