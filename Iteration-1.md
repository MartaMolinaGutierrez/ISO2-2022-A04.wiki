Iteration 1 corresponds to UC1 and FR1. They have beed described as "Login", which means that the system must be able to get users loged validating their credentials and initializing the environment depending on the user loged.

## REQUIREMENTS

Done by Rául and Marina (15th November)

For the requirement phase we have detected that the two clients systems and the server system were implied. We detected two potential actors, the manager and the employee, depending on which of them is performing the login  (we will called them "user" before they get loged).   

The user must be able to:

* Validate its user and password

* Register

The system must validate these credentials though a LDAP service, and will create a person.

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.1.0
>
> Aproved in Meeting #7.

## ANALYSIS

Done by Elena and Luis Javier (16th November)

For the analysis phase we followed the BCE architectural pattern:

* Boundary: IU_ClientLogin, a class which will interact with the user, and IU_ServerLogin, a class which will interact with the LDAP service.
	
* Control: control_ClientLogin and control_ServerLogin. These two classes will configurate the functionalities of the use case.
	
* Entity: DAO_ServerPerson, the DAO will conect to the LDAP service.

> Problems detected: no problems were detected during this phase
>
> Visual paradigm version: v1.2.0
>
> Aproved in Meeting #7.

## DESIGN

Done by Marta and Ismael (19th November)

For the design phase we decided to make a class diagram. 

* We have devided the project in the client system and the employee system.
	
*  We divided the client system in two packages, presentation and client_domain.

   * In presentation we can find the interface.
		
   * In domain we can find the Control_ClientLogin, a class to verify the credentials
	
* We have one package for the server system, the server_domain (we do not have persistence here becasuse we use the LDAP service).

   * In server_domain we have the class Person and the Person_Controller, neccessary to verify the credentials. Person_Controller contacts the LDAP system.
	
> Problems detected: no problems were detected during this phase
>  
> Visual paradigm version: v1.8.0
>  
> Aproved in Meeting #7.

## IMPLEMENTATION

Done by Elena and Luis Javier (24th November)

Classes versions:

    * IU_ClientLogin: v0.1.0

    * Control_ClientLogin: v0.1.0

    * Person: v0.1.0

    * Person_Controller: v0.1.0

> Problems detected: we did not increment the versions of the classes because we did not have understood how versioning worked properly. We decided that this was not a big problem, in another commit we fixed it, and decided how to act in the following implementations (see Meeting #8).
>  
> System version: v0.1.0
>  
> Aproved in Meeting #8 and Meeting #10 after corrections.

## TESTING

Not made.