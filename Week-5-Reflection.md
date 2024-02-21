### Summary of accomplishments, tasks worked on, tasks completed. ###

Create the “Add” OU function
Completed

Create the “Delete” OU function. This should have the ability to delete either the entire OU or just the assets within it
Completed

Create the “Modify User Group” function
Incomplete

Create the “Modify” OU function, that allows administrators to change the following property elements:

Description, Street Address, City, State/province, Zip/Postal Code and Country/Region
Completed


### Issues encountered and how they were addressed: ###


   The major issue that I encountered in this sprint was only the syntax of the “Modify OU” PowerShell code. Once I figured this out by testing it on the VM in the command line, it went pretty smooth from there. This is including the checkbox elements that I’ve been experimenting with. 


### Skills acquired or strengthened, and lessons learned. ###


   The documentation is pretty straightforward given the fact that checkboxes have values (0 = false, 1 = true). I ran statements in conjunction with the values, so if the checkbox is checked, then a certain action would take place. In this case, input fields appeared based on the properties that an admin would like to change. Also, I’ve figured out a way to delete assets in an OU instead of the unit entirely. The syntax for this can be applied to other aspects of a domain so I’ll make sure to keep it in mind for the future.




### Thoughts/ideas that may impact the next week of work on your Capstone ###

   Since I’ve figured out how to use checkboxes with tkinter, I’ve decided to change the layout of the “Add user” function, along with applying checkboxes to my next sprint. In the next sprint I will be giving admins the ability to add or remove both Windows and ADDS roles and features depending on what is needed.
