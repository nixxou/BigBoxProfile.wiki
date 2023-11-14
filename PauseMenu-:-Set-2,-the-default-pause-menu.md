Can be downloaded here : [default.zip](https://github.com/nixxou/BigBoxProfile/files/13356116/default.zip)

So, before i start, yes, i know, it's badly written, feel free to make something better if you are willing too.
If you read this page, i assume you have already read the first wiki page about the pause menu.

```
    <script id="jsonGameData" type="text/plain">{{GAMEDATA}}</script>
    <script id="jsonArgsData" type="text/plain">{{ARGSDATA}}</script>
    <script id="jsonVolumeData" type="text/plain">{{VOLUMEINFO}}</script>	
    <script id="loadState" type="text/plain">{{loadstate}}</script>
    <script id="saveState" type="text/plain">{{saveState}}</script>
    <script id="reset" type="text/plain">{{reset}}</script>
    <script id="swapDiscs" type="text/plain">{{swapDiscs}}</script>
    <script id="exit" type="text/plain">{{exit}}</script>
```
Ok, so like before, those content will be overwritten by bigboxprofile before displaying the html if you have setup the variables.
There is 3 specials variables here : {{GAMEDATA}} {{ARGSDATA}} and {{VOLUMEINFO}}
The first two will be replaced if you check : 
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/0ba0dd86-c9df-4273-b0b4-1a0abc2b0d28)

{{GAMEDATA}} will contains json metadata about the game, it will need a Launchbox plugin to work : https://github.com/nixxou/BigBoxProfile/releases/download/V2.0/BigBoxProfileCompanion.zip

An exemple : 
```
<script id="jsonGameData" type="text/plain">{
  "Title": "Last Bronx",
  "Platform": "Sega Model 2",
  "GameApplicationPath": "J:\\sf_POOL_JEUX\\arcade\\m2emu1.1a\\lastbrnx.zip",
  "EmulatorApplicationPath": "I:\\LaunchBox\\Emulators\\m2emulator\\emulator_multicpu.exe",
  "GameCommandLine": "",
  "EmulatorCommandLine": "",
  "EmulatorPlatformCommandLine": "",
  "BackgroundImagePath": "",
  "ClearLogoImagePath": "I:\\LaunchBox\\Images\\Sega Model 2\\Clear Logo\\Last Bronx-01.png",
  "FrontImagePath": "I:\\LaunchBox\\Images\\Sega Model 2\\Advertisement Flyer - Front\\North America\\Last Bronx-01.jpg",
  "ManualPath": "",
  "VideoPath": "I:\\LaunchBox\\Videos\\Sega Model 2\\Last Bronx-01.mp4",
  "ScreenshotImagePath": "I:\\LaunchBox\\Images\\Sega Model 2\\Screenshot - Game Title\\Last Bronx-01.png",
  "ReleaseDateFormated": "janv. 01 1996",
  "ReleaseDate": "",
  "ClearLogoImagesFolder": "",
  "MusicFolder": "",
  "Cart3DImagePath": "",
  "CartFrontImagePath": "",
  "Box3DImagePath": "I:\\LaunchBox\\Images\\Sega Model 2\\Box - 3D\\North America\\Last Bronx-01.png",
  "RootFolder": "",
  "BezelImagePath": "",
  "PlatformBackgroundImagePath": "",
  "PlatformClearLogo": "I:\\LaunchBox\\Images\\Platforms\\Sega Model 2\\Clear Logo\\Sega Model 2.png",
  "CustomFields": {}
}</script>
```

{{ARGSDATA}}
This one do not depend on Launchbox, it will show a json data about the arguments used to call your emulator.
It will show both the original arguments and the modified one (if you use some module prior to your pausemenu module to alter commands)

Here an exemple : 
```
<script id="jsonArgsData" type="text/plain">{
  "Args": [
    "I:\\LaunchBox\\Emulators\\m2emulator\\gamepad\\emulator_multicpu.exe",
    "--havegamepadimg",
    "--usegamepad",
    "lastbrnx"
  ],
  "OriginalArgs": [
    "I:\\LaunchBox\\Emulators\\m2emulator\\emulator_multicpu.exe",
    "lastbrnx"
  ],
  "RomFilePath": "J:\\sf_POOL_JEUX\\arcade\\m2emu1.1a\\lastbrnx.zip",
  "RomFileName": "lastbrnx.zip",
  "RomFileNameWithoutExt": "lastbrnx",
  "RomFileDir": "J:\\sf_POOL_JEUX\\arcade\\m2emu1.1a",
  "EmulatorFilePath": "I:\\LaunchBox\\Emulators\\m2emulator\\gamepad\\emulator_multicpu.exe",
  "EmulatorFileName": "emulator_multicpu.exe",
  "EmulatorNameWithoutExt": "emulator_multicpu",
  "EmulatorFileDir": "I:\\LaunchBox\\Emulators\\m2emulator\\gamepad"
}</script>
```

