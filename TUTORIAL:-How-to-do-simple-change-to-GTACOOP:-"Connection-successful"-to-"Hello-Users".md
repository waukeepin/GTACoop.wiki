Go to https://visualstudio.microsoft.com/downloads/ Download Community version click Free Download. Open VisualStudioSetup.exe


<img width="396" height="678" alt="image" src="https://github.com/user-attachments/assets/f17f8f29-4fa1-46c9-a3c0-68b5a9cb3b65" />


<img width="506" height="570" alt="image" src="https://github.com/user-attachments/assets/b426f9ea-dc0c-4507-ac44-e2ceb9fa6822" />


During installation, choose .NET Desktop development, for the optional choose the ones Checked in the image. Feel free to uncheck the below ones if the installer checked it for you

<img width="1172" height="445" alt="image" src="https://github.com/user-attachments/assets/a16b929e-5d0b-43fa-aa45-854855d10365" />


Open Visual Studio 2022, Open Project, Solution. Open the GTACOOP-Master (you download from https://github.com/oldnapalm/GTACoop), choose GTACOOP.sln


<img width="1018" height="669" alt="image" src="https://github.com/user-attachments/assets/c42fd33b-88a8-4944-a08b-c926a20bed7b" />


<img width="782" height="498" alt="image" src="https://github.com/user-attachments/assets/75f81418-53e4-47b5-8423-b857ba301881" />



In Your GTACoop-master, make a folder named MyLibraries, then put/copy  6 files in the image (Lemon, Lidgren,... protobuf) from your GTACOOP mod files (you downloaded from GTA5-mods or github). Copy 3 Scripthook files from your game folder

<img width="628" height="332" alt="image" src="https://github.com/user-attachments/assets/476d60b6-de4c-4fb3-9186-b3df077ac02c" />

<img width="642" height="264" alt="image" src="https://github.com/user-attachments/assets/278a85dc-f2c4-4faf-9807-07c8a39e658f" />



Go to Tools > NuGet Package Managaer > Package Manager Settings. Then in Options window,  Click on NuGet Package Manager, go to Package Sources, paste into Source: https://gitlab.com/api/v4/projects/20574571/packages/nuget/index.json , Name it whatever you want, click Update, Click OK

<img width="688" height="416" alt="image" src="https://github.com/user-attachments/assets/dcc63b01-17a9-45ba-8b98-50228c92ccbd" />



Go to Tools > NuGet Package Managaer > Manage Nuget Packages for Solution. Go to Browse, search lidgren.network. Click on lidgren.network, tick the the boxes below Version, then Click Install


<img width="672" height="424" alt="image" src="https://github.com/user-attachments/assets/e34d0d29-e217-499c-bf02-9dbffac3b6e5" />

<img width="1576" height="648" alt="image" src="https://github.com/user-attachments/assets/695070ba-7a64-4559-8358-24b58fd3df9b" />

You might get errors from Debug.cs file, in Solution Explorer, GTACOOP, Debug.cs,  do this: in the line 20-21, and line 32-40, Click Ctrl + / to comment them. If this is successful, you wont have any errors below


<img width="1435" height="756" alt="image" src="https://github.com/user-attachments/assets/5202e8d9-f0e5-468e-ad80-b0ef21086765" />

Go to Build, Build GTACOOP, (if you have the COPY exit code 1 error, its ok, you can get rid of by going to Solution Explorer, GTACOOP, Properties, Build Events, get rid of Post-build event command line), If the Build has no error Go to Client>Bin>Debug, copy the new GTACOOP.dll and replace the old one in your GTA v/Scripts folder with this new one

<img width="639" height="300" alt="image" src="https://github.com/user-attachments/assets/b75ad3c1-4277-47d6-8417-32ee6d643bd7" />

<img width="635" height="452" alt="image" src="https://github.com/user-attachments/assets/3ec22037-61c0-4321-bbdd-20fb76216589" />

<img width="1068" height="680" alt="image" src="https://github.com/user-attachments/assets/4c85aa4d-23cd-405a-b62a-68df4bf9e350" />


Example Main.cs I editted Connection Successful to Hello Users when you connect. If you want to load the changes quickly, go to ScriptHookVDotNet.ini (in your game folder), add a key to ConsoleKeyBinding (ex: F4), Now during your game, press F4, to open the console, then type Reload() (Capitalized, to reload the dll files)


<img width="902" height="487" alt="image" src="https://github.com/user-attachments/assets/efcd173b-6fb0-4a5d-98dd-6074ac26d861" />


<img width="902" height="511" alt="image" src="https://github.com/user-attachments/assets/1848df54-9437-47b0-b1b4-ebc24e695b03" />

<img width="466" height="148" alt="image" src="https://github.com/user-attachments/assets/f9077b5f-b853-4c5a-bcba-05aa98b013c6" />


<img width="716" height="592" alt="image" src="https://github.com/user-attachments/assets/21226cb8-6f5e-4595-8d6a-fa1d3070f1a1" />


To see your build progress, click Output next to Error list

<img width="580" height="366" alt="image" src="https://github.com/user-attachments/assets/5c9d9249-2843-4482-9451-4d6cf17f9667" />