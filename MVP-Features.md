## User Account Creation, Log In, Log Out
* Users can create an account
* Users can log in and log out
* All features are only usable to logged in users
* Logged in users are redirected to their dashboard
* Logged out users are redirected to the splash page

## Blocks
* Users can CRUD training blocks, which serve as training periodization to group up specific phases of a training cycle
* Blocks are number-ordered, indexed from 1.
* Blocks can be named (ex: Hypertrophy, Strength, Deload)
* Deleting a block results in the reordering of the block numbers (ex: deleting Block 3 out of 4 blocks changes the 4th Block to be Block 3 instead)
* Blocks contain weeks.

## Weeks
* Users can CRUD training weeks, which are groups of training days within a block.
* Weeks can be up to any number (typically they range from 4-8). 
* Deleting a week results in the reordering of the week numbers (ex: deleting Week 3 out of 4 weeks changes the 4th Week to be Week 3 instead)
* Weeks contain days.

## Days
* Users can CRUD training days, which are groups of training exercises within a block.
* Days can only be numbered up to 7 (7 days in a week).
* Deleting a day results in the reordering of the day numbers (ex: deleting Day 3 out of 4 days changes the 4th Day to be Day 3 instead)
* Days have attributes such as date and notes.

## Notes
* Users can CRUD notes on each training day, reflecting on their training session and exercises.

## Exercises
* Users can CRUD training exercises, which contain details such as name, weight, reps, sets, and intended RPE. 
* Users cannot create more than 8 exercises in one day.

## Performance Summary
* Users can see their training volume progression by block on the home page, in the form of a bar graph.
  * Volume is calculated by multiplying reps by sets by weight and averaging them across days in a week.
* Users can see their average RPE across a training block on the home page, in the form of a line graph.
  * RPE is averaged across each week in a training block.


# BONUS
## Google Calendar API
* Users can add their training days to their google calendar.
* The calendar details should show the training session exercises for that day on the date specified.
* Calendar event creation will be conducted through OAuth.

## Chat
* Users can create messages that will be sent to another user.
* Users can read live messages that are sent by other users.