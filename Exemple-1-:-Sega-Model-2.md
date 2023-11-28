This one is not too complicated and a good way to start.

[![Watch the video](https://github.com/nixxou/BigBoxProfile/assets/45721836/79446045-7c00-4670-bd61-6869afc5e653)](https://youtu.be/RVfxLRKOn0Y)


## Expectations : 

I want to use differents configs depending on the devices plugged on usb (or wireless). Like my keys on gamepad are not totally the same than my wheel.
I also want a dedicated config if i use my siden gun for the lightgun games and use demulshooter.

For the pause Menu, i don't need much, load/save savestate seems to crash on my PC, i just need to be able to : 
- Adjust the volume
- Reset/Exit the game
- Toogle Reshade On/Off
- Have an option to go to the system menu and when i do so, reconfigure my controller to bind L1,R1 to Test/Service and Triangle to restore my previous config, that way, i can go into service and edit them on my gamepad without having to bind keys for normal use.
- Show the controls if i'm using gamepad

When i use my gamepad, i want to use this awesome preconfigured pack : 
https://forums.launchbox-app.com/files/file/3926-sega-model-2-emulator-everything-pre-configured-inc-controls-for-pc-controller-mouse-light-guns-test-menus-configured-analogue-inputs-calibrated-free-play-all-games-in-english-2-player-mouse-support-no-screen-flash/

But if i use my arcade stick or my wheel (if they are connected/plugged on usb) i would like to use a different key config. For those two, i will still use the gamepad config as base since both are xinput, but i should be able to modify them.

**How to configure : **

Preparation : 

DemulShooter is configured. https://github.com/argonlefou/DemulShooter/wiki/Model2

For my Siden Lightgun, i use this custom build that allow profile, and i have one for model2 : 
https://www.reddit.com/r/cade/comments/16z24o3/my_custom_build_of_the_siden_lightgun_driver_app/

Inside emulator.ini, i edited the resolution.
inside my m2emulator folder, i make 4 subfolder, each with a copy of the emulator : gamepad, lightgun, arcade, wheel
I extracted the Warped Polygon pack on gamepad, arcade and wheel. Inside each subfolder, controller config images from the pack are extracted into a gamepad-img folder.

My arcade stick and wheel are Xinput, so most of the controls works, but i have to make adjustment for some games. (like i don't have right joysticks on those controllers)
The lightgun will use a totally different configurations.

I use launchbox to play my games, so i directly modified lightgun games and added --gungame as extra parameters and drive games with --drivegame
Instead of editing game one by one in launchbox, i added a copy of my emulator named Model2-lightgun-NOUAC
The NOUAC part of the name will be used by the disable UAC plugin to temporary disable UAC, because i need admin rights to launch DemulShooter.
https://forums.launchbox-app.com/files/file/4445-disable-uac-plugin/

For my lightgun config, i use this reshade shader to show the white borders : 
[reshadelightgunbezel.zip](https://github.com/nixxou/BigBoxProfile/files/13361499/reshadelightgunbezel.zip)

BigBoxProfile Setup : 

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/0600d7b6-2ac1-413d-b360-a94a48ff9a5f)
This is the emulator configuration summary

The first module HIDDeiceDetector will detect my devices and add some command line depending of the stuff i have.
If my wheel is plugged, it will add --wheel=on, if my arcade stick is plugged, it will add --arcadestick=on, if my lightgun is plugged : --lightgun1=on

The second module is an AHK script that modify the command running.
If i have both --lightgun1=on and --gungame, it will add a parameter --uselightgun
If i have both --wheel=on and --drivegame, it will add --usewheel
If i have --arcadestick=on and none of the options above match, it will add --usearcade
Otherwise, it will add --usegamepad
It wil also copy the gamepad image from the gamepad-img folder to %A_AppData%\BigBoxProfile\html\tmp\gamepad.jpg

The third module is ahk code that execute before and after the game.
Before, if --uselightgun parameter is set, it start my Siden driver soft, and DemulShooter.
After, it kill the emulator, siden soft and demulshooter process.

Then i have 4 changeExe module, that will change path according to command line arguments.
For exemple, call to  m2emulator\emulator_multicpu.exe will be redirected to m2emulator\lightgun\emulator_multicpu.exe if i have --uselightgun

Next, i have the pause menu.

After that, a changeDisposition module that switch my monitor to 1080p for the gamepad config of gungame

And finaly, a Replace folder that clean those extra commands line parameter that i added so the emulator don't receive them.

**First Module : HidDeviceDetector**
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/16de4bcf-2e6e-4967-b020-a7019ccc1a7e)

For the lightgun i match any line that contains SidenLightgun on the HIDSharp list. It show actually two times because my sidengun also work in joystick mode, but since the Max match is 1, i only get one result.
If i were to use two siden gun, i would use more precise match based on the guid path.

For the Arcade stick, i match on XINPUT([0-9])<>ArcadeStick on the Xinput list
For the wheel, i match on XINPUT([0-9])<>Wheel on the xinput list.

With that set, i should receive extra parameters when my devices are plugged.

**Second Module : Execute AHK**
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/d26df5d3-7847-48af-8791-623d9f50e597)

Code : 
```
#includeargs
romTitle := OriginalArgs[OriginalArgs.Length()]
gungame := false
drivegame := false
wheelPlugged := false
lightgunPlugged := false
arcadestickPlugged := false


for index, value in Args {
    if (value == "--gungame"){
        gungame := true
    }
    if (value == "--drivegame"){
        drivegame := true
    }
    if InStr(value, "--wheel="){
        wheelPlugged := true
    }
    if InStr(value, "--lightgun1"){
        lightgunPlugged := true
    }
    if InStr(value, "--arcadestick="){
        arcadestickPlugged := true
    }
}

emulatorExtraPath := ""
if(emulatorExtraPath == "" && gungame && lightgunPlugged){
	emulatorExtraPath := "lightgun"
	Args.InsertAt(1,"--uselightgun")
}
if(emulatorExtraPath == "" && drivegame && wheelPlugged){
	emulatorExtraPath := "wheel"
	Args.InsertAt(1,"--usewheel")
}
if(emulatorExtraPath == "" && arcadestickPlugged){
	emulatorExtraPath := "arcade"
	Args.InsertAt(1,"--usearcade")
}
if(emulatorExtraPath == ""){
	emulatorExtraPath := "gamepad"
	Args.InsertAt(1,"--usegamepad")
}

if(emulatorExtraPath == "gamepad" && gungame){
	Args.InsertAt(1,"--force1080p")
}


ExePath := Args[0]
SplitPath, ExePath, exeEmulator, dirEmulator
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
	FileCopy, %GamepadImg%, %GamepadDest%, 1
	Args.InsertAt(1,"--havegamepadimg")
}
```

#includeargs on top of an ahk script will include code related to command arguments.
You can use two Arrays, Args and OriginalArgs.
OriginalArgs is the original arguments list.
Args is the arguments list modified by BigboxUtils

Outside of that, the script should be easy to understand.
If i have both --lightgun1=on and --gungame, it will add a parameter --uselightgun
If i have both --wheel=on and --drivegame, it will add --usewheel
If i have --arcadestick=on and none of the options above match, it will add --usearcade
Otherwise, it will add --usegamepad
It wil also copy the gamepad image from the gamepad-img folder to %A_AppData%\BigBoxProfile\html\tmp\gamepad.jpg

About the commented line here ```;Args[0] := NewPath```
Initially i wanted to assign the new exe path from the ahk script, but the issue with that is that does not change the Working folder of the exe files, and this emulator needs to be called from his working folder, so i commented and use the changeExe module later.

**Third Module : Ahk Execute**

An other one, this time not to alter the command line, but to launch and kill third party tools.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/5ebe109c-306f-4f61-96db-42b0edb36a28)

