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
##Test case 1.3: Calculate with empty average rating should fail

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for three fields (player rating between 800 and 3000, number of games positive number, number of points positive integer or half-integer lower then number of games)
 * Leave "average rating" empty
 * Click "Calculate" button 

###Output:
 * Message: "Average rating should be positive number between 800 and 3000! "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test3](https://cloud.githubusercontent.com/assets/8629282/10777625/a1aa4a56-7d1d-11e5-881f-08c68025a0d2.png)

***
##Test case 1.4: Calculate with empty player rating should fail

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for three fields (average rating between 800 and 3000, number of games positive number, number of points positive integer or half-integer lower then number of games)
 * Leave "player rating" empty
 * Click "Calculate" button 

###Output:
 * Message: "Player rating should be positive number between 800 and 3000! "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test4](https://cloud.githubusercontent.com/assets/8629282/10777757/1fcadd64-7d1f-11e5-8101-df14dacf775b.png)

***
##Test case 1.5: Calculate with empty number of games should fail

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for three fields (average rating between 800 and 3000, number of points positive integer or half-integer lower then number of games, player rating between 800 and 3000 )
 * Leave "Number of games" empty
 * Click "Calculate" button 

###Output:
 * Message: "Number of games should be positive number between 1 and 100! 
Number of points should be positive half-integer or integer between 0 and number of games  "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test5](https://cloud.githubusercontent.com/assets/8629282/10777844/e32bf72a-7d1f-11e5-94f0-b0a779dc78fc.png)

***
##Test case 1.6: Calculate with empty number of points should fail

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for three fields (average rating between 800 and 3000, number of games positive integer, player rating between 800 and 3000 )
 * Leave "Number of points" empty
 * Click "Calculate" button 

###Output:
 * Message: "Number of points should be positive half-integer or integer between 0 and number of games "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test7](https://cloud.githubusercontent.com/assets/8629282/10777954/1f79aa8c-7d21-11e5-8216-b7cb10129951.png)

***
##Test case 1.7: Calculate with number of points higher than number of games should fail

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for all fields but number of points higher than number of games
 * Click "Calculate" button 

###Output:
 * Message: "Number of points should be positive half-integer or integer between 0 and number of games "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test6](https://cloud.githubusercontent.com/assets/8629282/10777917/ada3b4f2-7d20-11e5-9111-2bd44a6ba575.png)

***
##Test case 1.8: Calculate with any combination with two or more empty fields

Test 1.8 different combinations | Expected Result  | 
------------ | ---------------- | 
|The Calculate button is clicked with any combination of two or more empty fields | Error message (or messages) is shown|
|The Calculate button is clicked with any combination of two or more not valid inputs | Error message (or messages) is shown|

***
##Test case 1.9: Calculation succeeded, rating positive

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for all fields (2333,2,2,2333)
 * Select K-Factor 40
 * Click "Calculate" button 

###Output:
 * Message: "Player with rating 2333 against 2 opponents that are rated 2333 in average won: 40 rating points. "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test8](https://cloud.githubusercontent.com/assets/8629282/10778098/835b7994-7d22-11e5-9356-7826520810c1.png)

***
##Test case 1.10: Calculation succeeded, rating not changed

###Input:
 * Test case 1.1. Show rating change calculator form
 * Enter a valid credentials for all fields (2333,2,1,2333)
 * Enter "number of points" as a 50% of value of "number of games" (example: 9 and 4.5)
 * Enter exact the same average rating and player rating
 * Click "Calculate" button 

###Output:
 * Message: "Player performed exactly as expected and his Elo rating will not be changed "
 * Shows the rating change calculator form with the already filled credentials filled in.

![test9](https://cloud.githubusercontent.com/assets/8629282/10778235/37e9333c-7d24-11e5-8299-d745be603e27.png)

***
##Test case 2.1, Show rating performance calculator form
When user wants to calculate rating performance

###Input:
 * Test Case 1.0 Navigate to site.
 * Press "Rating performance calculator"
 
###Output:
 * A form for calculation of rating performance is shown
 * A link with text "Go to start page" is shown.

![test21](https://cloud.githubusercontent.com/assets/8629282/10778312/0a6e2a88-7d25-11e5-8865-dc4e197ffd27.png)

***
##Test case 2.2: Calculate without any credentials fails

###Input:
 * Test case 1.1. Show rating performance calculator form
 * Click "Calculate" button without filling in any fields

###Output:
 * Message "Number of wins can be between 0 and 99! 
Number of draws can be between 0 and 99 
Number of defeats can be between 0 and 99 
Average rating should be positive number between 800 and 3000! "
 * Still shows rating change calculator form

![test20](https://cloud.githubusercontent.com/assets/8629282/10778341/5c829854-7d25-11e5-86e9-f2c4c30c15c5.png)
***

##Test case 2.3: Calculate with any combination with one or many empty fields or incorrect inputs fails

Test 2.3 different combinations | Expected Result  | 
------------ | ---------------- | 
|The Calculate button is clicked with any combination of one or more empty fields | Error message (or messages) is shown|
|The Calculate button is clicked with any combination of one or more not valid inputs | Error message (or messages) is shown|

***

##Test case 2.4: Positive tests

Test 2.4 Different combinations | Expected Result  | 
------------ | ---------------- | 
|The Calculate button is clicked with same number of wins and defeats, draws are valid (o to 99) | Player performance should be the same as average rating of his opponents and his score should be 50% (5 out of 10 for example)|
|The Calculate button is clicked with higher number of wins than defeats, other credentials are valid | Message is shown with player performance higher than average rating of his opponents|
|The Calculate button is clicked with same lower number of wins than defeats, draws are valid (o to 99) | Player performance should be lower than average rating of his opponents and his score should be under 50% (5 out of 10 for example)|
|The Calculate button is clicked with 0 wins, 0 draws and 1 defeat, other credentials are valid | Message is shown with player performance 400 points lower then average rating of his opponent(notice just one)|
|The Calculate button is clicked with 1 win, 0 draws and 0 defeats, other credentials are valid | Message is shown with player performance 400 points higher then average rating of his opponent(notice just one)|

* Example of shown message
![test22](https://cloud.githubusercontent.com/assets/8629282/10778588/05103a7e-7d28-11e5-8a84-223d6db10971.png)

***
##Test case 3.0, Show expected score calculator form
When user wants to calculate expected score

###Input:
 * Test Case 1.0 Navigate to site.
 * Press "expected score calculator"
 
###Output:
 * A form for calculation of expected score is shown
 * A link with text "Go to start page" is shown.

![test30](https://cloud.githubusercontent.com/assets/8629282/10778712/d6342dea-7d28-11e5-8249-37066939f2d0.png)
***
##Test case 3.1: Calculate without any credentials fails

###Input:
 * Test case 1.1. Show expected calculator form
 * Click "Calculate" button without filling in any fields

###Output:
 * Message "Player rating should be positive number between 800 and 3000!
Number of games should be positive number between 1 and 100!
Average rating should be positive number between 800 and 3000! "
 * Still shows rating change calculator form

![test31](https://cloud.githubusercontent.com/assets/8629282/10778752/38c04c96-7d29-11e5-9d06-029bdce2dc8d.png)
***

##Test case 3.2: Calculate with any combination with one or many empty fields or incorrect inputs fails

Test 3.2 different combinations | Expected Result  | 
------------ | ---------------- | 
|The Calculate button is clicked with any combination of one or more empty fields | Error message (or messages) is shown|
|The Calculate button is clicked with any combination of one or more not valid inputs | Error message (or messages) is shown|

***

##Test case 3.3: Positive tests

Test 3.3 Different combinations | Expected Result  | 
------------ | ---------------- | 
|The Calculate button is clicked with the same player rating and average rating, and valid number of games (for example 4) | Message is shown, and player expected score should be 2 (50%) as his rating is the same as average rating of his opponents|
|The Calculate button is clicked with higher player rating then average rating with valid number of games | Message is shown with player expected score more then 50%, as his rating is higher then average rating of his opponents|
|The Calculate button is clicked with lower player rating then average rating with valid number of games | Message is shown with player expected score less then 50%, as his rating is lower then average rating of his opponents|
|The Calculate button is clicked with lower player rating (for exactly 400 points) then average rating, with valid number of games | Message is shown with player expected score less then 50%, as his rating is lower then average rating of his opponents|
|The Calculate button is clicked with lower player rating (for more than 400 points) then average rating, with valid number of games | Message is shown with player expected score exactly the same as in previous case, as rating higher respective lower than 400 points from average rating is adjusted to exactly 400 points higher respective lower|

* Picture example

![test33](https://cloud.githubusercontent.com/assets/8629282/10778927/c976d560-7d2a-11e5-8ad0-d25cd670701b.png)



