### Task: ###

Formulate code to create an organizational unit, add, remove, and modify object privileges within the unit. Additionally, modify the group of existing users on the network.


### Issues encountered and how they were addressed: ###

I’ve tried to make users as buttons in the past, but I ran into a bug or two that I haven’t revisited. One was separating a username into two if there was a space in between, and another was making buttons for each individual character in a username. To combat this I may need to make a menu with the list of usernames from a file that records the output of “net users /domain”, which displays every username in the domain.


### Summary of accomplishments, tasks worked on and tasks completed: ###

Recently I’ve come across documentation on adding an organizational unit using dsadd: 
[Dsadd OU Documentation](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc770883(v=ws.11))


The process to add and delete the units is similar to adding and deleting users in the network so I will refer back to previous code for this part. Modifying the group of existing users will reuse the menu created in the last sprint, along with buttons that represent usernames to select which user is being modified. Worst case scenario would force the user to type in the username of the desired user.