Execute before code : 
```
#includeargs
romTitle := OriginalArgs[OriginalArgs.Length()]
uselightgun := false
usewheel := false
usearcade := false
usegamepad := false

for index, value in Args {
    if (value == "--uselightgun"){
        uselightgun := true
    }
    if (value == "--usewheel"){
        usewheel := true
    }
    if (value == "--usearcade"){
        usearcade := true
    }
    if (value == "--usegamepad"){
        usegamepad := true
    }
}

if(uselightgun){
    Run, I:\LaunchBox\Emulators\Lighgun\Siden\Lightgun.exe -action "load-config model2.Config", , Min
    Sleep, 1000
    Run, I:\LaunchBox\Emulators\Lighgun\DemulShooter\DemulShooter.exe -target=model2 -rom=%romTitle%, I:\LaunchBox\Emulators\Lighgun\DemulShooter
    Sleep, 1000
}
```

Execute after code : 
```
Process,Close,emulator_multicpu.exe
Process, Close, Lightgun.exe
Run,taskkill /im "emulator_multicpu.exe" /F,,Hide
Run,taskkill /im "DemulShooter.exe" /F,,Hide
```

There is a reason why i used another ahkExecute module instead of using the previous one to add those code : 
The "Execute before" is executed before the "Modify command line (Real)".
When BigboxModule launch a program, it go module by module and for each of them use ExecuteBefore and ModifyReal, and pass the modified arg to the next module. It work like that inside BBprofile code : 
```
foreach (var module in emulator._selectedModules)
{
	if (module.IsConfigured())
	{
		module.ExecuteBefore(Args);
		Args = module.ModifyReal(Args);
	}
}

Execute();

for (int i = emulator._selectedModules.Count - 1; i >= 0; i--)
{
	var module = emulator._selectedModules[i];
	if (module.IsConfigured())
	{
		module.ExecuteAfter(Args);
	}
}
```
So, if i added my code to the first ahkExecute module, the executeBefore will not receive the new arguments like --uselightgun because they will be added later on the ModifyReal function.

