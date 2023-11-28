This one is mostly based on my model 2 version, so read this configuration first, i will not go in details on things i already cover

For this one, i don't need specific control for arcadepad or wheel, and since my wheel is xinput it will use the same controls than my gamepad.

For the gamepad, i use those config : 
https://forums.launchbox-app.com/files/file/3857-sega-model-3-supermodel-git-everything-pre-configured-inc-controls-for-pc-controller-mouse-light-guns-test-menus-configured-free-play-all-games-in-english-2-player-mouse-support-audio-adjusted-layout-imagesthe-whole-9-yards/
I will keep all gamepad image (the controller layout) inside a subdirectory called gamepad-img.

I also keep Siden-made bezel for lightgun games inside a subdirectory called bezel.
Thoses are just for siden games, other than that, i use the Widescreen hack that work really well with this emulator and give a true anamorphic widescreen image.

I will also have a subdirectory called lightgun, with a copy of the emulator dedicated to lightgun games.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/51d0a6f7-e3fb-4288-b314-48c8d2083b3f)

1 - HidDeviceDetector : Detect if a lightgun is plugged on usb, if yes, add an argument that will start with --lightgun1
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/4b269183-59c8-48c7-ac9b-f0c6912a5d6f)


2- ExecuteAHK

Here, i check if i have a bezel for this game, if i have a bezel, i add --gungame argument. If my lightgun is plugged (--lightgun1 set by the previous module) and it's a gun game (--gungame), i add a --uselightgun argument.
I copy the bezel (i actually create a symbolic link) to reshade-shaders\Textures\bezel1.png to use it in a reshade shader.

And a copy the gamepad image if i have one to %appdata%\BigBoxProfile\html\tmp\gamepad.jpg

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/19e2903c-d2ad-48df-82b7-83c93762eb64)

```
#includeargs
romTitle := OriginalArgs[OriginalArgs.Length()]
SplitPath, romTitle, , , , romTitle,
gungame := false
lightgunPlugged := false


ExePath := Args[0]
SplitPath, ExePath, exeEmulator, dirEmulator
BezelImg = %dirEmulator%\bezel\%romTitle%.png
if (FileExist(BezelImg)){
    gungame := true
    Args.InsertAt(1,"--gungame")
}


for index, value in Args {
    if (value == "--gungame"){
        gungame := true
    }
    if InStr(value, "--lightgun1"){
        lightgunPlugged := true
    }
}

emulatorExtraPath := ""
if(emulatorExtraPath == "" && gungame && lightgunPlugged){
	emulatorExtraPath := "lightgun"
	Args.InsertAt(1,"--uselightgun")
}

NewPath = %dirEmulator%\%emulatorExtraPath%\%exeEmulator%
NewDir = %dirEmulator%\%emulatorExtraPath%
;Args[0] := NewPath

GamepadImg = %NewDir%\gamepad-img\%romTitle%.jpg
GamepadDest = %A_AppData%\BigBoxProfile\html\tmp\gamepad.jpg
if (FileExist(GamepadDest)) {
    FileDelete, %GamepadDest%
    Sleep, 100
}
if (FileExist(GamepadImg)){
	;FileCopy, %GamepadImg%, %GamepadDest%, 1
                CreateSymbolicLink(GamepadDest, GamepadImg)
	Args.InsertAt(1,"--havegamepadimg")
}

BezelDest = %dirEmulator%\%emulatorExtraPath%\reshade-shaders\Textures\bezel1.png
if (FileExist(BezelDest)) {
    FileDelete, %BezelDest%
    Sleep, 100
}
if (FileExist(BezelImg)){
	;FileCopy, %BezelImg%, %BezelDest%, 1
                CreateSymbolicLink(BezelDest, BezelImg)
}

CreateSymbolicLink(Link, Target)
{
	if (FileExist(Link)) {
		ErrorLevel := -1
		return false ; Link already exists
	}
	attributes := FileExist(Target)
	if (!attributes) {
		ErrorLevel := -2
		return false ; Target doesn't exists
	}
	if (SubStr(Link, 2, 1) = ":")
		Link := "\\?\" Link
	loop Files, % Target, DF
		Target := A_LoopFileLongPath
	Target := "\\?\" Target
	isDir := !!InStr(attributes, "D")
	DllCall("Kernel32\CreateSymbolicLink", "Ptr",&Link, "Ptr",&Target, "Int",isDir)
	ErrorLevel := !FileExist(Link)
	return !ErrorLevel
}
```

3- Execute AHK

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/8c6bbeb5-77f3-4f01-8070-e2a9f81ef33b)

Simple
If i have a lightgun plugged and it's a gungame, run Siden software.
On exit, kill the emulator and the sinden software.

4- Change Exe
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/6394b572-32c5-45cf-a0a6-125d8234b350)

5- Pause menu
It's the same than model2, so go check here.
The only thing to know, is that i had to disable fullscreen for it to work (but using the same resolution than my screen you get a borderless window anyway)

6- Multiconfig replace
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/e275d75f-bc3f-47d4-87c3-4cc243aba968)
Set default value for lightgun, because i can change this if i play swtrilogy.

7- SupermodelFixSiden
This module allow to reassign mouse index in the configuration file
Here, it's a specific usecase for swtrilogy.
On the config side, i added : 
InputAnalogJoyX = "GUN1_XAXIS_INV"
InputAnalogJoyY = "GUN1_YAXIS_INV"

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/3d952a84-e899-4b08-b083-38a754a3782b)

8- SupermodelFixSiden
The normal one for other games

9- Replace
I made sure to clear temporary arguments.
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/f1766d91-8711-4cd5-bcb6-064c08da32e9)
