Week 1 - OS detection + ADDS creation
* Formulate code that detects what operating system is in use for command compatibility.
* Formulate code to make current computer a domain server
* Formulate code to add, delete and present current users in Domain
* Formulate code to change user permissions
* Formulate code to add, delete and list current endpoints in the domain
-------------------------------------------------------------------------------------------------------------------------------------------------
References:

[Tkinter Course - Create Graphic User Interfaces in Python Tutorial - YouTube](https://www.youtube.com/watch?v=YXPyB4XeYLA)

[Creating a Domain controller using Powershell Script - YouTube](https://www.youtube.com/watch?v=UHqk76UalYI)

[Active Directory Create Multi Users Accounts Using Bat File Cmd - YouTube](https://www.youtube.com/watch?v=_yOhk37rbeM)
-------------------------------------------------------------------------------------------------------------------------------------------------
Documentation:

     First, I had to import and implement the GUI interface being used for Automae. I was able to come across Tkinter, which has all the menu, button and labeling widgets I need to fulfill that request:

![image](https://user-images.githubusercontent.com/71196761/199817914-1f3aed04-fdd2-433a-a20b-183880199a23.png)
![image](https://user-images.githubusercontent.com/71196761/199820138-ca39647a-0c7c-4f10-92d5-b36a090eed79.png)

     Next, I had to define variables that cause an action when the Domain Functions, Local Functions or Extra Functions is pressed. I'll show what the code looks like for the "domainClick" variable that activates when clicking the "Domain Functions button".

![image](https://user-images.githubusercontent.com/71196761/199820283-b750bc04-9f65-4462-96ac-53d3b10d1efe.png)
![image](https://user-images.githubusercontent.com/71196761/199820373-a97cc883-33d1-4356-bb5d-1ad2d8980d66.png)
 
When "Domain Functions" is pressed, a menu appears
![image](https://user-images.githubusercontent.com/71196761/199820884-70458e85-4800-4a77-a336-b31beed24f7e.png)

     After that was done, I needed to have the menu options issue a command when pressed. The final version of each of these options will have an input field to tell Automae different variables. For Example, the user would click "Add user to Domain". Next a text box would appear to specify username, user password, the first and last name of the account owner, and domain name. As the project progresses, I will make it possible to "save" different variables like domain name or even a password you give all users before they are forced to change it after the first log on. This is a slight but crucial change in terms of my project when it's main focus is to limit human interaction, so it will have to be implemented in the final product.
     
     Below is the result of pressing the menu item "Add user to Domain". I automatically put in the parameters for user name (Eli), first and last name (Eli Hammond), Organizational Unit (In this case it's "Headquarters") and domain controller(asani.local). These would be the parameters that would need the input values from the person utilizing Automae.

Example code:  

domainMenu.menu.add_command(label="Add user to Domain", command=lambda: os.system('dsadd user "cn=eli,ou=Headquarters,dc=asani,dc=local" -fn eli -ln hammond -upn eli@asani.local -pwd BigBoiAce5097 -mustchpwd yes'))


[The reason why there are two "dc"s is because of domain name structure. My domain is "asani.local". Command prompt needs to break it in two:

dc=asani,dc=local

Same would be done for a domain named "hello.hi"

dc=hello,dc=hi
]

Now for the implementation. This is what my the "Headquarters" Organizational Unit looks like before the user Eli is added through Automae:

![image](https://user-images.githubusercontent.com/71196761/199826668-a23b1c28-2dae-4585-9a52-bcafae6b517c.png)

And this is what happens when "Add user to Domain" is pressed

![Add_User_Eli](https://user-images.githubusercontent.com/71196761/199827362-ef273900-0112-481e-bbf9-a0d4e3a845a0.PNG)

