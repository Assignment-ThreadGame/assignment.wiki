### Objectives:

1. Develop program according to program design.

### Issues:

| Issue | Solution |
| --- | --- |
| Prevent other threads from creating edges while an edge is being created | Use ReentrantLock so only one thread can create an edge at a time |

### Progress:

1. Members develop program according to program design.

| Matric Number | Name | Responsibility | Progress |
| --- | --- | --- | --- |
| 17108122/2 | Sarah Syazwina M. Rozaidi | Group leader, design program, develop program, test interface | Each thread attempts to add an edge between two random points, if the points chosen have an edge, the attempt is a failure, if the points are free an edge is created and the thread attempts to add another edge. When there are no more possible edges, all threads will stop and the game ends. |
| 17087972/2 | Hanna Yasmin Nik Mohd Hasyudeen | Design user interface, develop user interface | Managed to draw points on the panel for each time points are generated. |
| 17068566/1 | Ong Pei Ling | Design user interface, develop user interface, test program |  Managed to connect the points and generate a line for connecting between two points.|
| 17129673/2 | Yasmin Amani Binti Basiran | Design program, develop program | Testing is done on the program for any errors. The initial design of the line class has also been made to create a base idea on how the line looks like when drawn into the GUI |
| 17175453/1 | Valerie Tay Siew Ling | Design program, develop program, test interface | create ReentrantLock class, exploring a different way to implement multithreading, try locking an index of the arraylist, continue implementing multithreading |