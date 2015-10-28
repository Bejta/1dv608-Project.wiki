##Test case 1.0, Navigate to site.
When user navigates to the application

###Output:
 * A start form is shown

![test0](https://cloud.githubusercontent.com/assets/8629282/10777526/aee780cc-7d1c-11e5-8f4d-d92595edb826.png)

***
##Test case 1.1, Show rating change calculator form
When user wants to calculate a change in rating

###Input:
 * Test Case 1.0 Navigate to site.
 * Press "Rating change calculator"
 
###Output:
 * A form for calculation of rating change is shown
 * A link with text "Go to start page" is shown.

![test1](https://cloud.githubusercontent.com/assets/8629282/10777429/bed2119c-7d1b-11e5-8424-fbc19d89b2e3.png)
***
##Test case 1.2: Calculate without any credentials fails

###Input:
 * Test case 1.1. Show rating change calculator form
 * Click "Calculate" button without filling in any fields

###Output:
 * Message "Player rating should be positive number between 800 and 3000! 
Number of games should be positive number between 1 and 100! 
Number of points should be positive half-integer or integer between 0 and number of games 
Average rating should be positive number between 800 and 3000!"
 * Still shows rating change calculator form

![test2](https://cloud.githubusercontent.com/assets/8629282/10777576/349d56ba-7d1d-11e5-9263-193d3af10483.png)

***