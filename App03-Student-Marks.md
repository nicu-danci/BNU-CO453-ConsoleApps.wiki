# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
## Basic Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
## Advanced Features
4. Calculate and display the mean mark, the minimum mark and the maximum mark
5. Calculate and display a grade profile (the percentage of students obtaining each grade)     
## Outstanding Features
6. A Mobile phone version of the App which can save, open and edit the student and their marks
7. Add code to display the student grades as a pie chart.

[Adding Student Marks in a Web Page](https://www.youtube.com/watch?v=c5IdbdZGIbg&ab_channel=DerekPeacock)     

[Adding a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram
![App03](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app03%20use%20case%20diagram.png)

### UML: Class Diagram 
![App03](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app03%20class%20diagram.png)

## Testing

### Console Screen Shot
*Screen shots to be inserted by the student, should include examples of each of the 3 output methods using a unique list of student names*

![App03](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app03test1.png)

![App03](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app03test2.png)

## Blackbox Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | 0 = Grade F | Input = "10" | Grade F - Fail | Grade F - Fail | |
| 02 | 50 = Grade C | choice = "50" | Grade C - II-2 | Grade C - II-2 | |
| 03 | 100 = Grade A  | choice = "98" | Grade A - 1st | Grade A - 1st | |
| 04 | Invalid unit when entering > 100 for marks | choice = "101" | Error Message | Error Message | "Number must be between 0-100" |
| 05 | Invalid unit when entering < 0 for marks | choice = "-10" | Error Message | Error Message | "Number must be between 0-100" |
| 06 | Invalid unit when entering marks | choice = "twelve" | Error Message | Error Message | "INVALID NUMBER" |


### Results of Unit Testing
*Unit testing screen shot to be inserted by the student*
## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement: grade result output in different colours depending on what grade the student has. 
2. Improvement: add more marks per student (not limited to one)
3. Improvement: an option to allow the user to mark a specific student
4. Improvement: an option to allow the user to write notes when inputting students' marks. 
5. Improvement: an option to add multiple modules(and marks) for the students. 
