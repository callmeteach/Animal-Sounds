# Animal-Sounds
QR Codes for Animal Sounds
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Animal & Bird Sounds</title>
  <style>
    body{font-family:system-ui,Arial;display:flex;flex-direction:column;align-items:center;gap:14px;padding:24px;background:#f9fafb}
    h1{margin:0}
    #bigPlay{font-size:18px;padding:12px 20px;border-radius:12px;border:none;cursor:pointer;box-shadow:0 6px 18px rgba(0,0,0,0.12)}
    .sound-btn{margin:6px;padding:10px 14px;border-radius:8px;border:1px solid #ccc;background:#fff;cursor:pointer;transition:background 0.2s}
    .sound-btn:hover{background:#f0f0f0}
    #buttons{display:flex;flex-wrap:wrap;gap:10px;justify-content:center;}
    p.small{font-size:0.9rem;color:#444;max-width:640px;text-align:center}
    footer{font-size:0.8rem;color:#666;margin-top:20px}
  </style>
</head>
<body>
  <h1>Animal & Bird Sounds</h1>
  <p class="small">Tap the play button once if sound doesn’t start automatically. You can also pick any sound below.</p>

  <button id="bigPlay">▶ Play All Sounds</button>

  <div id="buttons"></div>

  <audio id="player" controls playsinline preload="auto" style="width:100%;max-width:520px"></audio>

<script>
/* === Files available in /sounds/ folder === */
const fileNames = ['sparrow.mp3','lion.mp3','parrot.mp3'];
const basePath = 'sounds/';
/* ========================================== */

const player = document.getElementById('player');
const buttons = document.getElementById('buttons');
const bigPlay = document.getElementById('bigPlay');

let idx = 0;

// Create one button per sound
fileNames.forEach((f,i) => {
  const btn = document.createElement('button');
  btn.className = 'sound-btn';
  btn.textContent = f.replace(/\.[^/.]+$/,"").replace(/[-_]/g,' ');
  btn.addEventListener('click', () => {
    idx = i;
    player.src = basePath + f;
    player.play().catch(()=>{/*autoplay blocked*/});
    bigPlay.style.display = 'none';
  });
  buttons.appendChild(btn);
});

// Try autoplay on load
window.addEventListener('load', async () => {
  player.src = basePath + fileNames[idx];
  try {
    await player.play();
    bigPlay.style.display = 'none';
  } catch (e) {
    bigPlay.style.display = 'inline-block';
  }
});

// Big Play button: plays first sound and cycles
bigPlay.addEventListener('click', async () => {
  player.src = basePath + fileNames[idx];
  try {
    await player.play();
    bigPlay.style.display = 'none';
  } catch (e) {
    alert('Tap the small play icon to start playback');
  }
});

// When one ends, go to next automatically
player.addEventListener('ended', async () => {
  idx = (idx + 1) % fileNames.length;
  player.src = basePath + fileNames[idx];
  try { await player.play(); } catch(e){ bigPlay.style.display = 'inline-block'; }
});
</script>

<footer>Made for school project | Scan QR to listen</footer>
</body>
</html>
