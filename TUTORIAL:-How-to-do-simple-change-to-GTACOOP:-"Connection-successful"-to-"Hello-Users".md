Go to https://visualstudio.microsoft.com/downloads/ Download Community version click Free Download. Open VisualStudioSetup.exe

![](https://media.discordapp.net/attachments/1394439507616596118/1394655200823742635/image.png?ex=6877995f&is=687647df&hm=107ed129988d7537663d8e9bf36d14b92fd82d2afd7ec5cd031acc51871d7a78&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394655201033453638/image.png?ex=6877995f&is=687647df&hm=2a66b6dc648896df818bf7a9b330e1d79a83ccde86a375357a3873ea9cc24542&=&format=webp&quality=lossless)


During installation, choose .NET Desktop development, for the optional choose the ones Checked in the image. Feel free to uncheck the below ones if the installer checked it for you


![](https://media.discordapp.net/attachments/1394439507616596118/1394655763384893570/image.png?ex=687799e5&is=68764865&hm=a5dbbaadbc37908c8796cfa272a0e2223322b1fa52380b44e4da0755488de40c&=&format=webp&quality=lossless)


Open Visual Studio 2022, Open Project, Solution. Open the GTACOOP-Master (you download from https://github.com/oldnapalm/GTACoop), choose GTACOOP.sln


![](https://media.discordapp.net/attachments/1394439507616596118/1394657222134468699/image.png?ex=68779b41&is=687649c1&hm=e99a3529f929926d807965e01449badddbb9fd54cfa1b2cc559757f75acbfd04&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394657222449168546/image.png?ex=68779b41&is=687649c1&hm=d8a268a3f67ad3fc30c06124c5228b96462859297cc54c4915c8c6cef035db38&=&format=webp&quality=lossless)


In Your GTACoop-master, make a folder named MyLibraries, then put/copy  6 files in the image (Lemon, Lidgren,... protobuf) from your GTACOOP mod files (you downloaded from GTA5-mods or github). Copy 3 Scripthook files from your game folder


![](https://media.discordapp.net/attachments/1394439507616596118/1394658752749113506/image.png?ex=68779cae&is=68764b2e&hm=d2529fc077c8903490b640b07a4d1e13831ca722d6c53e213b6f8b0bef060f1f&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394658753009156146/image.png?ex=68779cae&is=68764b2e&hm=7653c643fd65b48da9250c01c796e88c7f2acc981f4d08ada87879d5ea2dc919&=&format=webp&quality=lossless)


Go to Tools > NuGet Package Managaer > Package Manager Settings. Then in Options window,  Click on NuGet Package Manager, go to Package Sources, paste into Source: https://gitlab.com/api/v4/projects/20574571/packages/nuget/index.json , Name it whatever you want, click Update, Click OK


![](https://media.discordapp.net/attachments/1394439507616596118/1394659860230049845/image.png?ex=68779db6&is=68764c36&hm=c9622634bae13c70b68d78f3fe00200ca9d4f3e90fc6b1a83da4445da99018ae&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394659860523647037/image.png?ex=68779db6&is=68764c36&hm=4dce1438373d9ea4b6dc2e8f0dc4def87076e730e242ca4eaef6e0665ecdb369&=&format=webp&quality=lossless)


Go to Tools > NuGet Package Managaer > Manage Nuget Packages for Solution. Go to Browse, search lidgren.network. Click on lidgren.network, tick the the boxes below Version, then Click Install


![](https://media.discordapp.net/attachments/1394439507616596118/1394660558845907074/image.png?ex=68779e5c&is=68764cdc&hm=5b1a2484efd818f619696ac1a43c040b0795f01e301ebd51be4ce1cecfea2533&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394660559181320335/image.png?ex=68779e5c&is=68764cdc&hm=7130df60922d0f617e91b6f86e1f1d532feb6c1bde5426b4c33a992a0fddd6d8&=&format=webp&quality=lossless)


You might get errors from Debug.cs file, in Solution Explorer, GTACOOP, Debug.cs,  do this: in the line 20-21, and line 32-40, Click Ctrl + / to comment them. If this is successful, you wont have any errors below


![](https://media.discordapp.net/attachments/1394439507616596118/1394661349052780644/image.png?ex=68779f19&is=68764d99&hm=08e39dcbe917e6b188a163a0810b6fbdd37fff30c11f0cc58ffa5b32b24d6c4e&=&format=webp&quality=lossless&width=1435&height=756)


Go to Build, Build GTACOOP, (if you have the COPY exit code 1 error, its ok, you can get rid of by going to Solution Explorer, GTACOOP, Properties, Build Events, get rid of Post-build event command line), If the Build has no error Go to Client>Bin>Debug, copy the new GTACOOP.dll and replace the old one in your GTA v/Scripts folder with this new one

![](https://media.discordapp.net/attachments/1394439507616596118/1394662906599309353/image.png?ex=6877a08c&is=68764f0c&hm=a005fe982f59962e9a0822518927646ea9203cfc4ae44b9579ad4ee78732173e&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394662906880065707/image.png?ex=6877a08c&is=68764f0c&hm=bdff9c64ace78ec57e6118428ff944353ddf5173d612f02b528e2fcb2321241c&=&format=webp&quality=lossless)

![](https://media.discordapp.net/attachments/1394439507616596118/1394662907433979924/image.png?ex=6877a08c&is=68764f0c&hm=ed629c54baa0b446298000d24c3b17a7df027663da3b2d4384653c6f27f00568&=&format=webp&quality=lossless)


Example Main.cs I editted Connection Successful to Hello Users when you connect. If you want to load the changes quickly, go to ScriptHookVDotNet.ini (in your game folder), add a key to ConsoleKeyBinding (ex: F4), Now during your game, press F4, to open the console, then type Reload() (Capitalized, to reload the dll files)


![](https://media.discordapp.net/attachments/1394439507616596118/1394664503827759316/image.png?ex=6877a209&is=68765089&hm=3bfb7a77c8f806f9424b23836298cc0a34bfcea611405b682207814b1cbdfc96&=&format=webp&quality=lossless)


![](https://media.discordapp.net/attachments/1394439507616596118/1394664504318627850/image.png?ex=6877a209&is=68765089&hm=d28871efbb1ba167c2ad6aeae06ec265dd0d6b6d570507bcc543364c5d5e539f&=&format=webp&quality=lossless)


![](https://media.discordapp.net/attachments/1394439507616596118/1394664504692047982/image.png?ex=6877a209&is=68765089&hm=afb42c44c449eaa37744535ea040478056b00ed09246bda5b11628cc7a8ac7aa&=&format=webp&quality=lossless)


![](https://media.discordapp.net/attachments/1394439507616596118/1394664504968609842/image.png?ex=6877a209&is=68765089&hm=fb46459a85f913f08987904ff9a7a969d281b45dc269098395e8015ad4713f5f&=&format=webp&quality=lossless)


To see your build progress, click Output next to Error list

`![](https://media.discordapp.net/attachments/1394439507616596118/1394677157300539452/image.png?ex=6877add2&is=68765c52&hm=d8bd26a867242e5bfcf82f65c4ad0612d1f4a61a6b513fce8357d4bcf0a5c2a8&=&format=webp&quality=lossless)`