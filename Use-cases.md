# Use cases

##UC1. Calculate rating change

###Main scenario
 * Starts when user navigates to rating change calculator
 * System ask for player rating, number of games, number of points, average rating of opponents and k-factor.
 * User provides player rating, number of games, number of points, average rating of opponents and k-factor.
 * System presents a message with result

###Alternate Scenarios
 * 1a. Credentials are not valid(player rating is too low or to high, number of games is negative, number of games are too high, number of games are in wrong format, number of points is higher than number of games, number of points is negative, number of points is in wrong format, average rating is not valid).
  * 1. System presents an error message
  * 2. Step 2 in main scenario.