To get the last element of the original command line, i use romTitle := OriginalArgs[OriginalArgs.Length()]
I'm not sure why it work, should be romTitle := OriginalArgs[OriginalArgs.Length()-1], but i guess i have some kind of bug, no idea why.
To give an exemple of what replace #includeargs : 

```
Array(items*) {
	items.base := ArrayEx
	return items
}

class ArrayEx
{
	join(sep := ",") {
		for k, v in this {
			out .= sep v
		}
		return SubStr(out, StrLen(sep)+1)
	}
}
returnvalue := ""
Args := []
OriginalArgs := []

Args := []
OriginalArgs := []
arg0=
(
I:\LaunchBox\Emulators\m2emulator\emulator_multicpu.exe
)
Args.Insert(0, arg0)
arg1=
(
--havegamepadimg
)
Args.Insert(1, arg1)
arg2=
(
--usegamepad
)
Args.Insert(2, arg2)
arg3=
(
--drivegame
)
Args.Insert(3, arg3)
arg4=
(
daytona
)
Args.Insert(4, arg4)

originalarg0=
(
I:\LaunchBox\Emulators\m2emulator\emulator_multicpu.exe
)
OriginalArgs.Insert(0, originalarg0)
originalarg1=
(
--drivegame
)
OriginalArgs.Insert(1, originalarg1)
originalarg2=
(
daytona
)
OriginalArgs.Insert(2, originalarg2)
```

Note : I use a custom build of the Siden software with the ability to load profile (so i can make per game or per emulator configuration files).
[SindenLightgunWindowsSoftwareV2.05beta_moddedByNixx-0.3 (1).zip](https://github.com/nixxou/BigBoxProfile/files/13363189/SindenLightgunWindowsSoftwareV2.05beta_moddedByNixx-0.3.1.zip)
If you want to stick with the original program, an other way to do it is to simply have multiple copy of the program.

** 4,5,6,7th module : ChangeExe : **

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/3b907af0-1c8f-488f-8310-71428876484a)
It's simple, it change the exe path according to command line arguments.

