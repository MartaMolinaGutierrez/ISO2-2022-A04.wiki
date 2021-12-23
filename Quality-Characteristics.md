In this section, we are going to identify some quality characteristics (decided in Meeting #10), and we will also discuss how we could introduce them in the project itself through both functional and non-functional requirements. However, beware that some of them will involve functional and non-functional requirements while others might only involve non-functional requirements, this will easily be understood later on.

# 1. CONFIDENTIALITY

This quality characteristic refers to the degree in which the system protects the data in such a way that it is only accessible by authorized entities (processes, people, …). In order to assure this quality characteristic, we need to consider both functional and non-functional requirements.

The functional requirement that is needed is a login use case. In order to achieve this quality characteristic, it is required to implement a use case (a functionality) that the client can use to verify itself in the system, so as to access information and functionalities. In our case, we considered an implementation in which we would use a LDAP, to minimize implementation effort while achieving confidentiality. The way the LDAP works is quite simple, it does have a monthly commission, but it offers a service to validate, externally, the users. As a result, we need to waste less effort in the implementation as we should only be worried about the connection with the LDAP.

# 2. FUNCTIONAL CORRECTNESS

This is another quality characteristic that we could introduce in the system. It refers to the degree in which the system has been tested, with a high coverage degree as a proof of the quality of the system. In fact, we have to understand something: having a covered part does not mean that it is free of errors, but it actually means that it is less likely to have them. That is why a high coverage degree on a test suite without errors is normally a guarantee of the quality of the system. In order to implement functional correctness, we would need non-functional requirements like the development of a smart test suite with a number of test cases that is low enough, but that allows us to test pretty much the whole system, for instance, a test suite that has a coverage degree of 95%, could be implemented to achieve functional correctness in the system. 

This would also have some side-effects, for instance, if we want to implement this quality characteristic, probably the UDP project plan should be modified so as to include slightly more time to testing, because we need to obtain a high coverage degree.

# 3. FUNCTIONAL COMPLETENESS

This is another quality characteristic that we could introduce in the system. It is related to the degree in which the functionalities provided by the system have been implemented. As a consequence, one way in which we could introduce this quality characteristic is by assuring that we develop all the use cases included in the system.

Again, this quality characteristic does not involve any functional requirement,  but it does involve the non-functional requirement commented before: we need to make sure that all the use cases are introduced, in order to say that the system has this quality characteristic.
