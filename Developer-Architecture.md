Developer guide to use Team Building Project.  This document includes the design decisions, modular features, and architecture layout.

# Concept

The idea of this project to solve the problem that occurs at the start of every CIS 422 Software Methodology class: creating teams for the group projects.  Typically, there is a paper survey distributed to the class and the teacher must manually form the teams by hand.  This can be long and arduous.  We hope to provide a solution.

# Design

The goal is to ideally group a class into teams of 3 people (4 people if there is an obscure number of people).

### Parameters/Assumptions

When thinking about the data, we made several assumptions. 
- There will only be 15 to 50 people in a class
- Each person will delineate the times available by full hour increments
- The user of the application has a .csv of the information 

### Approaching The Problem

As we dove into the problem, we wanted to generate all the permutation of groups of around 3 people for the the given class size. We decided to store all of the data into a 3D array as follows:

```
[[name, id, email, (Time)[True, False, True,………]],[name, id, email, (Time)[True, False, True,………]],[name, id, email, (Time)[True, False, True,………]],[name, id, email, (Time)[True, False, True,………]]………]
```

At each permutation, we will score the team based on how many hours the team has in common.  The hours will increment in different weight.  This way we give modularablility to our algorithm when adding new components.  When thinking about the weights, after a certain number of hours, it is almost pointless to keep keeping track, since no team will mean more that 8+ hours a week.

Points for Team:

- From similar hours of 1 to 4, increment by 10
- From similar hours of 5 to 8, increment by 5
- From similar hours of 9 and on, increment by 1


| Hours In common | Weighted Value | Difference from Previous to Current |
| --------------- |:--------------:| -----------------------------------:|
| 1               | 10             | n/a                                 |
| 2               | 20             | 10                                  |
| 3               | 30             | 10                                  |
| 4               | 40             | 10                                  |
| 5               | 45             | 5                                   |
| 6               | 50             | 5                                   |
| 7               | 55             | 5                                   |
| 8               | 60             | 5                                   |
| 9               | 61             | 1                                   |
| 10              | 62             | 1                                   |
| ...             | ...            | ...                                 |
| 34              | 87             | 1                                   |
| 35              | 88             | 1                                   |
| 36              | 89             | 1                                   |
| 37              | 90             | 1                                   |


### Pitfalls and Complexities

After a week or so, we realized that the amount of unique permutations is computationally very large and not probable in a reasonable answer.  To give perspective here are the number of unique permutations for each class size in our parameters:

* 15 - 15!/(((3!)^5)*5!) = 1401400
* 16 - 16!/((((3!)^4)*((4!)^1))*5!) = 5605600
* 17 - 17!/((((3!)^3)*((4!)^2))*5!) = 23823800
* 18 - 18!/(((3!)^6)*6!) = 190590400
* 19 - 19!/((((3!)^5)*((4!)^1))*6!) = 905304400
* 20 - 20!/((((3!)^4)*((4!)^2))*6!) = 4526522000
* 21 - 21!/(((3!)^7)*7!) = 36212176000
* 22 - 22!/((((3!)^6)*((4!)^1))*7!) = 199166968000
    * (this is already more stars in the sky, ~100 billion)