** 8th module : ChangeDisposition : **

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/c3d3b91f-3389-4b79-929f-5cef5def2e2f)

When i'm not using my lightgun, i'm using the warped Polygon preconfigured pack, and for lightgun game, it needs to be set as 1080p to be accurate.
So i'm forcing my monitor to change resolution while playing and restore it after the game is close.

To use it, you have to first save a monitor disposition, and that's not something that's done within the configuration of this module.
For that, you have to go here : 
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/0b9cee96-e3ca-4d93-b72c-3a42682f7f17)

Set your monitor to the wanted resolution and save a new preset.

**9th module : The PauseMenu**

Ok, so that's the big one. To fully understand it you need to read the wiki page about the basics of PauseMenu.
Here, i will only cover about what differ from the default.html.

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/8178c2fa-7220-4b37-a0dd-1e886c211880)
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/34585180-762b-4f32-94fd-0bee1102cd2b)

The model2.html (to put alongside the default.html file inside the html folder) : 
[model2.zip](https://github.com/nixxou/BigBoxProfile/files/13363386/model2.zip)

So, i have two extra variables : 
```
name : {{gamepadimg}}
source : Each Argument
Regex : --havegamepadimg
value : yes
fallback : no
```

And 
```
name : {{serviceMode}}
source : cmd line
Regex : (.+)
value : 
Run, schtasks /run /i /tn "DS4TestMode",,Hide
Send, {F2 down}
Sleep, 50
Send, {F2 up}
fallback : 
```

The first one will replace {{gamepadimg}} in my html code by "yes" or "no" if i have a controller image to show up.
The second one, {{serviceMode}}, will be replaced by the AHK code i need to switch to service mode, I change my controller layout with DS4Windows, and i send the key to enter in Service mode.

To change my controller layout, i use a custom program, but you should be able to do it with DS4WindowsCmd.exe ( https://github.com/Ryochan7/DS4Windows/wiki/Command-line-options ) Since it needs admin rights and i'm runing in user mode, i use a preconfigured shreduled task to do the action without admins rights.
So, i do something like DS4Windows.exe -command LoadProfile.1.TestMode
In my test mode profile, i got the keyboard shortcut for Test and Service binded to L1 / L2 and Triangle restore my normal profile.
That way i don't have to remember an extra shortcut or risk to accentaly trigger it. The only way to put my controller in TestMode Profile is to use the option inside the PauseMenu.

As for the html code, let's see what differ from the default.hml : 

```
	<script id="gamepadimg" type="text/plain">{{gamepadimg}}</script>
	<script id="serviceMode" type="text/plain">{{serviceMode}}</script>
```
To store the content of the two new variables

```
.floating-image-controller {
  position: fixed;
  bottom: 0;
  right: 0;
  width: 30%;
  height: 30%;
  border: 2px solid #000;
}
```
A css class for the controller image

```
	if(document.getElementById("gamepadimg").innerHTML == "yes"){
		document.addEventListener('DOMContentLoaded', function() {
		  var img = document.createElement('img');
		  img.src = 'tmp/gamepad.jpg';
		  img.classList.add('floating-image-controller');
		  document.body.appendChild(img);
		});
	}
```
So, if i have the argument --havegamepadimg, {{gamepadimg}} will be replaced by yes in the document id gamepadimg. And it will show the image that was copied on the tmp folder by the first ahk module.

```
    var serviceModeAHK = document.getElementById("serviceMode").innerHTML;
    if (serviceModeAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(serviceModeAHK) + '");');
      a.textContent = 'Service Mode';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }	
	{
	  var switchFs = "\n\nSleep, 100\nSend, {ScrollLock down}\nSleep, 50\nSend, {ScrollLock up}\n";
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(switchFs) + '");');
      a.textContent = 'Toogle Reshade';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
```

Two extra menu options. ScrollLock is my key to toggle Reshade ON/OFF.

**Last module : Replace**
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/a347eb00-fbab-470f-b394-25b700d7d9b3)

You don't want the emulator to receive those extra command line you generated along the way, so i just remove them.
