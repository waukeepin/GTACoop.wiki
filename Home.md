Steps to start modding GTACOOP project

Download the code from the github
https://github.com/oldnapalm/GTACoop

Button <> Code Download ZIP


Download Visual Studio
https://visualstudio.microsoft.com/downloads/
(This is for C# compiling)


If you need a tutorial here:
https://www.youtube.com/playlist?list=PLi5f_8atzNkeHjj6iQ37AWAqGvDQ87swU
(This will teach you how C# works, how to start Visual Studio etc...)




To improve the GTACOP mod:


Download the source code above (Github)


Start the project (Solution .sln) in Visual Studio (above)


Build the project into GTACOOP.dll


Test your changes (make backup gtacoop.dll) by replacing the new gtacoop.dll into your scripts folder


Example: easy one to change is the  Client/Main.cs file


You have if (data.Message.ToString().Equals("Welcome back, use /login (password) to login to your account"))



Which means when you join a server, it tend to say "Welcome back, use /login (password) to login to your account"


Try changing it to "What's up, users" or anything 



https://nitanmarcel.github.io/scripthookvdotnet/index.html


(Scripting v2 and v3), these are the "commands", that will get you what you want (ex: add money, add health, spawn a car etc...)