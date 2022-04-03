# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database

## Design
### UML: Use Case Diagram (16 marks)

![Usr Case Diagram](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app4UCD.png)

### UML: Class Diagram (14 marks)

![Class Diagram](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/app4ClassDiagram.png)

## Testing (18 marks)

1. Add a message Post to the list of posts.

![Post a message](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/post.png)

2. Add a photo or image Post to the list of posts.

![Post a image](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/postimage.png)

3. Display all the posts with their comments and likes

![Display Posts](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/displayposts.png)

4. Display all the posts within a timeframe.

![Timeframe](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/timeframe.pngg)


5. Display all the posts of a particular author

![Display particular author](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/displayuser.png)

6. Remove a particular post.

![Remove a post](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/remove.png)

7. Add comments to a particular post.

![Comment](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/comment.png)

8. Like and unlike a particular post.

![Like](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/like.png)

![Remove Like](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/unlike.png)

9. Exit the app.

![Exit](https://github.com/nicu-danci/BNU-CO453-ConsoleApps/blob/master/ConsoleAppProject/Images/exit.png)




### Black Box Testing

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Post an Message | Message= "Good Evening!" | Message Posted | Message Posted| Pass|
| 02 | Post an Image | Image= "lol.jpg" Caption= "So Funny :D"| Message Posted| Message Posted| Pass |
| 03 | Display All Post | No data entered | Ouput all post | Ouput all post | Pass |
| 04 | Display all the posts for a date/time period | Date="march" | Ouput all post from march | Ouput all post from march | Pass |
| 05 | Display all the posts of a particular author | Author= "Nerizza" | Ouput all post by Nerizza | Ouput all post by Nerizza | Pass |
| 06 | Remove a particular post | id=2 | removed post | removed post | Pass |
| 07 | Adding comment to post 1 | comment= "Hello there" | comment posted | comment posted | Pass |
| 08 | Like post 3| enter "like" | post liked, like plus 1 | post liked, like plus 1| Pass |
| 09 | Enter a invalid number for a post| id = 0| error message | error message | Pass |
| 10 | Enter a invalid number for a post| id = -1 | error message | error message | Pass |
| 11 | Enter a invalid choice for a like| date entered= 1| error message | error message | Pass |
| 12 | unlike post with 0 like| unlike| no changes | no changes | Pass |


## Evaluation (10 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation


