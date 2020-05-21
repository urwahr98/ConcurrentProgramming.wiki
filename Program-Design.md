--------
**Extracting Information**
1. Requirements: Game using Multithreading

2. 3 arguments:
   * n = number of points
   * t = number of threads
   * m = number of seconds
    
     //where n >> t

3. 1000x1000 map size


**Multithreading**
* generate t thread which randomly pick a pair of points to add an edge between them


**Data Structure**
* to store the pair of connected points
* no points can be connected more than once


**Locking**
* to form an edge with each point can form at most one edge


**Output:**
* run for m seconds or any one thread failed to form a single edge after 20 attempts
* display the number of edges each thread successfully created

##  FlowChart of Program
![Flowchart](https://i.imgur.com/WJKwOXj.png)