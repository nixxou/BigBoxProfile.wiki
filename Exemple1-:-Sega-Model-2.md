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

BigBoxProfile Setup : 

![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/0600d7b6-2ac1-413d-b360-a94a48ff9a5f)
This is the emulator configuration summary
