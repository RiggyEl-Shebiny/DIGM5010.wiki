## *Still in progress...*

***

### Goal: 
***
Taking the original code built during class, and attempting to modify it to recognize if a shape (a circle, a square, a triangle) was drawn by the mouse and replacing the mouse-drawn version automatically with a computer-produced shape. 

### Thought process:
***
If I get a list of all the points that the mouse goes through, I can run a simple analysis to track the path and check if it fits a circle, a square, or a triangle best. and then replace it with the appropriate shape that has the closest size to the points from the list (the points of the mouse-drawn shape). 

### How far I got: 
***
I created:
- a line object that contained a start and an endpoint for each line drawn by the mouse. 
- a list to contain object representations of all the lines that are drawn on the canvas. 
- appending line objects to list

### Issues I ran into: 
***
- line object either gets pushed into the list a lot of times (because it was being pushed in the function that detects the mouse movement) or it doesn't do anything (when it gets moved outside the function). 
- not sure how to analyze the drawings or get all the points in the line path to detect the shape. (currently only the start and end points are being detected)

### Reference links: 
***
link to original code, developed in the lecture by Graham Wakefield: https://codepen.io/RiggyEL-Shebiny/pen/yLXEmag
link to the edited code, developed by Riggy (still in progress): https://codepen.io/RiggyEL-Shebiny/pen/VwWxMeK 