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

As we dove into the problem, we wanted to generate all the permutation of groups of 3 (or 4) for the the given class size. We found that 

 