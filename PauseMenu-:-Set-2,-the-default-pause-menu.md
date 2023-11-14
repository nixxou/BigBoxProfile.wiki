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


