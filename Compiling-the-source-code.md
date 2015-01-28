In this page we will describe how you can compile the source code of the SurvivalKit plugin.



##1. Deobfuscating 7 days to die binaries
In order to compile your source code you need to deobfuscate your 7 Days to Die binary.<br />
Information on deobfuscating has been moved to [this page](/DerPopo/SurvivalKit/wiki/Deobfuscating-the-7-Days-to-Die-binary).

##2. Compiling the SurvivalKit source code.<br />
1. Check out the trunk of the SurvivalKit. In this guide we will use this folder: "_D:\deobfuscate\Assemblies\_"<br />
2. Navigate to the folder containing the deobfuscated assembly (See step 1)<br />
3. Copy the following assemblies: "_Mono.Cecil.dll_", "_Mono.Cecil.Rocks.dll_", "_Assembly-CSharp.deobf.dll_"<br />
4. Paste the copied assemblies to "_D:\deobfuscate\Assemblies\_".<br />
5. Navigate to the following folder: "_{your-7days-to-die-folder}\7DaysToDie_Data\Managed\_".<br />
6. Copy the following assemblies: "_Assembly-UnityScript-firstpass.dll_", "_System.Core.dll_", "_UnityEngine.dll_", "_mscorlib.dll_", "_LogLibrary.dll_"<br />
7. Paste the copied assemblies to "_D:\deobfuscate\Assemblies\_".<br />
<br />Now you should be able to open the solution and build the projects.<br />
**Important note:** We strongly recommend using the "_mscorlib.dll_" assembly from the managed folder. <br />
This way you will prevent compatibility issues with versions installed on your system.<br />

##3. Optional : Building the SurvivalKit documentation.<br />
1. Install the [_Sandcastle Help File Builder_](http://shfb.codeplex.com/) and start the "_Sandcastle Help File Builder GUI_".
2. In the _File_ menu, select _Open Project_ and navigate to the "_HelpProj.shfbproj_" file.
3. In the _Documentation_ menu, select _Build Project_.

While building, some warnings of missing types in other assemblies may occur but you can ignore these.
Once finished, you should see "Build completed successfully" in the last line.