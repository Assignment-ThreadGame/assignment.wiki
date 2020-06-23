Welcome to the assignment wiki!

All linked materials are available here: [Google Drive](https://drive.google.com/open?id=1z92Mo-YVoDh9DKs2Nl74Fa_r7CVK1QFc)

# Overall progress

## Interim Assessment 1

The materials in the wiki are updated according to rubric, and video is prepared to present: [Video](https://drive.google.com/open?id=1upyGyeZbgmriP_Wrd4suI5jJTzCGNIMs)

Weeks 6, 7, and 8 progress can be seen below in Section: [Project plan progress](https://github.com/Assignment-ThreadGame/assignment/wiki#project-plan-progress).

## Interim Assessment 2

The materials in the wiki are updated according to rubric, and videos of the overall developement progress is prepared by:

[Peiling pt 1](https://drive.google.com/file/d/1MFwvM_Fk74JJtAK-D-cNkyEZk9-g7qjr/view?usp=sharing) [Peiling pt 2](https://drive.google.com/file/d/1kb3GLtDahT9B3JZ5gwxTuqwMh8DKU5zQ/view?usp=sharing) (demo of game visualisation progress)

[Sarah](https://drive.google.com/file/d/1DOX2s9De2EPq5ky32zbZczD6RiLLr-6v/view?usp=sharing) (demo of game logic development progress without visualisation)


[Yasmin](https://drive.google.com/file/d/14mWWxiANLWTsJGwq8o0ZXN8uqwqY2ivC/view?usp=sharing) (alternate branch visualisation progress)


[Compiled video](https://drive.google.com/file/d/10WNPy99I_F0UZ3Su3yvUaT4Ka4EWr6qB/view?usp=sharing)

Weeks 9, 10, 11, and 12 progress can be seen below in Section: [Project plan progress](https://github.com/Assignment-ThreadGame/assignment/wiki#project-plan-progress).

## Final Assessment
The materials in the wiki and repository are updated according to rubric, and videos are linked below:

### Demo

[Full Demo](https://drive.google.com/file/d/1gTPvzccNGxsmFOnOapXJyxFANEZ6_sAL/view?usp=sharing)

### Reflection

[Sarah](https://drive.google.com/file/d/1RA2Ht3sbx9heKaWDaw1jZP_ZsbNI8vuN/view?usp=sharing)

[Yasmin](https://drive.google.com/file/d/140ATjLUH31jJCdmbm_S2b1vQiJjZ_X8v/view?usp=sharing)

[Hanna](https://drive.google.com/file/d/1q3LQI-E3kVRxQB_Ju15Zyrq_Zhm6gr_H/view?usp=sharing)

[Peiling](https://drive.google.com/file/d/1rSQ3XO19ZWyAJ0QyjlZq-342rmXjLTeb/view?usp=sharing)

[Valerie](https://drive.google.com/file/d/11yvTdcuEDaYorZj1yFcAALYsVGMYd_28/view?usp=sharing)

## Group members and responsibility:

| Matric Number | Name | Responsibility |
| --- | --- | --- |
| 17108122/2 | Sarah Syazwina M. Rozaidi | Group leader, design program, develop program, test interface |
| 17082972/2 | Hanna Yasmin Nik Mohd Hasyudeen | Design user interface, develop user interface |
| 17068566/1 | Ong Pei Ling | Design user interface, develop user interface, test program |
| 17129673/2 | Yasmin Amani Binti Basiran | Design program, develop program |
| 17175453/1 | Valerie Tay Siew Ling | Design program, develop program, test interface |


## Project plan progress:

Detailed weekly progress can be found in the respective week's page, click on the link to go to the page.

| Activity | [Week 6](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-6) | [Week 7](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-7) | [Week 8](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-8) | [Week 9](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-9) | [Week 10](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-10) | [Week 11](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-11) | [Week 12](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-12) | [Week 13](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-13) | [Week 14](https://github.com/Assignment-ThreadGame/assignment/wiki/Week-14) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Group formation | / |  |  |  |  |  |  |  |  |
| Assign responsibility |  | / |  |  |  |  |  |  |  |
| Select development tools |  | / |  |  |  |  |  |  |  |
| Design game |  |  | / | / | / |  |  |  |  |
| Develop game and logic |  |  |  | / | / | / | / | / | / |
| Update wiki | / | / | / | / | / | / | / | / | / |


## Development tools:

| Tool | Use |
| --- | --- |
| Netbeans | Source code editor |
| Github | Collaboration between members for source code and wiki documentation |


## Issues encountered:

| Issue | Solution |
| --- | --- |
| Use of the collaboration tool was poor because members are not familiar with Github | Members practiced using Github by cloning the repository, making their own branches and trying to commit changes to the master branch |
| Not sure what type of concurrency to implement in the program | Use synchronize as a placeholder for the time being and study concurrency approaches we can use as we develop |
| Store Point objects | Store each Point object in an ArrayList because they are dynamic and resizable, have indexes so that an element at a certain position can be retrieved, and they can store any object |
| Prevent other threads from creating edges while an edge is being created | Use ReentrantLock so only one thread can create an edge at a time |
| Manage threads created | Use ExecutorService and create a fixed thread pool for the user specified number of threads |
| Lines all in one color | Modify class Lines to store color and line2d object for each edge so paintComponent can lookup the line2d object's color to draw |


## Project design:
![Design](https://github.com/Assignment-ThreadGame/assignment/blob/master/Images/Flowchart%20Diagram.png)

## Algorithms:

### Calculating possible edges

The number of possible edges (when the threads should stop trying to create edges if the number of edges has reached this number) = The number of points / 2

### Random point generation

Steps:
1. Generate two points with two random floating point numbers as coordinates
2. Check arraylist of Point objects for points that match either of the two points
3. If there is a match, generate new points
4. Else save the points and keep going until number of points reaches n

### Color assignation

Steps:
1. Get the thread number
2. Decrement thread number by 1 and set as index
3. Get color object or string at index and set the color for the text or line
4. If the index is larger than the array than set to black

### Add edges

Steps:
1. Thread acquires the resource (method addEdge)
2. Lock the resource for other threads, other threads must wait for a turn
3. Check if there are still possible edges
4. If1 yes, pick two random points from the arraylist
5. Check if either point belongs to an edge
6. If2 yes, set as failure
7. Else2, create edge and set as success
8. Else1, tell thread to end game