{{VOLUMEINFO}} will contain info about the volume of either your app or your global volume if you choose something else than no in the Control Volume : 
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/5621eed1-b72f-464a-ae05-2287f86496ef)

```
<script id="jsonVolumeData" type="text/plain">{
  "controlType": "App",
  "currentVolume": "10"
}</script>
```

Then you have this part : 
```
    <div style="text-align:center;">
      <img style="max-width:25vw;" id="clearlogo" src="clearlogo.png">
      <h1 id="gametitle" style="text-align:center;font-size: 4vw;font-family: Audiowide;color:white;-webkit-text-stroke: 2px #000;padding-bottom:3vw;">DumyMenu</h1>
      <div id="menu">
        <ul class="threeD-button-set">
          <li>
            <a tabindex="0" type="button" href="javascript:testAhk();" class="button">Option 1</a>
          </li>
          <li>
            <a tabindex="-1" type="button" href="javascript:createSubmenu();" class="button">Option 2</a>
          </li>
          <li>
            <a tabindex="-1" type="button" href="javascript:void(0);" class="button">Option 3</a>
          </li>
        </ul>
      </div>
```
Don't mind it, it's a demo menu, but it will be replaced in the javascript code bellow.

Then you will find this : 
```
	//Create Menu
    const submenu = document.createElement('ul');
    submenu.classList.add('threeD-button-set'); // Ajoute une classe au sous-menu
    // Crée trois nouveaux éléments li pour le sous-menu
    const li = document.createElement('li');
    const a = document.createElement('a');
    a.setAttribute('tabindex', '-1');
    a.setAttribute('type', 'button');
    a.setAttribute('href', 'javascript:execAhkAndClose("");');
    a.textContent = 'Resume Game';
    a.classList.add('button'); // Ajoute une classe au lien
    li.appendChild(a);
    submenu.appendChild(li);
    if (haveManual) {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:openPDFViewer(\'../manual.pdf\');');
      a.textContent = 'View Manual';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    var loadStateAHK = document.getElementById("loadState").innerHTML;
    if (loadStateAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(loadStateAHK) + '");');
      a.textContent = 'Load State';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    var saveStateAHK = document.getElementById("saveState").innerHTML;
    if (saveStateAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(saveStateAHK) + '");');
      a.textContent = 'Save State';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    var swapDiscsAHK = document.getElementById("swapDiscs").innerHTML;
    if (swapDiscsAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(swapDiscsAHK) + '");');
      a.textContent = 'Swap Discs';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    var resetAHK = document.getElementById("reset").innerHTML;
    if (resetAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(resetAHK) + '");');
      a.textContent = 'Reset';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    var exitAHK = document.getElementById("exit").innerHTML;
    if (exitAHK != "") {
      const li = document.createElement('li');
      const a = document.createElement('a');
      a.setAttribute('tabindex', '-1');
      a.setAttribute('type', 'button');
      a.setAttribute('href', 'javascript:execAhkAndClose("'+ b64EncodeUnicode(exitAHK) + '");');
      a.textContent = 'Exit';
      a.classList.add('button'); // Ajoute une classe au lien
      li.appendChild(a);
      submenu.appendChild(li);
    }
    const buttonSet = document.querySelector('#menu');
    if (buttonSet) {
      menuOriginal = buttonSet.innerHTML;
      buttonSet.innerHTML = ''; // Supprime les éléments existants
      buttonSet.appendChild(submenu); // Ajoute le sous-menu
      const firstButton = buttonSet.querySelector('a');
      //if (firstButton) {
      //activate(firstButton);
      // }
    }
```

That's your menu. With the stuff you read on the "Pause Menu Step 1" wiki page, it should not be too hard to figure out how that works.

Bellow that, you have a bunch of code to manage multiple things, like the keybinds, the gamepad, the pdf viewer ...

I just need to highlight something here : 
```
	function execAhkAndClose(chaineEnBase64){
		if(haveVolumeInfo){
			window.open("ahk"+ volumevalue +":" + chaineEnBase64, '_blank');
		}
		else{
			window.open("ahk:" + chaineEnBase64, '_blank');
		}
	}
```
So, previously, i told you that you can close the pause menu and run ahk code with a called to a new _blank page on ahk:<yourbase64code>
But if you have selected something in the audio volume combo box in bigboxprofile, you can also pass ahk:<volume>:<yourbase64code>

If you don't rewrite the whole default.html, and just alter the menu, you should not need to tamper with this, it works just fine. Left and Righ on your keyboard and gamepad alter the volume and once you select an action, it will pass the new volume value along the way.

