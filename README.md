# Course Planner

Look up courses and what you need to take first. Built in C++ with a binary search tree, which keeps the courses sorted and quick to find.

## Example

```
What course do you want to know about? cs201
CS201, Data Structures
Prerequisites: CS101, CS150
```

## How to Use

Open `CoursePlanner.sln` in Visual Studio and run it, or use g++:

```bash
g++ -std=c++17 -o course_planner CoursePlanner.cpp
./course_planner
```

Pick **2** to see every course or **3** to look one up.

To use your own courses, edit `course_data.txt`. Each line is the ID, name, and any prerequisites:

```
CS201,Data Structures,CS101,CS150
```
