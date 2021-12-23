Iteration 3 corresponds to UC3 and FR3. They have beed described as "Information Campaign Management", which means that the system must be able to manage all the possible information (dates, diseases involved…) about a disease information campaign.

## REQUIREMENTS

Done by Rául and Marina (16th November)

The employee will be the user in charge of the management of information of informative campaigns.

The employee must be able to:

* List the existing information campaigns.

* Insert a new information campaign.

* Update an existing information campaign.

* Delete an existing information campaign.

> Problems detected: Raul had problems uploading the diagram but he coul manage by itself, so in fact, no problems detected.
>  
> Visual paradigm version: v1.4.2
>  
> Aproved in Meeting #7.

## ANALYSIS

Done by Rául and Marina (19th November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_InfoCampaign_controller and server_InfoCampaign_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: Information_Campaign, which will involve the persistence.

> Problems detected: no problems were detected during this phase
>   
> Visual paradigm version: v1.9.0
>  
> Aproved in Meeting #7.


## DESIGN

Done by Rául and Marina (25th November)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
    * In presentation we can find the interface.
		
    * In domain we can find the class Campaign_ Emp, the campaign class for the client, and Employee_Disease_Controller class, a class to get, insert, update and delete these campaigns.
	
* We have two package for the server system, the server_domain and the server_persistence.

    * In server domain we can find the class Campaign, tha campaign class for the server and Employee_Disease_Controller class, a class to get, insert, update and delete these campaigns.
	
    * In persistence we can find the class Campaign_repository.
	
> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.15.0
>
> Aproved in Meeting #8.

## IMPLEMENTATION

Done by Elena and Luis Javier (2nd December)

Although we had to pull from main, as we decided in Meeting #7 not to merge any iteration with main until we uderstand Maven, we pull from iteration 2. Once we had iteration 1 and 2 in main, we pull from it.

Classes versioning (decided in Meeting #8):

    UC3 - Implementation of Campaign_Repository (v0.1.0)

    UC3 - Implementation of Campaign (v0.1.0)

    UC3 - Implementation of Campaign_Controller (0.4.0)

     * Basic fuinctionalities (v0.1.0)

     * Function getPersistentCampaigns (v0.2.0)
  
     * Function addCampaign (v0.3.0)
  
     * Function updateCampaign (v0.4.0)

    UC3 - Implementation of Campaign_Emp (v0.1.0)

    UC3 - Implementation of Employee_Disease_Controlle(v0.1.0)

     * Basic functionalities (v0.1.0) 
   
     * Function getCampaignList (v0.2.0)
    
     * Function insertCampaign (v0.3.0)
    
     * Function updateCampaign (v0.4.0)

    UC3 - Implementation of Employee_UI

The pull request was made the 7th of December.

>Problems detected: no problems were detected during this phase. The implementation was on time although the pull request to main was later, this allowed us to continuo without delays.
> 
>System version: v0.3.0
> 
>Aproved in Meeting #9.

## TESTING

Not done.