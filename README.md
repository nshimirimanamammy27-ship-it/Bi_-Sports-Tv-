
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#087a43">
<title>BI SPORTS TV</title>

<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
 font-family:Arial,sans-serif;
 background:#0b1018;color:white;
 padding-bottom:75px
}
header{
 background:#087a43;
 padding:17px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 border-bottom:4px solid #ce2028
}
.logo{font-size:23px;font-weight:900}
.logo span{color:#fff}
.live{
 background:#ce2028;
 padding:7px 12px;border-radius:20px;
 font-size:12px;font-weight:bold
}
nav{
 display:flex;overflow-x:auto;
 background:#151e29;padding:12px;gap:10px
}
nav button{
 background:#263444;color:white;
 border:0;padding:11px 17px;
 border-radius:8px;white-space:nowrap
}
nav button.active{background:#087a43}
.container{padding:15px}
h2{font-size:19px;margin:20px 0 13px}
.hero{
 background:linear-gradient(120deg,#087a43,#123b2a);
 padding:22px;border-radius:15px;
 border-left:5px solid #ce2028
}
.hero h1{font-size:25px;margin-bottom:9px}
.hero p{color:#ddd;font-size:13px}
.search{
 width:100%;padding:14px;
 border-radius:9px;border:1px solid #334455;
 background:#172331;color:white;
 margin-top:18px;font-size:15px
}
.match{
 background:#172331;border:1px solid #283747;
 border-radius:13px;padding:16px;
 margin-bottom:13px
}
.match-top{
 display:flex;justify-content:space-between;
 color:#aebdca;font-size:12px;margin-bottom:16px
}
.teams{
 display:flex;justify-content:space-around;
 align-items:center;text-align:center
}
.team{width:38%;font-weight:bold;font-size:14px}
.team small{display:block;color:#aebdca;margin-top:7px}
.score{font-size:23px;font-weight:bold}
.status{color:#e83b45;font-weight:bold}
.section{display:none}
.section.active{display:block}
.competition{
 background:#172331;padding:17px;
 border-radius:10px;margin-bottom:10px
}
.tv{
 background:#172331;padding:20px;
 text-align:center;border-radius:13px
}
.tv button{
 background:#ce2028;color:white;
 padding:13px 24px;border:0;
 border-radius:8px;margin-top:15px
}
footer{
 position:fixed;bottom:0;left:0;right:0;
 background:#151e29;display:flex;
 justify-content:space-around;
 padding:14px 4px;border-top:1px solid #34404b
}
footer button{
 background:none;color:white;border:0;
 font-size:12px
}
footer span{display:block;font-size:19px;margin-bottom:4px}
.empty{color:#aaa;padding:20px;text-align:center}
</style>
</head>

<body>

<header>
 <div class="logo">🇧🇮 BI SPORTS <span>TV</span></div>
 <div class="live">● SPORTS</div>
</header>

<nav>
 <button class="active" onclick="showSection('home',this)">Home</button>
 <button onclick="showSection('football',this)">Football</button>
 <button onclick="showSection('live',this)">Live Scores</button>
 <button onclick="showSection('competitions',this)">Competitions</button>
 <button onclick="showSection('tv',this)">TV</button>
</nav>

<div class="container">

<section id="home" class="section active">
 <div class="hero">
  <h1>BI SPORTS TV 🇧🇮</h1>
  <p>Your World of Football. Live Scores, Results and Sports News.</p>
 </div>

 <input class="search" id="search"
 placeholder="🔎 Search teams or matches..."
 oninput="renderMatches()">

 <h2>⚽ Featured Matches</h2>
 <div id="homeMatches"></div>
</section>

<section id="football" class="section">
 <h2>⚽ Football Matches</h2>
 <div id="footballMatches"></div>
</section>

<section id="live" class="section">
 <h2>🔴 Live Scores</h2>
 <p style="color:#aaa;margin-bottom:15px">
 Live match information will appear here when connected to a sports API.
 </p>
 <div id="liveMatches"></div>
</section>

<section id="competitions" class="section">
 <h2>🏆 Competitions</h2>
 <div class="competition">🏆 Premier League</div>
 <div class="competition">🏆 UEFA Champions League</div>
 <div class="competition">🏆 La Liga</div>
 <div class="competition">🏆 Serie A</div>
 <div class="competition">🏆 Ligue 1</div>
 <div class="competition">🏆 Burundi Primus League</div>
</section>

<section id="tv" class="section">
 <h2>📺 BI SPORTS TV</h2>
 <div class="tv">
  <div style="font-size:55px">📺</div>
  <h2>Live Sports Television</h2>
  <p style="color:#aaa">
   Official sports broadcasts will be available here.
  </p>
  <button onclick="alert('TV streaming will be activated when an authorized stream is connected.')">
   ▶ WATCH TV
  </button>
 </div>
</section>

</div>

<footer>
 <button onclick="showSection('home')"><span>🏠</span>Home</button>
 <button onclick="showSection('football')"><span>⚽</span>Football</button>
 <button onclick="showSection('live')"><span>🔴</span>Scores</button>
 <button onclick="showSection('tv')"><span>📺</span>TV</button>
</footer>

<script>
const matches = [
 {league:"Premier League",home:"Arsenal",away:"Chelsea",score:"VS",status:"UPCOMING"},
 {league:"La Liga",home:"Barcelona",away:"Real Madrid",score:"VS",status:"UPCOMING"},
 {league:"Champions League",home:"PSG",away:"Bayern Munich",score:"VS",status:"UPCOMING"},
 {league:"Serie A",home:"Inter Milan",away:"AC Milan",score:"VS",status:"UPCOMING"},
 {league:"Burundi League",home:"Aigle Noir",away:"Flambeau du Centre",score:"VS",status:"UPCOMING"}
];

function matchCard(m){
 return `<div class="match">
 <div class="match-top">
 <span>${m.league}</span>
 <span class="status">${m.status}</span>
 </div>
 <div class="teams">
 <div class="team">⚽ ${m.home}<small>Home</small></div>
 <div class="score">${m.score}</div>
 <div class="team">⚽ ${m.away}<small>Away</small></div>
 </div>
 </div>`;
}

function renderMatches(){
 const q=(document.getElementById('search')?.value||'').toLowerCase();
 const filtered=matches.filter(m=>
 (m.home+' '+m.away+' '+m.league).toLowerCase().includes(q)
 );
 document.getElementById('homeMatches').innerHTML=
 filtered.length?filtered.map(matchCard).join(''):'<div class="empty">No matches found</div>';
 document.getElementById('footballMatches').innerHTML=
 matches.map(matchCard).join('');
 document.getElementById('liveMatches').innerHTML=
 '<div class="empty">No verified live matches available yet.</div>';
}

function showSection(id,btn){
 document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
 document.getElementById(id).classList.add('active');
 document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
 if(btn)btn.classList.add('active');
}

renderMatches();
</script>

</body>
</html>