* 23 - 23!/((((3!)^5)*((4!)^2))*7!) = 1145210066000
* 24 - 24!/(((3!)^8)*8!) = 9161680528000
* 25 - 25!/((((3!)^7)*((4!)^1))*8!) = 57260503300000
* 26 - 26!/((((3!)^6)*((4!)^2))*8!) = 372193271450000
* 27 - 27!/(((3!)^9)*9!) = 2977546171600000
* 28 - 28!/((((3!)^8)*((4!)^1))*9!) = 20842823201200000
* 29 - 29!/((((3!)^7)*((4!)^2))*9!) = 151110468208700000
* 30 - 30!/(((3!)^10)*10!) = 1208883745669600000
* 31 - 31!/((((3!)^9)*((4!)^1))*10!) = 9368849028939400000
* 32 - 32!/((((3!)^8)*((4!)^2))*10!) = 74950792231515200000
* 33 - 33!/(((3!)^11)*11!) = 599606337852121600000
* 34 - 34!/((((3!)^10)*((4!)^1))*11!) = 5096653871743033600000
* 35 - 35!/((((3!)^9)*((4!)^2))*11!) = 44595721377751544000000
* 36 - 36!/(((3!)^12)*12!) = 356765771022012352000000
* 37 - 37!/((((3!)^11)*((4!)^1))*12!) = 3300083381953614256000000
* 38 - 38!/((((3!)^10)*((4!)^2))*12!) = 31350792128559335432000000
* 39 - 39!/(((3!)^13)*13!) = 250806337028474683456000000
* 40 - 40!/((((3!)^12)*((4!)^1))*13!) = 2508063370284746834560000000
* 41 - 41!/((((3!)^11)*((4!)^2))*13!) = 25707649545418655054240000000
* 42 - 42!/(((3!)^14)*14!) = 205661196363349240433920000000
* 43 - 43!/((((3!)^13)*((4!)^1))*14!) = 2210857860906004334664640000000
* 44 - 44!/((((3!)^12)*((4!)^2))*14!) = 24319436469966047681311040000000
* 45 - 45!/(((3!)^15)*15!) = 194555491759728381450488320000000
* 46 - 46!/((((3!)^14)*((4!)^1))*15!) = 2237388155236876386680615680000000
* 47 - 47!/((((3!)^13)*((4!)^2))*15!) = 26289310824033297543497234240000000
* 48 - 48!/(((3!)^16)*16!) = 210314486592266380347977873920000000
* 49 - 49!/((((3!)^15)*((4!)^1))*16!) = 2576352460755263159262728955520000000
* 50 - 50!/((((3!)^14)*((4!)^2))*16!) = 32204405759440789490784111944000000000


SO! We decided to take a sub-section of these unique permutations give a class size.  We did this by generating random orderings of the class size by index and then grouping them. The [code can be found here.](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Back_End/PermutationGeneration.py)  By modifying the global variables, you can choose the amount of permutations.  We tested increments of 100, 1000, 2000, 5000, 10000, 25000, 100000, 200000, and 500000.  These were the results from two of our test files:

![alt text](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/testing_algo.png)



Test_Data_For_422_Large.csv      

|numOfPerms	  | sizeOfData	   | timeToRun	 | topModelScore | avgScoreFloored | hoursTranslated |
| --------------- |:--------------:| ------------|:-------------:|-----------------|:---------------:|		
|100	          |500 KB	   |.239s	 |1813	         |87	           |34               |
|1000	          |4.87 MB	   |.574s	 |1814	         |87	           |34               |
|2000	          |9.75 MB	   |.962s	 |1816	         |87	           |34               |
|5000	          |24.3 MB	   |2.036s	 |1819	         |87	           |34               |
|10000	          |48.7 MB	   |3.853s	 |1819	         |87	           |34               |
|25000	          |121 MB	   |9.313s	 |1824	         |88	           |35               |
|50000	          |243 MB	   |17.780s      |1822	         |88	           |35               |
|100000        	  |487 MB	   |36.540s      |1824	         |88	           |35               |
|200000	          |975 MB	   |1m 11.318s	 |1822	         |88	           |35               |
500000	          |2.37 GB	   |3m 3.149s	 |1826	         |88	           |35               |


Test_Data_For_422_Large3.csv      

|numOfPerms	  | sizeOfData	   | timeToRun	 | topModelScore | avgScoreFloored | hoursTranslated |
| --------------- |:--------------:| ------------|:-------------:|-----------------|:---------------:|		
|100	          |500 KB	   |0.107s	 |1540	         |88	           |34               |
|1000	          |4.87 MB	   |0.380s	 |1548	         |88	           |34               |
|2000	          |9.75	MB         |0.686s	 |1546	         |88	           |34               |
|5000	          |24.3	MB         |1.618s	 |1549	         |88	           |34               |
|10000	          |48.7	MB         |3.170s	 |1547	         |88	           |34               |
|25000	          |121 MB          |7.960s	 |1551	         |89	           |35               |
|50000	          |243 MB	   |15.246s	 |1552	         |89	           |35               |
|100000	          |487 MB	   |31.131s	 |1553	         |89	           |35               |
|200000	          |975 MB	   |1m4.892s	 |1552	         |89	           |35               |
|500000	          |2.37 GB	   |2m36.727s	 |1553	         |89	           |35               |



