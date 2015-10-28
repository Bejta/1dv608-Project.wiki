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

##UC2. Calculate rating performance

###Main scenario
 * Starts when user navigates to rating performance calculator
 * System ask for number of wins, number of draws, number of defeats and average rating of opponents.
 * User provides number of wins, number of draws, number of defeats and average rating of opponents.
 * System presents a message with result

###Alternate Scenarios
 * 2a. Credentials are not valid(number of wins is in wrong format, number of draws is in wrong format, number of defeats is in wrong format, any field is empty, number of wins, draws and defeats is negative number, average rating is not valid).
  * 1. System presents an error message
  * 2. Step 2 in main scenario.

##UC3. Calculate expected score

###Main scenario
 * Starts when user navigates to expected score calculator
 * System ask for player rating, number of games and average rating of opponents.
 * User provides player rating, number of games and average rating of opponents.
 * System presents a message with result

###Alternate Scenarios
 * 3a. Credentials are not valid(player rating is too low or to high,, number of games is in wrong format, any field is empty, average rating is not valid).
  * 1. System presents an error message
  * 2. Step 2 in main scenario.