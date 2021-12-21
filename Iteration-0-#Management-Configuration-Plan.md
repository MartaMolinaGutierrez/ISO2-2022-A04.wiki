This section explains the versioning system used in the project, the branches needed to perform the version management, the releases that will be created and the election of a CCB.

# 1. VERSION NUMBERS

We initialize the version numbers to 0.0.0. And for every module that is going to be developed (1 module = 1 iteration in our case), we will increase the minor in 1 unit, because we are adding new functionalities that are compatible with the previous version, so we increase the minor in 1 unit and we reset the patch to 0, according to the semantic versioning rules that we are using.

As a consequence, the resulting system versions after the realization of every module in its corresponding branch (we will define the branches later) are the following ones:
1). Iteration 1: v0.0.0 → v.0.1.0

In the iteration 1 we add the login functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.1.X, in which those X bug fixes would be performed in the branch “it1-testing”.

2). Iteration 2: v0.1.0 → v.0.2.0

In the iteration 2 we add the disease management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.2.X, in which those X bug fixes would be performed in the branch “it2-testing”.

3). Iteration 3: v0.2.0 → v.0.3.0

In the iteration 3 we add the information campaign management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.3.X, in which those X bug fixes would be performed in the branch “it3-testing”.

4). Iteration 4: v0.3.0 → v.0.4.0

In the iteration 4 we add the pandemic management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.4.X, in which those X bug fixes would be performed in the branch “it4-testing”.

5). Iteration 5: v0.4.0 → v.0.5.0

In the iteration 5 we add the contact management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.5.X, in which those X bug fixes would be performed in the branch “it5-testing”.

6). Iteration 6: v0.5.0 → v.0.6.0

In the iteration 6 we add the vaccination campaigns management functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.6.X, in which those X bug fixes would be performed in the branch “it6-testing”.

2). Iteration 7: v0.6.0 → v.0.7.0

In the iteration 7 we add the statistics functionality to the system, as a result, we increase the minor in 1 unit. However, there can always be errors in the implementation, so this could lead to the version of the system v.0.7.X, in which those X bug fixes would be performed in the branch “it7-testing”.
