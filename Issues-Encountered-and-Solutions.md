## Issues Encountered

1. **Group Formation** : We encountered problems when forming group since we were required to form group during MCO (Movement Control Order) period. 

2. **Difficulty in understanding the task** : Some of the members had some difficulties in understanding the task

3. **Difficulty in designing the program** : We had difficulties in designing the program that fulfill all the requirements


## Solutions

1.  **Group Formation** : We asked those who are not in the group list yet and successfully form a group of 4 members

2. **Difficulty in understanding the task** : We had discussion about the assignment description

3. **Difficulty in designing the program** : We had discussion and brainstorming among team members to design the program

## Programming issues
### 1. Avoiding a Race Condition 
As this is a program that involves threading, a race condition is bound to appear. In this case, our critical section is the status of the of our Object "Point" which is a boolean value. The threads will check the boolean of the Point whether they are paired or not, and change it accordingly. Multiple threads accessing the same Point and trying to update the booelan of the Point will cause a race condition. 

We overcame this by using AtomicBoolean. AtomicBoolean is non-blocking way to avoid race condition as it is updated atomically. This way, any changes made to the boolean of a point will be reflected and updated immediately to other threads.

### 2. Program ended prematurely. 
In some runs, the maximum number of threads is not fully reached because earlier thread had reached the termination criteria before the rest of the threads could be created. For example, 5 threads are supposed to be created during the run time of the program but only 3 threads are created because the third thread has ran and failed 20 times so the program ended there.

To avoid this, we implemented sleep for a thread for 5 ms whenever a thread failed to pair to give chances for other chances to work. While it is not guaranteed way to ensure other threads to be created, the occurrence of the issues is greatly reduced.

### 3. Keeping track of threads
One of the point of this game is to see which of the thread paired most point so there must be a way for us to record the number of successful pairing of each thread. We must also keep track of how many times a thread failed to pair as it is one of the termination criteria for the program. 

Our solution is to create a hashmap with the thread name as the key and the number of successful pairing or failure as the value. These allow us to know how much each of the threads paired and how much they failed. 

### 4. Program ran longer than the time given.
During the development of the program, we had noticed that the thread took longer time to finished even though we already had executorService.awaitTermination(). We suspected that it is caused by the second loop in thread where it will only stop when it reached its own termination criteria even though the termination criteria has been reached by other threads.

We added another condition to the loop that check whether the termination criteria of the program has been reached yet. This will stop the thread from becoming zombie. 

### 5. Design program error.
After going through our design again after we started coding, we realised that there is an error in our program design that is when a thread find the first unpaired point and then a paired point, it will change the status of the first point into paired and proceed to find another first point even if no pairing occured. 

![thread workflow](https://i.imgur.com/GNZj1RV.png)

The left workflow is the rough intitial workflow of our thread and the right is after we have revised the design. Basically, we added a loop whenever a thread found an unpaired point and then a paired point so it will try to find another unpaired point to pair with.
