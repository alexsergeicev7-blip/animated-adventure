<!DOCTYPE html>
<html>
<head>
<title>YouTube 02</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{font-family:Arial;background:#111;color:white;text-align:center}
button{padding:10px;margin:5px;font-size:16px}
video{width:90%;max-width:500px;margin-top:10px}
</style>
</head>

<body>

<h1>YouTube 02</h1>

<input type="file" accept="video/*" id="upload">

<br><br>

<video id="player" controls></video>

<br>

<button onclick="playVideo()">▶ Play</button>
<button onclick="pauseVideo()">⏸ Stop</button>

<script>
let player = document.getElementById("player");

document.getElementById("upload").onchange = function(e){
  let file = e.target.files[0];
  let url = URL.createObjectURL(file);
  player.src = url;
};

function playVideo(){
  player.play();
}

function pauseVideo(){
  player.pause();
}
</script>

</body>
</html># animated-adventure
YouTube
