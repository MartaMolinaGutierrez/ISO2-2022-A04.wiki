Iteration 7 corresponds to UC7 and FR7. They have beed described as "Statistics Generation", which means that the system must be able to generate statistics from the data collected thanks to the functionalities of the other iterations.

## REQUIREMENTS

Done by Marta and Ismael (24th November)

The manager will be the user in charge of the statistics generation.
    
The manager must be able to ask for different statistics: 

1. Number of diseases and number of persons in each of the states indicated above. 

2. Number of diseases listed 

3. Number of information campaigns carried out for each of the listed diseases. 

4. Evolution of the diseases over time. 

5. Vaccination statistics for each of the diseases. 

6. Ratio of vaccinated persons to infected persons over a period of time. 

7. Forecast of waves of infection for each of the diseases by time intervals, considering the evolution of the diseases. 
	  
> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.14.0
>  
> Aproved in Meeting #8.

## ANALYSIS

Done by Marta and Ismael (30th November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: Employee_UI, a class which will interact with the employee.

* Control: employee_Statistics_controller and server_Statistics_controller. These two classes will configurate the functionalities of the use case.
	
* Entity: Statistics, which will involve the persistence.

> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.18.0
>  
> Aproved in Meeting #9.

## DESIGN

Done by Elena and Luis Javier (13th December)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.
	
     * In presentation we can find the interface.
		
     * In domain we can find the class Stats_Emp which has Sechedule_Emp, Patient_Emp, Vaccine_Emp and Disease_Emp and Employee_Stats_Controller class, a class to select which statistics you want to obtain and obtain the statistics.
	
* We have two package for the server system, the server_domain and the server_persistence.

    * In server domain we can find the class Stats which has Sechedule, Patient, Vaccine and Disease and Server_statistics_Controller class, a class to select which statistics you want to obtain and obtain the statistics.
	
    * In persistence we can find the class Stats_repository.
		
> Problems detected: no problems were detected during this phase. 
>   
> Visual paradigm version: v1.21.0
>  
> Aproved in Meeting #11.

## IMPLEMENTATION

Done by Elena and Luis Javier and Raul and Marina (14th November)

We pull from main in order to implement UC7.

Class versioning (decided in Meeting #10)

    UC7 - SERVER PERSISTENCE - Stats_Repository (v0.1.0)

    UC7 - SERVER DOMAIN - Stats (v0.1.0)

    UC7 - SERVER DOMAIN - Vaccine (v0.1.0)

    UC7 - SERVER DOMAIN - Disease (v0.1.0)

    UC7 - SERVER DOMAIN - Schedule (v0.1.0)

    UC7 - SERVER DOMAIN - Patient (v0.1.0)

    UC7 - SERVER DOMAIN - Server_Stats_Controller (v.0.3.0)

     * basic functionalities (v.0.1.0)

     * selectStatistic (v0.2.0)
 
     * obtainStatistic (v.0.3.0)

    UC7 - EMPLOYEE DOMAIN - Stats (v.0.1.0)

    UC7 - EMPLOYEE DOMAIN - Disease (v0.1.0)

    UC7 - EMPLOYEE DOMAIN - Patient (v0.1.0)

    UC7 - EMPLOYEE DOMAIN - Schedule (v.0.1.0)

    UC7 - EMPLOYEE DOMAIN - Vaccine (v.0.1.0)

    UC7 - EMPLOYEE DOMAIN - Employee_Stats_Controller (v0.3.0)

     * basic functionalities (v0.1.0)
  
     * selectStatistic (v0.2.0)

     * obtainStatistic (v0.3.0)

    UC7 - EMPLOYEE UI - Employee_UI v(0.1.0)

The pull reques was made the 15th of December (we do not consider the delay of one day). 

> Problems detected: no problems were detected during this phase. 
>  
> System version: v0.7.0
>  
> Aproved in Meeting #11.

## TESTING

Not done