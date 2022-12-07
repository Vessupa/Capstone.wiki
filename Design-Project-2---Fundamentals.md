Design Project 2 will consist of me working out the fundamentals of how "Automae" will run in conjunction with the terminal. When I say fundamentals, I'm talking about how the application reacts to certain user inputs. For example, when adding a user, I needed to use an input field in order for the user to name the new account:

![image](https://user-images.githubusercontent.com/71196761/204336912-e46e75bc-75cf-4a58-ad26-fcddbb850695.png)

Then I needed to hide that input field and display the available organizational units for the new user to be added in:

![image](https://user-images.githubusercontent.com/71196761/204337136-862cf8de-d7b6-48de-8ffe-6420f32e77bb.png)


At this point I'm having trouble reseting the window to go back to the default state, since some elements still appear on the screen after the user add function is complete. Look at the "Pick the organizational Unit of the user" text after the action is complete. Also note that the "Domain Functions" menu disappeared:

![elements](https://user-images.githubusercontent.com/71196761/204338862-300e6dfa-d18b-4f0a-b032-fe7df4c5c54b.PNG)

The resetting of elements will be the focus of this Design Project, due to the fact that the implementation will be replicated with every function completed within Automae.

Additionally for Project 2, I will be focusing on a few other functions that the "Domain Functions" menu has to offer. These are:

* List all users in Domain
* Add a computer or workstation to Domain
* List current computers in Domain
* Improve how users are deleted from Domain

![Project 2](https://user-images.githubusercontent.com/71196761/204363382-3b334b87-d42a-4923-bc06-4305f99977f4.PNG)


After attempting to implement some of these changes, I managed to knock of two out of the three objectives. These two objectives are:

* List all users in Domain
* List current computers in Domain
* Delete user from Domain

First, we are going to look at deleting users in Domain:

This was done by utilizing the dsrm command and Get-ADUser command in PowerShell. In my code, "delUserinfo" contains the information received from the Get-ADUser powershell command:

![delUser](https://user-images.githubusercontent.com/71196761/206313929-d5e70273-09ea-45e0-8b24-dfc4d2a46528.PNG)

"delNameget" is the name that was put in the input field. The user accounts in the Domain is displayed at the bottom of the screen so you can match them in the input field

![image](https://user-images.githubusercontent.com/71196761/206314208-df6e22d2-7dab-4ad8-80d8-41657b857fd8.png)

When you input a name, Automae generates a prompt so the user can choose to proceed or cancel the deletion. You are not able to access Automae until this prompt is answered.

![image](https://user-images.githubusercontent.com/71196761/206314699-1cd5dcc0-9f5f-4602-81b9-8c08e62610a4.png)


List Current Computers In Domain:

This part was a little finicky, but after trial and error I was able to make it work. The window for this function looks like this:

![image](https://user-images.githubusercontent.com/71196761/206316482-03dee2b2-8e37-4d2c-9cab-ddac135b33d4.png)

The message is self-explanatory, but long story short, Automae will enable the "SMB1Protocol" if it's not on the computer already (which it should be). This is just to make sure that the program runs smoothly with little to no complications. The user has the option to Enable the feature if needed instead of automatically running the code which freezes Automae. This is the command running in the background to enable SMB1Protocol:

![image](https://user-images.githubusercontent.com/71196761/206317428-300a7f77-3ff7-45f5-9ec8-dbd79d4475f4.png)

I'm planning on using this command in a similar way later in the project's progression to enable and disable other windows features.

The "show" button shows the user the computers in the domain and deletes itself. This is because there was a glitch that kept repeating the code every time the button was pressed

![image](https://user-images.githubusercontent.com/71196761/206317710-8f5adc5a-2946-4db6-9f9b-f42307b76cce.png)

One thing I can do to improve this is to scan for the SMB1Protocol when the "List Computers in Domain" function is pressed, but for completion's sake this is how it operates for now.

List All Users in Domain:

When this function is pressed in the Domain menu, the list of users automatically shows up just as it does at the bottom of the "Delete User" function. This utilizes the "net users /domain" command that doesn't need the SMB1Protocol so there is no option to enable it. It was a simple copy and paste so it didn't take long to implement.

![image](https://user-images.githubusercontent.com/71196761/206318720-a6d3b0eb-9a0a-488f-a3ed-a46a21229af6.png)
![image](https://user-images.githubusercontent.com/71196761/206318815-8bb42d53-eee9-43bf-9cf6-f078b59f02c8.png)
![image](https://user-images.githubusercontent.com/71196761/206318879-5c3abfa7-e05d-4cb4-a8b5-76db4763c060.png)

References:
(Enable and Disable Windows Features using Command Line) https://www.youtube.com/watch?v=eGNbcXg8tCA

Active Directory and Domain Service commands: https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc771131(v=ws.11)
