Let's start with the basics with a simple PauseMenu html page : 
[helloworld.zip](https://github.com/nixxou/BigBoxProfile/files/13355448/helloworld.zip)

`

<!DOCTYPE html>
<html lang="en">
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
  
  `