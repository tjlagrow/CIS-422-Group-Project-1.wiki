Beginning guide to use Team Building Project.

The application will need a .csv file that contains information on a class. There are many ways to get the data and, by all means, please use a method that is best for you.

# Get the data

## Survey

We generated our test data using a Google Survey.  The template for our survey:

[Google Survey generating class data!](https://docs.google.com/forms/d/e/1FAIpQLScApEzVxGGHnZuH4yhIblJmcH1bxjt3EJzsYrmtYqzUq6jNuw/viewform?usp=sf_link)

This like will generate a .csv file in the form of:
```
Timestamp,Full Name,UOregon Email,Sunday,Monday,Tuesday,Wednesday,Thursday,Friday,Saturday
2017/04/11 1:13:23 PM MDT,Puddles McPoodle,puddles@uoregon.edu,11am;10am;4pm;5pm;12pm;3pm,,,6pm;7pm;9am;5pm,2pm;5pm;4pm;11am;9am;3pm;8pm;8am;10am;1pm,,10am;3pm;2pm;8am;11am
```

However, this also takes a long time to fill out enough forms to have sufficient data.  It also becomes hard to generate "realistic" data.  So, we decided to generate some Toy Data with [a dummy script](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Generating%20Toy%20Data/randDataGen.py) with random increments of hours from 8am to 8pm:

- [Test Set 1](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Test_Data/Test_Data_For_422_Large.csv)
- [Test Set 2](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Test_Data/Test_Data_For_422_Small.csv)
- [Test Set 3](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Test_Data/Test_Data_For_422_Large1.csv)
- [Test Set 4](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Test_Data/Test_Data_For_422_Large2.csv)
- [Test Set 5](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Other_Files/Test_Data/Test_Data_For_422_Large3.csv)

### Please feel free to use our data if you do not have our own!

# Onto The Application!

After compiling the .csv file with all of your student's names, email, and available times, run our program.

When our program starts running, select your .csv file on the left side of the screen and click on "Import".

After the .csv file is imported, please wait while our program crunches the numbers and compiles the top three teams.  We have optimized the amount of permutations needed (10000 as described in the [Developer wiki](https://github.com/tjlagrow/CIS-422-Group-Project-1/wiki/Developer-Architecture)) which will take around 5-10 seconds after start sorting depending on local system specifications. 

Once we have come up with the most compatible teams that we could find, you the user will be able to tweak these results.
Just in case a student has requested particular teammates, or you know that certain students do not work well together.  There is a place to put unassigned team and a feature to add more teams!

After everything is said and done, you will be able to export a full .csv file to help your students find their group.

# Looking for the Output.csv file?
[Its is stored in ~/Front_End/Storage/output.csv](https://github.com/tjlagrow/CIS-422-Group-Project-1/blob/master/Front_End/storage/output.csv)