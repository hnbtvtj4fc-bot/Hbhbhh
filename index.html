<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Valentine</title>

<style>
:root{
  --pink1:#ffd1dc;
  --pink2:#ff8fab;
  --pink3:#ff4d6d;
  --card:#ffffffee;
  --yes:#22c55e;
  --no:#ef4444;
}

*{box-sizing:border-box}

body{
  margin:0;
  min-height:100vh;
  display:grid;
  place-items:center;
  font-family: system-ui, -apple-system, Arial;
  background: radial-gradient(circle at top, var(--pink1), var(--pink2));
  overflow:hidden;
}

/* heart */
.heart{
  width:90px;
  height:90px;
  background:var(--pink3);
  transform:rotate(45deg);
  position:relative;
  margin:0 auto 18px;
  animation:pulse 1.2s infinite;
}
.heart:before,.heart:after{
  content:"";
  width:90px;
  height:90px;
  background:var(--pink3);
  border-radius:50%;
  position:absolute;
}
.heart:before{left:-45px;top:0}
.heart:after{top:-45px;left:0}
@keyframes pulse{
  0%,100%{transform:rotate(45deg) scale(1)}
  50%{transform:rotate(45deg) scale(1.08)}
}

/* card */
.card{
  width:min(720px,94vw);
  background:var(--card);
  border-radius:32px;
  padding:40px 30px;
  text-align:center;
  box-shadow:0 25px 70px rgba(0,0,0,.2);
}

h1{
  margin:0 0 12px;
  font-size:36px;
}

.sub{
  font-weight:800;
  margin-bottom:18px;
}

.buttons{
  display:flex;
  justify-content:space-between;
  margin:22px 0 10px;
}

button{
  padding:14px 28px;
  border-radius:999px;
  border:0;
  font-size:16px;
  font-weight:900;
  cursor:pointer;
}

#yes{
  background:var(--yes);
  color:white;
}

#no{
  background:var(--no);
  color:white;
  position:absolute;
  right:40px;
  top:55%;
  z-index:999;
}

.note{
  font-weight:900;
  margin-top:6px;
}

.video{
  display:none;
  margin-top:22px;
}

video{
  width:100%;
  border-radius:20px;
}
</style>
</head>

<body>

<div class="card">
  <div class="heart"></div>

  <h1>Nour will you be my valentine ?</h1>
  <div class="sub">choose wisely please nono</div>

  <div class="buttons">
    <button id="yes">Yes 💖</button>
    <button id="no" tabindex="-1">No 🙅‍♀️</button>
  </div>

  <div class="note">No is not an option for me🤪</div>

  <div class="video" id="video">
    <video
      src="./video.mp4.MP4"
      controls
      playsinline
      preload="auto">
      Your browser does not support the video tag.
    </video>
  </div>
</div>

<script>
const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");
const videoBox = document.getElementById("video");

/* move NO */
function moveNo(){
  const x = Math.random()*(window.innerWidth-120);
  const y = Math.random()*(window.innerHeight-60);
  noBtn.style.left = x+"px";
  noBtn.style.top = y+"px";
}

["mousemove","touchmove"].forEach(evt=>{
  window.addEventListener(evt,e=>{
    const px = e.touches ? e.touches[0].clientX : e.clientX;
    const py = e.touches ? e.touches[0].clientY : e.clientY;
    const r = noBtn.getBoundingClientRect();
    const cx = r.left + r.width/2;
    const cy = r.top + r.height/2;
    if(Math.hypot(px-cx,py-cy) < 140){
      moveNo();
    }
  },{passive:true});
});

["click","mousedown","touchstart"].forEach(e=>{
  noBtn.addEventListener(e,ev=>{
    ev.preventDefault();
    moveNo();
  });
});

/* YES */
yesBtn.onclick = ()=>{
  const ctx = new (window.AudioContext||window.webkitAudioContext)();
  const o = ctx.createOscillator();
  o.frequency.value = 660;
  o.connect(ctx.destination);
  o.start();
  o.stop(ctx.currentTime+0.15);

  yesBtn.style.display="none";
  noBtn.style.display="none";
  videoBox.style.display="block";
};
</script>

</body>
</html>
