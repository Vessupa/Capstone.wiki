On 6/16/2023...

At this point in my project, I've started to expand the parameters for created a user with "dsadd"

From this:

![image](https://github.com/Vessupa/Capstone/assets/71196761/07f1d42b-975b-40cf-b0c3-7f3491845727)

To this:

![image](https://github.com/Vessupa/Capstone/assets/71196761/beefecb6-9c0d-4598-ab73-8e73feb50ded)

![image](https://github.com/Vessupa/Capstone/assets/71196761/4a1d7746-c9e9-4f15-8762-741ea83aa3df)


The "First Name" and "Last Name" parameters are having some sort of syntax error that won't let them be transferred to the code, but that shouldn't be too much of an issue after playing around with it for a bit. At the beginning I had an issue with the "Description" portion, which only allowed me to put one word in at first. After toying around with quotation mark placement, you are now able to make the description as long as possible. When I am able to work on the project again after my trip, I will make sure that labels that need to disappear do so correctly. 
I'm planning on making a "Password" field that using the parameter "pwd" tomorrow. This field will have each character replaced with "*" to keep it discrete.

![image](https://github.com/Vessupa/Capstone/assets/71196761/f4283522-510e-4e75-8e08-5a70ca0522ac)

If this route is over complicated, I'll just use the "-pwd *" function so that admins can input a password once the code is running:

![image](https://github.com/Vessupa/Capstone/assets/71196761/f6bc3ded-1f36-4118-9551-cbc6207ba6f7)

Next on the list is to modify the privileges of users. This process will start within the "Add User to Domain Function" since it's important for a new user to come with a set of rules. Then this would be reworked for existing accounts in the domain.

---------------------------------------------------------------------------------------------------------------------------------------------------------
On 6/16/2023