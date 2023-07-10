Welcome to the assignment_oru wiki!

Assignment_oru is a framework to compute an optimal task assignment given a set of robots and tasks. This framework relies on or-tools, an open-source software suite for optimization. 
This framework supports **Single Task, Single Robot, Instantaneous Assignment (STSRIA) Multi-Robot Task Assignment
(MRTA) problem**, namely a set of non-cooperative tasks are asynchronously assigned to idle robots (each robot is assigned at most
one task) without considering future assignments.
The problem is posed as an online Optimal
Assignment Problem OAP aimed at finding an assignment of robots to tasks that minimize a cost function composed of two costs: **Interference-Free Cost Function**, namely the costs of the single robots, and **Interference Cost Function**, which considers the additional cost associated with interference and coordination between the trajectories that robots follow to reach their goals.



# Create your own optimization problem
To generate your