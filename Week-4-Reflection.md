### Summary of accomplishments, tasks worked on, tasks completed: ###

* Create the "Add" OU function
![image](https://github.com/Vessupa/Capstone/assets/71196761/f4a1b0ec-a883-402c-b941-d408260d3cf4)

![image](https://github.com/Vessupa/Capstone/assets/71196761/c3a00f23-6803-4ee3-ace6-a9d52a28a6d9)



Status: Complete

* Create the "Delete" OU function
![image](https://github.com/Vessupa/Capstone/assets/71196761/ee6adbc2-81b7-4c7f-b3e3-5e09c4824849)

![image](https://github.com/Vessupa/Capstone/assets/71196761/8a0cf0fc-9582-45e9-8af5-f4378fccde94)



Status: Complete

* Create the "Modify User Group" function


Status: Incomplete


* Create the "Modify" OU function, allowing admins to change the following property elements:
![image](https://github.com/Vessupa/Capstone/assets/71196761/c8e4a7da-b8ab-4070-883e-d8b13cdd5d8e)


Status: Incomplete


* Fix bug where the window keeps elements from previous functions


Status: Complete

### Issues encountered and how they were addressed: ###

Originally I wanted to include the OU properties in the "Add OU" function, but after some thought I figured that I would just put them in the "Modify OU" function only. Additionally, I've been having trouble creating a check box system, along with a way to add parameters to a line of code based on the checkboxes. I may need to put the code in a list and then insert each piece based on selection, then turn the list into a string that you could run as code.

### Skills acquired or strengthened and lessons learned ###

Learned how to create an OU using "dsadd" and delete assets within the units. Also learned how to clear tk windows and make everything run nicer without cluttering them with elements. Have current documentation on how to modify OU properties so I can work out the kinks and finish the task.

### Thoughts/ideas that may impact the next week of work on your Capstone ###

As mentioned before, I will try using a list that will be edited depending on checkboxes. There is still an issue where groups made with multiple words "Hyper-V" aren't properly interacted with. To combat this I will try to get the list object and print it out to see if the specific element is causing syntax errors.