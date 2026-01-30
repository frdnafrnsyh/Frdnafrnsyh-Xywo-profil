<!DOCTYPE html><html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Fardhan Afriansyah — Dark Minimal</title>
  <style>
    :root{--accent:#ffffff;--soft:#9ca3af;--bg:#050505;--card:#0b0b0b;--line:#1f2933}
    *{box-sizing:border-box}
    html{scroll-behavior:smooth}
    body{margin:0;font-family:'Inter',system-ui,-apple-system,Segoe UI,Tahoma,sans-serif;
      color:#e5e7eb;background:var(--bg);overflow-x:hidden}
    body:before{content:"";position:fixed;inset:0;background-image:radial-gradient(#ffffff10 1px,transparent 1px);
      background-size:3px 3px;opacity:.05;pointer-events:none}header{min-height:100vh;display:grid;place-items:center;text-align:center;padding:90px 20px}
.hero{animation:fade .9s ease}
@keyframes fade{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
.avatar{width:170px;height:170px;border-radius:50%;border:1px solid var(--line);
  object-fit:cover;filter:grayscale(100%);transition:.35s}
.avatar:hover{filter:none;transform:scale(1.05)}
h1{font-size:2.6rem;margin:18px 0 6px;letter-spacing:.3px}
.typing{font-size:1.05rem;color:var(--soft)}

.cta{margin-top:26px}
.btn{display:inline-block;padding:11px 20px;border-radius:999px;border:1px solid var(--line);
  color:#e5e7eb;text-decoration:none;margin:6px;background:transparent;transition:.2s}
.btn.primary{background:#fff;color:#000;border-color:#fff;font-weight:700}
.btn:hover{transform:translateY(-2px)}

section{max-width:960px;margin:auto;padding:70px 20px}
.grid{display:grid;gap:22px}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:26px;
  transform:translateY(24px);opacity:0;transition:.6s}
.card.show{transform:none;opacity:1}
h2{margin:0 0 14px;font-size:1.2rem;color:#f9fafb}
ul{padding-left:18px}
li{margin:8px 0;color:#d1d5db;transition:transform .4s ease, opacity .6s ease;opacity:0;transform:translateX(-20px)}
li.show{opacity:1;transform:translateX(0)}
li:hover{transform:translateX(8px) rotate(-2deg)}
p{color:#d1d5db;line-height:1.6}

.social a{display:inline-block;margin:8px 14px 0 0;color:#e5e7eb;text-decoration:none;
  border-bottom:1px solid transparent;transition:.3s;position:relative}
.social a::after{content:'';position:absolute;left:0;bottom:0;width:0;height:2px;background:#e5e7eb;transition:.3s}
.social a:hover::after{width:100%}
.social a:hover{transform:translateY(-4px) scale(1.05);color:#fff}

footer{text-align:center;padding:30px;color:#9ca3af;font-size:.9rem}
@media (min-width:768px){.grid{grid-template-columns:repeat(2,1fr)}}

  </style>
</head>
<body>
  <audio id="clickSound" preload="auto">
    <source src="https://assets.mixkit.co/sfx/preview/mixkit-select-click-1109.mp3" type="audio/mpeg">
  </audio>  <header>
    <div class="hero">
      <img class="avatar"
Src="https://image2url.com/r2/default/images/1769773143051-45685052-2626-4566-a292-9bdc09084b80.png" alt="Foto Profil" />
      <h1>Fardhan Afriansyah</h1>
      <div class="typing" id="typing"></div>
      <div class="cta">
        <a class="btn primary" href="#about">Explore</a>
        <a class="btn" href="#contact">Contact</a>
      </div>
    </div>
  </header>  <section id="about">
    <div class="grid">
      <div class="card">
        <h2>Status</h2>
        <p>“Pengejar mimpi, bukan opini.”.</p>
      </div>
      <div class="card">
        <h2>Hobi</h2>
        <ul>
          <li>Membaca</li>
          <li>Menulis cerita</li>
          <li>Game</li>
          <li>Fotografi & editing</li>
          <li>football</li>
        </ul>
      </div>
      <div class="card">
        <h2>Proyek</h2>
        <ul>
          <li>Novel Chronicles of the Unpassed Minute</li>
        </ul>
      </div>
      <div class="card" id="contact">
        <h2>Sosial Media</h2>
        <div class="social">
          <a href="https://wa.me/6285166379341" target="_blank">📱 WhatsApp</a>
          <a href="https://www.instagram.com/frdnafrnsyh__?igsh=MTNuZTNqYjQ2cTVmdQ==" target="_blank">📸 Instagram</a>
          <a href="https://tiktok.com/@username" target="_blank">🎵 TikTok</a>
          <a href="https://www.wattpad.com/user/frdnafrnsyh?utm_source=android&utm_medium=link&utm_campaign=invitefriends"
target="_blank">📖 Wattpad</a>
        </div>
      </div>
    </div>
  </section>  <footer>© 2026 — Dark Minimal Black</footer>  <script>
    const snd=document.getElementById('clickSound');
    document.addEventListener('click',e=>{if(e.target.closest('a,.btn')){ snd.currentTime=0; snd.volume=.25; snd.play(); }});

    const words=["Wong","Bayern Munchen","Chronicles of the Unpassed Minute","Gamer"];
    let i=0,j=0,del=false;
    const el=document.getElementById('typing');
    (function type(){const w=words[i];el.textContent=w.slice(0,j);
      if(!del && j++===w.length+10) del=true;
      if(del && j--===0){del=false;i=(i+1)%words.length}
      setTimeout(type,del?60:120);
    })();

    const io=new IntersectionObserver(entries=>{
      entries.forEach(entry=>{
        if(entry.isIntersecting){
          entry.target.classList.add('show');
          entry.target.querySelectorAll('li').forEach((li, idx)=>{
            setTimeout(()=>li.classList.add('show'), idx*150);
          });
        }
      });
    }, {threshold:0.2});

    document.querySelectorAll('.card').forEach(c=>io.observe(c));
  </script></body>
</html>
