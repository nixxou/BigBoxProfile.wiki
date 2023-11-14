Let's start with the basics with a simple PauseMenu html page : 
[helloworld.zip](https://github.com/nixxou/BigBoxProfile/files/13355448/helloworld.zip)

- Your html files must be stored in %appdata%\BigBoxProfile\html
- The browser will not be able to fetch files outside this directory


```
<html>
	<head>
		<script id="reset" type="text/plain">{{reset}}</script>
		<script id="exit" type="text/plain">{{exit}}</script>
		<title>Game Menu</title>
	</head>
	<body>
	<script>
	if (document.getElementById("reset").innerHTML == "{{" + "reset" + "}}") document.getElementById("reset").innerHTML = "";
	if (document.getElementById("exit").innerHTML == "{{" + "exit" + "}}") document.getElementById("exit").innerHTML = "";
	var resetAHK = document.getElementById("reset").innerHTML;
	var exitAHK = document.getElementById("exit").innerHTML;
	
	function b64EncodeUnicode(str) {
		const uriEncoding = encodeURIComponent(str).replace(/%([0-9A-F]{2})/g, function(match, p1) {
			return String.fromCharCode(parseInt(p1, 16));
		});
		return btoa(uriEncoding);
	}

	function execAhkAndClose(chaineEnBase64){
		window.open("ahk:" + chaineEnBase64, '_blank');
	}

	function send_ahk(code){
		var chaineEnBase64 = b64EncodeUnicode(code);
		var xhr = new XMLHttpRequest();
		xhr.open('GET', 'ahk.get?' + chaineEnBase64, false);
		xhr.send();
		if (xhr.status === 200) {
			return xhr.responseText;
		} else {
			return "";
		}
	}

	function demoListDir(){
		let ahkCode = `
			result := ""
			Loop, Files, C:\\*
			{
				result := result . A_LoopFileName . "\`n"
			}
			returnvalue := result
		`
		document.getElementById("result").innerHTML = send_ahk(ahkCode);
	}
	</script>
	
	<input type="button" onclick="execAhkAndClose(b64EncodeUnicode(resetAHK));" value="Reset Game">
	<input type="button" onclick="execAhkAndClose(b64EncodeUnicode(exitAHK));" value="Exit Game">
	<input type="button" onclick="demoListDir()" value="List Files in C">
	<hr>
	<div id="result"></div>
	</body>
</html>
```


```
<script id="reset" type="text/plain">{{reset}}</script>
<script id="exit" type="text/plain">{{exit}}</script>
```
We will see later how to configure BigBoxProfile to replace {{reset}} and {{exit}} by their AHK code. So, for now, remember than those two string will be replaced by ahk code.


```
<input type="button" onclick="execAhkAndClose(b64EncodeUnicode(resetAHK));" value="Reset Game">
<input type="button" onclick="execAhkAndClose(b64EncodeUnicode(exitAHK));" value="Exit Game">
<input type="button" onclick="demoListDir()" value="List Files in C">
```
We have three buttons : Reset Game, Exit Game, List Files in C
The first two, close the pause menu and execute an ahk code. For exemple, to reset game maybe use F3 ?
The third one is different, it will not close the pause menu, but it will get a value from ahk code and write it on the html file.


So, let's start with that : 
execAhkAndClose(b64EncodeUnicode(resetAHK));
resetAHK contains the data inside {{reset}}
It's encoded in base64
and then send though a : window.open("ahk:" + chaineEnBase64, '_blank');
Opening a blank http link to ahk: will close the pause menu and execute the code after the colon, the code must be encoded in base64.

Now, let's check the third button. A common usecase with that is for exemple to check the list of savestates to display them.
```
	function send_ahk(code){
		var chaineEnBase64 = b64EncodeUnicode(code);
		var xhr = new XMLHttpRequest();
		xhr.open('GET', 'ahk.get?' + chaineEnBase64, false);
		xhr.send();
		if (xhr.status === 200) {
			return xhr.responseText;
		} else {
			return "";
		}
	}

	function demoListDir(){
		let ahkCode = `
			result := ""
			Loop, Files, C:\\*
			{
				result := result . A_LoopFileName . "\`n"
			}
			returnvalue := result
		`
		document.getElementById("result").innerHTML = send_ahk(ahkCode);
	}
```

Ajax GET call on ahk.get? will execute code, the return value is always contained in the ahk variable "returnvalue"

Now, let's see the configuration of the module in BigBoxProfile :
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/2bdf23f0-f671-498f-8f0d-c5425cce97b6)

So, my pause menu is binded to my Z key. On the right you can see i have two "variables" {{reset}} and {{exit}}. Those two will be search & replace inside the html code prior to display.

If you click on manage variable, you get that :
![image](https://github.com/nixxou/BigBoxProfile/assets/45721836/204a9415-9535-4c1b-a01c-e8b3b6d21f5f)

So here, you create variables and you configure by what they will be replace
Here, i want to always match, so i use (.+) on the command line, and i directly set the value in the Replace With.

But you can imagine more complex stuff.
For exemple, if i make a {{StartupExe}} with cmdline as source, ```(.*?)(?:[\\/])?([^\\/]+)(\.exe)(.*)``` as regex and \2\3 in ReplaceWith.
In my html code {{StartupExe}} will be replaced by the executable name of my emulator.

Instead of command line as source, a frequent use case is to use arg. Typically, you want to have other modules to add dummy arguments, like for exemple --lightgun if your lightgun is plugged and have a variable that show something different if the lightgun is on or off.

I advise you to first try and test the helloworld and experiment on it.

If something went wrong, you can : 
- check the "show dev tools" checkbox. Now the dev tools will probably popup under your pose menu, so you have to alt tab to it and Win+Left to move it to an other screen.
- right click on the pause menu and show source
- check the "Execute AHK from Autohotkey.exe" checkbox, add a MsgBox on your ahk code, execute it and when the popup show, go into %tmp% folder and look for a recent ahk file, copy the content and check if the code is working.






