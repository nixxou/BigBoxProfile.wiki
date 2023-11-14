![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/e0fb32a4-f4a1-4e3f-a67c-f9a898464569)

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/47d41f6e-cfac-4b87-96c5-539ccf924e9b)
If you need to only show the pause menu if the application have or not have some command line arguments.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/9b5db0c3-599a-42e0-b612-12d327d3cb5b)
Honestly, i only focused on Pause Menu, but if you want to replicate the startup/exit menu of launchbox, you should be able to do it
For that, you will need to configure the autoclose delay : 
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/1462e9a5-e965-48ce-92e7-34a6b1855b28)

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/ddbbc929-3e4a-4248-a753-574b7bd4c30f)
Previously i gave an exemple with the variables {{reset}} and {{exit}}. With this Button, you can select the Emulator.xml inside your Launchbox Data folder and it will generate all basic variables based on what you set up for the launchbox pause menu.
This is totally optional, it's up to you to manually setup your variables if you want to.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/a4f5e32c-ae5e-41a6-8b2e-13d97983935b)
Delay before your PauseMenu hotkey and the display. I don't think i have an use case where i setup anything other than 0.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/7de6fc26-2e4d-47d8-96fe-f889d51d9dde)
Ahk code executed on pause and resume. By default, the pause code will be executed before the browser show up, and the resume after it close, but before the ahk code send with a call to ahk:

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/f0b5f01c-0fe4-4fa5-ae2a-4e9afdce8efa)
Your variables, i probably need a whole other page to detail that.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/82b1d008-b74b-4557-b44c-e78ed33ed18e)
Keyboard and gamepad binding. You can bind key combo.
The gamepad binding is restricted to Xinput1
For the gamepad, you can set a minimum press duration. For exemple, i often set it to L1+Select with two second press, and i check the box to also bind Guide (no delay for this one if it's checked)

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/7766d099-33ca-46eb-ab62-bcf06b5b177e)
Forcefull activation to force the pause menu on top
Pause process Emulation will pause the process.
Delay pause process can have it's use, it will let the process runing for a certain time after the pause menu is displayed.
Use case : for some emulator, if you try to put something on top of them when running on fullscreen, it wont work if the process is pause, so that way you can manage, an other usecase is with savesate selection. When you don't know the filename of the savestate something i often do is to make a savestate on pause (then i can inside the pause menu, check the most recent file in the save state folder), but to do that i have to let the emulator run a little to complete his savestate before pausing.

Execute pause ahk code after shixing the pause menu : Honestly, i don't use that.
Disable sound : Force disable sound, for now, i didn't had to use it, but it's in case the process still make sound while on pause.

 
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/64e46d5d-8f60-4a50-aa31-31cdcdc3d2f5)
Select the monitor where the pause menu show up.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/44debf10-80a9-4720-82c9-4bd303604c8d)
Usefull for debugging

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/d6817a3c-67ce-44e1-addc-d9518f143069)
By default, the ahk code is executed with the autohotkey dll, if you check, it will generate a temp ahk file and execute it with the ahk exe.
I had some issue when executing multiple ahk code with the dll, so i advise you to check to box.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/19b512e7-0e18-463f-880e-1adc19e54196)
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/02ac525c-295b-4c4d-a295-005b1a32a421)
Thoses were already cover previously. It add special variables to get info about the game, the command line arguments and the audio volume.
You need the launchbox companion plugin to get the {{GAMEDATA}} filled

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/88857d4c-ff29-422b-bcbc-40fa9269e11f)
This will only work if special variable is checked.
if i take the background.jpg for exemple, if checked, if your html page display background.jpg and you have a background image set inside launchbox, a call to background.jpg will display it instead of the background.jpg file inside your html folder.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/59ca01dc-0eab-49ec-90a9-a51f03d9feb7)
By default, background.jpg will display the retroarch bezel as a last resort of nothing else match. With this option, it will favor the bezel.










