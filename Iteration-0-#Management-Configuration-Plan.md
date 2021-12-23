This section explains the versioning system used in the project, the branches needed to perform the version management, the releases that will be created and the election of a CCB.

# 1. BRANCHES DEFINITION

We decided in Meeting#5 to create the following branches:

* A total of 7 branches, 1 per iteration for **implementation**. As we will work in several iterations at the same time, and we will also have two modules for each iteration (client and server), we decided to work with each iteration in different branches.

* A total of 7 branches, 1 per iteration but for **testing** (example, it1-testing). 

* 1 branch for the **beta release**.

* 1 branch for the **alpha release**. 

* 1 branch for the **documentation**. To keep at a one place the visual paradigm files.

* **Main development** branch. Once an iteration gets ended, we will merge the iteration branch with the main branch, so we would be able to manage dependencies.

* Master branch (**commercial version**). Once a release gets ready, it would be merge with the master branch.

# 2. VERSION NUMBERS

We initialize the version numbers to 0.0.0. And for every module that is going to be developed (1 module = 1 iteration in our case), we will increase the minor in 1 unit, because we are adding new functionalities that are compatible with the previous version, so we increase the minor in 1 unit and we reset the patch to 0, according to the semantic versioning rules that we are using.

As a consequence, the resulting system versions after the realization of every module in its corresponding branch (we will define the branches later) are the following ones (decided in Meeting #5):

*1. Iteration 1: v0.0.0 → v.0.1.0*

In the iteration 1 we add the login functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.1.X, in which those X bug fixes would be performed in the branch “it1-testing”.

*2. Iteration 2: v0.1.0 → v.0.2.0*

In the iteration 2 we add the disease management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.2.X, in which those X bug fixes would be performed in the branch “it2-testing”.

*3. Iteration 3: v0.2.0 → v.0.3.0*

In the iteration 3 we add the information campaign management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.3.X, in which those X bug fixes would be performed in the branch “it3-testing”.

*4. Iteration 4: v0.3.0 → v.0.4.0*

In the iteration 4 we add the pandemic management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.4.X, in which those X bug fixes would be performed in the branch “it4-testing”.

*5. Iteration 5: v0.4.0 → v.0.5.0*

In the iteration 5 we add the contact management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.5.X, in which those X bug fixes would be performed in the branch “it5-testing”.

*6. Iteration 6: v0.5.0 → v.0.6.0*

In the iteration 6 we add the vaccination campaigns management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.6.X, in which those X bug fixes would be performed in the branch “it6-testing”.

*7. Iteration 7: v0.6.0 → v.0.7.0*

In the iteration 7 we add the statistics functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.7.X, in which those X bug fixes would be performed in the branch “it7-testing”.

# 3. TRANSACTIONS BETWEEN BRANCHES

The transactions between branches (decided in Meeting #6) are going to be this way:

> * 24th of Novemeber: for iteration 1 we will develop the code in its branch and then we will merge it with main, by a pull request. It will contain the functionalities of Login.

> * 30th of November: for iteration 2 we will merge main into iteration2 branch and develop the code in it.  Once finished we will merge it with main, by a pull request. It will contain the functionalities of Disease Management.

> * 2nd of December:  for iteration 3 and iteration 4  we will merge main into iteration3 and 4 branches, respectively, and develop the code on them.  Once finished we will merge them with main, by a pull request, separately. It will contain the funtionalities of Information campaign Management and Disease monitoring Management.

> * 10th of December: for iteration 6 we will merge main into iteration6 branch and develop the code in it.  Once finished, we will merge it with main, by a pull request. It will contain the functionalities of Vaccination Management.

> * 13th of December: for iteration 5 we will merge main into iteration5 branch and develop the code in it.  Once finished we will merge it with main, by a pull request. It will contain the functionalities of Contact tracking Management.

> * 14th of December: for iteration 7 we will merge main into iteration7 branch and develop the code in it.  Once finished we will merge it with main, by a pull request. It will contain the functionalities of Get Statistics.

> * 16th of December: we will make the alpha release. We will merge main into apha branch. In case an error is detected we will create alpha testing to fix it and then we will merge alpha into alpha testing. We will merge alpha-testing in alpha by a pull request and then merge alpha into main and master.

> * 21st  of December: we will make the beta release. We will merge main into beta branch. In case an error is detected we will create beta testing to fix it and then we will merge beta into beta testing. We will merge beta-testing in beta by a pull request and then merge alpha into main and master by two pull requests.

***IMPORTANT: for iterations 1 to 4, this did not happened at the end because in Meeting #7 we decided to not merge with main since we did not control maven at this point. This made us to have some delays during implementation***


# 4. SPECIFY VERSIONS OF CLASSES

We decided that the versioning of classes would be decided by the group during the meetings. The couple in charged of the implementation of an iteration, would create issues with the versions expected, in order to track the evolution of the iteration (see Meeting #8 to know more information about it).

# 5. SPECIFY VERSIONS OF VPP FILES

During Meeting #8 we decided that the versions of the visual paradigm files will also follow the format Major.Minor.Patch and we will increase the minor everytime a new diagram is uploaded and the patch everytime an error is detected but a new diagram is not included.

# 6. PLANNED RELEASES

There are going to be 3 releases: alpha, beta and commercial release.

* The alpha version will have almost all the functionalities but we expect to have errors. The first version will be the 1.0.1-alpha, and it will be released 16th of December.

* The beta version will be released with all the functionalities implemented and some erors fixed. The first version will be the 1.0.2-beta, and it will be released the 22nd of December.

* And the final one will be released when all the erors ans bugs have been corrected. The first version will be the 1.0.0., and it will be released the 23rd of December. From this point on, there will only be some bug fixes that appear after the final release.

The versioning of releases was decided during Meeting #5.

# 7. CCB ELECTION 

In order to make a change to a configuration baseline, we will make use of change requests. This will be helpful in case that the specification of the requirements changes at some point during the software development. Also when merging branches, we will make pull requests.

These change and pull requests need to pass an evaluation done by the Configuration Control Board. The role of the CCB will be to accept or reject proposed changes. Our CCB is going to be Raul Barba Rojas (decided in Meeting #6) because he is the person with more technical knowledge in our team.
