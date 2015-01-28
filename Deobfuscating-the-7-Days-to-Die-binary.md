On this page we will describe how you can deobfuscate the 7 days to die binary.
Get the release that matches your 7 days to die version <https://github.com/DerPopo/deobfuscate-7dtd/releases>.<br /><br />
1. Extract the contents of the release zip into a folder. In this guide we will extract the contents to "_D:\deobfuscate\_".<br />
2. Navigate to the following folder: "_{your-7days-to-die-folder}\7DaysToDie_Data\Managed\_".<br />
3. Copy "_Assembly-CSharp.dll_" <br />
4. Paste the "_Assembly-CSharp.dll_" in the folder of the deobfucator release ("_D:\deobfuscate\_").<br />
<br />
5. Deobfucate the assembly using one of the two options:<br />
5.1. Drag and drop the "_Assembly-CSharp.dll_" on the "_Deobfuscate-Main.exe_" application<br />
5.2. Run the application using the command line:<br />
<br />
The program will show a lot of information, including some errors.<br />
The output should end with this:<br />
`INFO : Saving the new assembly to D:\deobfuscate\Assembly-CSharp.deobf.dll ...`<br />
`INFO : Success.`<br />