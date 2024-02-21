### Summary of accomplishments, tasks worked on, tasks completed ###


Create “Windows Features” function that has an enable and disable function buttons
Completed
Create txt file that contains information about each feature and their state (Enabled or Disabled)
Completed
Create 2 dictionaries with the txt file information
Altered
I decided to split the dictionary into two separate lists instead. This was because I was having syntax issues for finding the key and reading its state. So if the state was enabled, then python would move the key name to the “enabledList”. Same goes for the “disabledList”
Notify the user that a restart might be required
Completed


### Issues encountered and how they were addressed: ###


As mentioned before, I wanted to make a checkbox system for the features, this way the admin is able to pick and choose without having to enable them one by one. Unfortunately I couldn’t figure out how to make each checkbox unique without having to make them manually myself (which would take way too long). So I made two list that have the feature names of enabled and disabled features based on the state they’re in.


### Skills acquired or strengthened and lessons learned ###


Learned how to make a notification-like system. This was created because Automae needs to tell the user when they should restart their machine.


### Thoughts/ideas that may impact the next week of work on your Capstone ###


Since we have less time than the course taken during the school year, I’ve decided to leave the diagnostics alone and focus on polishing some of the elements in the program. This includes a background, element clean up after each function has been run, along with some other things.