There is not a significant variance between any amount of permutation other than size of the files to keep the permutations.  We choose to go with 10000 permutations because of the speed of around 5-10 seconds of computation. We do not include 100000, 200000, and 500000 because of size of directories.  This might be changed in the future.  This result shows that there is a need to keep progressing with our algorithm as we march on.  As we add different amounts of weight to different skills, languages, hair color, etc, we will see a significant difference in optimization.

The [algorithm code can be found here.](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Back_End/Main.py)  The docstring of each class and method full explain to a developer.


# Front End Design

We decided to use ReactJS for the from end.
ReactJS coupled with the ES6 Javasecript extended language provide a powerful component-driven platform that can fit the needs of our design.
We wanted our design to be scalable, dynamic and cross-platform.
Using React's stateful and component driven Module means that each feature is contained in it's our descriptive class that can be added, removed and modified easily without affecting the functionality of the other components.
For example, we are able to develop button components and add them to our navigation bar component with ease. Eeach button can be imported without affecting the functionality of other buttons since its functionality is contained within its class which makes it easy to maintain and upgrade.
React is also very dynamic in the sense that it utilizes a virtual DOM to render the HTML document while allowing for tremendous control and easy of development. Since each component has it's own rendering function, describing and adding new features requires very minimal modifications to the containers and sections of the page. More importantly, since the UI is state-drive, each component is able to cause a chain of events that ripples within the user interface, updating the necessary parts with easy.
On top of all that, react is compatible with all major browsers known to day. Although the program is required to run on a unix system that supports NodeJS and the other react dependencies, the UI can be accessed through the web from any device without the need for us to make special accommodations.
In addition, since ReactJS works on top of NodeJS, we are able to utilize react's features and also NodeJS's wealth of web-based server-side libraries.

Our pipeline is very simple, ReactJS is served through NodeJS to the user's browser. ReactJS is then able to control NodeJS through sending HTTP or XHR requests, which allows it to issue a command to run our python program and execute our algorithm on the user's data. It is then able to pull back the data, allowing users to modify it and export it.

Front-End Design:
The UI is composed of three parts, each part is represented with a component and has its own child components:
- Header
- Navigation Bar
- Team Viewer

Header:
A simple static title components, takes a title property and displays it nicely

Navigation Bar:
Tool bar to allow the users to process the phases of the program. Contains:
- Import Button Component:
	A button with import functionality. Allows the user to select a file, the uses the FineUploader library to upload the file to the server (storage/input.csv). Then notifies the state handler of the import. Once the upload is completed, the Node server notifies the UI which then requests the data from the server and parses it and stores it in the _team_data Object.
- Process Button Component:
	A button which directs the NodeJS server to run the python program on the imported file. The python program generates a file (storage/output.csv) with three additional columns indicating the algorithim's recommendations. The button then listens for an http response indicating the success/failure of the operation. once the operation is successful, it requests data from output.csv and stores it in the _team_data Object.
- Finish Button Component:
	A component which prepares an export button out of the current data in _team_data Object.
- Export Button Component:
	The button is a download link to a .csv file containing the current _team_data Object information. It is the same file as the .csv generated by the google surveys with additional columns indicating team assignments

Team Viewer:
The team viewer displays the information in the _team_data Object. It allows the user to modify the data reflecting real changes on the data in the object.
The team viewer contains:
- Team List component:
 Multiple instances of this components are present on the Team Viewer container. Each of them represents a team formation. Each team formation contains multiple instances of a Team Member component.
- Team Member Component:
 An object which is rendered as a row in the table. Can be dragged to other Team Lists. The change is directly reflected in the _team_data Object. It can be seen in the final exported .csv file.


 