# Course Planner in C++

## Overview

Course Planner reads a list of courses from a file and lets you look them up from a simple menu. You can print every course in order, or pick one and see what you need to take first.

## Features

* **Course List:** Prints every course sorted by its ID.
* **Course Lookup:** Type a course ID to see its name and prerequisites. Upper or lowercase both work.
* **File Loading:** Reads the courses from a text file and skips any line that isn't set up right.

## Why a Binary Search Tree

I looked at a vector, a hash table, and a binary search tree for this. I went with the tree because it keeps the courses in order as they're added, so printing the list doesn't need a separate sort. Looking up one course is quick too, since each step down the tree skips the courses on the other side.

The trade-off is that it isn't self-balancing. If the file is already sorted, lookups slow down to about the same as a plain list.

## C++ Concepts Used

* Classes and structs
* Pointers and dynamic memory
* Recursion (printing the tree in order)
* File input and string parsing

## Run It

With Visual Studio, open `CoursePlanner.sln` and run it. Or with g++:

```bash
g++ -std=c++17 -o course_planner CoursePlanner.cpp
./course_planner
```

## Example

```
What would you like to do? 3
What course do you want to know about? cs201
CS201, Data Structures
Prerequisites: CS101, CS150
```

## Use Your Own Courses

Edit `course_data.txt`. Each line is the course ID, the name, and then any prerequisites:

```
CS201,Data Structures,CS101,CS150
```
