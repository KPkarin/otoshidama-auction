<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>お年玉競り</title>
<style>
  :root{
    --red:#b91c1c; --red-dark:#7f1d1d; --gold:#d4a017; --gold-light:#fef3c7;
    --ink:#292524; --muted:#78716c; --bg:#fff7ed; --card:#ffffff; --line:#e7e5e4;
    --green:#15803d;
  }
  *{box-sizing:border-box}
  body{margin:0;font-family:"Hiragino Kaku Gothic ProN","Noto Sans JP",system-ui,sans-serif;
    background:linear-gradient(180deg,#fef3c7 0,#fff7ed 240px);color:var(--ink)}
  header{background:linear-gradient(135deg,var(--red-dark),var(--red));color:#fff;
    padding:20px 16px;text-align:center;box-shadow:0 2px 10px rgba(0,0,0,.2)}
  header h1{margin:0;font-size:30px;letter-spacing:.12em}
  header .sub{margin-top:6px;font-size:13px;opacity:.92}
  .badge{display:inline-block;margin-top:10px;padding:3px 12px;border-radius:999px;
    background:rgba(255,255,255,.18);border:1px solid rgba(255,255,255,.45);font-size:12px}
  main{max-width:1060px;margin:0 auto;padding:16px;display:grid;gap:16px}
  @media(min-width:860px){main{grid-template-columns:1.5fr 1fr} .wide{grid-column:1/-1}}
  section{background:var(--card);border:1px solid var(--line);border-radius:14px;
    padding:16px;box-shadow:0 1px 4px rgba(0,0,0,.05)}
  h2{margin:0 0 12px;font-size:17px;border-left:5px solid var(--gold);padding-left:9px}
  h3{margin:16px 0 8px;font-size:14px;color:var(--red-dark)}
  .prize-now{text-align:center;padding:14px 8px;background:var(--gold-light);
    border:2px dashed var(--gold);border-radius:12px}
  .prize-now .round{font-size:13px;color:var(--muted);font-weight:700}
  .prize-now .name{font-size:30px;font-weight:800;margin:6px 0;color:var(--red-dark)}
  .prize-now .note{font-size:14px;color:#57534e}
  .bid-now{text-align:center;margin:16px 0 4px}
  .bid-now .amount{font-size:40px;font-weight:800;color:var(--red)}
  .bid-now .who{font-size:15px;color:#44403c}
  .row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
  .row>*{flex:1}
  .row .shrink{flex:0 0 auto}
  input[type=text],input[type=number],textarea{width:100%;padding:10px;border:1px solid #d6d3d1;
    border-radius:9px;font-size:16px;background:#fff}
  textarea{font-family:ui-monospace,monospace;font-size:12px;min-height:110px}
  button{padding:11px 16px;border:0;border-radius:9px;font-size:15px;font-weight:700;
    cursor:pointer;background:#e7e5e4;color:var(--ink)}
  button:hover{filter:brightness(.96)}
  button:disabled{opacity:.45;cursor:not-allowed}
  button.primary{background:var(--red);color:#fff}
  button.gold{background:var(--gold);color:#fff}
  button.green{background:var(--green);color:#fff}
  button.small{padding:6px 10px;font-size:13px}
  table{width:100%;border-collapse:collapse;font-size:14px}
  th,td{padding:8px 6px;border-bottom:1px solid var(--line);text-align:left}
  th{color:var(--muted);font-size:12px}
  td.num,th.num{text-align:right;font-variant-numeric:tabular-nums}
  tr.me{background:#fef9c3;font-weight:700}
  tr.done{color:var(--muted)}
  tr.current{background:var(--gold-light);font-weight:700}
  .msg{min-height:22px;margin-top:10px;font-size:14px;font-weight:700}
  .msg.ok{color:var(--green)} .msg.err{color:var(--red)}
  .hint{font-size:12px;color:var(--muted);line-height:1.6}
  .prize-edit{display:grid;grid-template-columns:34px 1.4fr 1fr;gap:8px;align-items:center;margin-bottom:8px}
  .prize-edit .no{font-weight:800;color:var(--red);text-align:center}
  label{font-size:13px;font-weight:700;color:#44403c;display:block;margin-bottom:5px}
  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:12px}
  .hidden{display:none!important}
  details{margin-top:10px} summary{cursor:pointer;font-weight:700;font-size:14px}
  .history li{margin-bottom:6px;font-size:14px}
  footer{text-align:center;color:var(--muted);font-size:12px;padding:8px 16px 28px;line-height:1.7}
  code{background:#f5f5f4;padding:1px 5px;border-radius:5px}
</style>
</head>
<body>
<header>
  <h1>🧧 お年玉競り</h1>
  <div class="sub">景品は1から順に高価になっていくよ。ポイントは持ち越し＋毎ラウンド加算。後半のために温存するもよし。</div>
  <span class="badge" id="modeBadge">接続中…</span>
</header>

<main>
  <!-- 現在の景品・入札 -->
  <section>
    <h2>現在の景品</h2>
    <div class="prize-now">
      <div class="round" id="roundLabel">準備中</div>
      <div class="name" id="prizeName">—</div>
      <div class="note" id="prizeNote"></div>
    </div>
    <div class="bid-now">
      <div class="who" id="bidWho">まだ入札なし</div>
      <div class="amount" id="bidAmount">0 pt</div>
    </div>

    <div id="joinBox">
      <h3>参加する</h3>
      <div class="row">
        <input type="text" id="nameInput" placeholder="名前を入力" maxlength="20">
        <button class="primary shrink" id="joinBtn">参加</button>
      </div>
      <p class="hint">途中参加でも、初期ポイント＋これまでのラウンド加算分がまとめて付くよ。</p>
    </div>

    <div id="bidBox" class="hidden">
      <h3>入札する（<span id="myName"></span>／残り <span id="myPoints">0</span> pt）</h3>
      <div class="row">
        <input type="number" id="bidInput" min="1" step="1" placeholder="入札額">
        <button class="primary shrink" id="bidBtn">入札！</button>
      </div>
      <div class="row" style="margin-top:8px">
        <button class="small" data-plus="10">現在額+10</button>
        <button class="small" data-plus="50">現在額+50</button>
        <button class="small" data-plus="100">現在額+100</button>
        <button class="small" id="allInBtn">全額</button>
      </div>
    </div>
    <div class="msg" id="msg"></div>
  </section>

  <!-- 参加者・残高 -->
  <section>
    <h2>参加者と残ポイント</h2>
    <table>
      <thead><tr><th>名前</th><th class="num">残ポイント</th><th class="num">落札数</th></tr></thead>
      <tbody id="playersBody"><tr><td colspan="3" class="hint">まだ誰もいないよ</td></tr></tbody>
    </table>
    <h3>落札履歴</h3>
    <ul class="history" id="historyList" style="margin:0;padding-left:20px">
      <li class="hint">まだなし</li>
    </ul>
  </section>

  <!-- 景品一覧 -->
  <section class="wide">
    <h2>景品一覧（1 → 10 の順に競る）</h2>
    <table>
      <thead><tr><th style="width:56px">順番</th><th>景品</th><th>メモ</th><th>結果</th></tr></thead>
      <tbody id="prizesBody"></tbody>
    </table>
  </section>

  <!-- GMパネル -->
  <section class="wide hidden" id="gmPanel">
    <h2>GMパネル</h2>
    <div class="grid2">
      <div>
        <label for="initialInput">初期ポイント（全員）</label>
        <input type="number" id="initialInput" min="0" step="10">
      </div>
      <div>
        <label for="bonusInput">ラウンド進行時の加算ポイント（全員）</label>
        <input type="number" id="bonusInput" min="0" step="10">
      </div>
    </div>
    <h3>景品（1が一番安く、10が一番高価）</h3>
    <div id="prizeEdit"></div>
    <div class="row">
      <button class="gold" id="saveSettingsBtn">設定を保存</button>
      <button class="green" id="startBtn">競り開始（全員に初期ポイント付与）</button>
    </div>
    <div class="row" style="margin-top:8px">
      <button class="primary" id="finalizeBtn">落札確定 → 次の景品へ（全員に加算）</button>
      <button id="resetBtn">リセット（準備中に戻す）</button>
    </div>
    <p class="hint">
      落札確定で、落札者の残ポイントから落札額が引かれて次の景品に進み、全員に加算ポイントが付くよ。
      入札が無いまま確定すると流札になる。最後（10番目）を確定すると終了。
      ポイントの手動調整は参加者表の名前をクリック（GMのみ）。
    </p>

    <details>
      <summary>Firebase設定（マルチ同期用）</summary>
      <p class="hint">
        Firebaseコンソールの <code>firebaseConfig</code> をここに貼って保存すると、このブラウザでは同期モードになるよ。
        ただし参加者全員のブラウザで同期するには、<code>index.html</code> 冒頭の
        <code>FIREBASE_CONFIG</code> に同じ設定を埋め込んで公開するのが本命（README参照）。
        未設定の間はローカルデモモード（同じブラウザのタブ間だけ同期）で動く。
      </p>
      <textarea id="configInput" placeholder='{"apiKey":"...","authDomain":"...","databaseURL":"https://....firebaseio.com","projectId":"...","appId":"..."}'></textarea>
      <div class="row" style="margin-top:8px">
        <button class="small gold" id="saveConfigBtn">設定を保存して再読込</button>
        <button class="small" id="clearConfigBtn">設定を消してデモに戻す</button>
      </div>
    </details>
  </section>
</main>

<footer>
  参加者用URLはそのまま、GMはURL末尾に <code>?gm=1</code> を付けて開いてね。<br>
  部屋を分けたいときは <code>?room=部屋名</code>（GMは <code>?gm=1&amp;room=部屋名</code>）。
</footer>

<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<script>
"use strict";
/* ============================================================
   Firebase設定：マルチ同期する場合はここに自分の firebaseConfig を
   埋め込んでから GitHub Pages に公開してね（README参照）。
   プレースホルダのままならローカルデモモードで動く。
   ============================================================ */
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyCIW-w9rO_Owd2Zj5gNv3fd-myDxthrJnQ",
  authDomain: "otoshidama-2e5ff.firebaseapp.com",
  projectId: "otoshidama-2e5ff",
  storageBucket: "otoshidama-2e5ff.firebasestorage.app",
  messagingSenderId: "316556768755",
  appId: "1:316556768755:web:ee07f369847b667142ce86",
  measurementId: "G-CR31ZJLS9B",
  databaseURL: "https://otoshidama-2e5ff-default-rtdb.asia-southeast1.firebasedatabase.app",

};

const params = new URLSearchParams(location.search);
const IS_GM = params.get("gm") === "1";
const ROOM = (params.get("room") || "otoshidama").replace(/[.#$\[\]\/]/g, "-");
const CONFIG_KEY = "otoshidama_firebase_config";
const PLAYER_KEY = "otoshidama_player_" + ROOM;
const DEMO_KEY = "otoshidama_demo_state_" + ROOM;

const DEFAULT_PRIZES = [
  {name:"景品1（お菓子詰め合わせ）", note:"まずは小手調べ"},
  {name:"景品2（図書カード 1,000円）", note:""},
  {name:"景品3（コンビニギフト 2,000円）", note:""},
  {name:"景品4（ゲーム内課金カード 3,000円）", note:""},
  {name:"景品5（高級お菓子セット）", note:""},
  {name:"景品6（Amazonギフト券 5,000円）", note:""},
  {name:"景品7（ワイヤレスイヤホン）", note:""},
  {name:"景品8（Amazonギフト券 10,000円）", note:""},
  {name:"景品9（人気ゲームソフト）", note:""},
  {name:"景品10（大本命・豪華景品）", note:"最後の大勝負"}
];

function defaultState(){
  return {
    phase:"setup",           // setup | bidding | finished
    round:0,                 // 0始まりの景品インデックス
    prizes:JSON.parse(JSON.stringify(DEFAULT_PRIZES)),
    initialPoints:1000,
    roundBonus:500,
    players:{},              // id -> {name, points, joinedAt}
    currentBid:null,         // {playerId, amount, at}
    results:[],              // {round, prize, winnerId, winnerName, amount}
    updatedAt:Date.now()
  };
}
function normalize(s){
  const d = defaultState();
  if(!s || typeof s !== "object") return d;
  s.prizes = Array.isArray(s.prizes) && s.prizes.length ? s.prizes : d.prizes;
  while(s.prizes.length < 10) s.prizes.push({name:"景品"+(s.prizes.length+1), note:""});
  s.prizes = s.prizes.slice(0,10);
  s.players = s.players || {};
  s.results = Array.isArray(s.results) ? s.results : [];
  s.initialPoints = Number(s.initialPoints) || 0;
  s.roundBonus = Number(s.roundBonus) || 0;
  s.round = Math.min(Math.max(Number(s.round)||0, 0), 9);
  if(!["setup","bidding","finished"].includes(s.phase)) s.phase = "setup";
  return s;
}
const esc = t => String(t ?? "").replace(/[&<>"']/g,
  c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const fmt = n => Number(n||0).toLocaleString("ja-JP");

/* ---------- 保存層：Firebase or ローカルデモ ---------- */
function loadConfig(){
  try{
    const saved = JSON.parse(localStorage.getItem(CONFIG_KEY) || "null");
    if(saved && saved.databaseURL) return saved;
  }catch(e){}
  if(FIREBASE_CONFIG.databaseURL && !FIREBASE_CONFIG.databaseURL.includes("YOUR_PROJECT"))
    return FIREBASE_CONFIG;
  return null;
}
const config = loadConfig();
let state = defaultState();
let dbRef = null;

const store = {
  // mutator(state) が false を返したら変更なし。error文字列を返したら失敗。
  transact(mutator, done){
    if(dbRef){
      let err = null;
      dbRef.transaction(cur => {
        const s = normalize(cur);
        const r = mutator(s);
        if(r === false) return;            // 中止
        if(typeof r === "string"){ err = r; return; }
        s.updatedAt = Date.now();
        return s;
      }, (error, committed) => {
        if(error) done("通信エラー: " + error.message);
        else if(err) done(err);
        else if(!committed) done("競合したみたい。もう一度試してね");
        else done(null);
      });
    }else{
      const s = normalize(JSON.parse(localStorage.getItem(DEMO_KEY) || "null"));
      const r = mutator(s);
      if(typeof r === "string"){ done(r); return; }
      if(r === false){ done("変更なし"); return; }
      s.updatedAt = Date.now();
      localStorage.setItem(DEMO_KEY, JSON.stringify(s));
      state = s; render();
      done(null);
    }
  }
};

function initStore(){
  const badge = document.getElementById("modeBadge");
  if(config && window.firebase){
    try{
      firebase.initializeApp(config);
      dbRef = firebase.database().ref("rooms/" + ROOM);
      badge.textContent = (IS_GM ? "GMモード" : "参加者モード") + "／Firebase同期中（部屋: " + ROOM + "）";
      dbRef.on("value", snap => { state = normalize(snap.val()); render(); },
        err => showMsg("Firebase接続エラー: " + err.message, false));
      return;
    }catch(e){
      showMsg("Firebase初期化に失敗したためデモモードで起動: " + e.message, false);
    }
  }
  badge.textContent = (IS_GM ? "GMモード" : "参加者モード") + "／ローカルデモ（このブラウザ内だけ）";
  state = normalize(JSON.parse(localStorage.getItem(DEMO_KEY) || "null"));
  window.addEventListener("storage", e => {
    if(e.key === DEMO_KEY){ state = normalize(JSON.parse(e.newValue || "null")); render(); }
  });
  render();
}

/* ---------- 自分の参加者ID ---------- */
let myId = localStorage.getItem(PLAYER_KEY) || null;
function ensureMyId(){
  if(!myId){
    myId = "p" + Date.now().toString(36) + Math.random().toString(36).slice(2,8);
    localStorage.setItem(PLAYER_KEY, myId);
  }
  return myId;
}

/* ---------- 表示 ---------- */
const $ = id => document.getElementById(id);
function showMsg(text, ok){
  const m = $("msg");
  m.textContent = text || "";
  m.className = "msg " + (ok ? "ok" : "err");
}
let gmFormDirty = false;

function render(){
  const s = state;
  const prize = s.prizes[s.round];
  if(s.phase === "setup"){
    $("roundLabel").textContent = "準備中（GMの開始待ち）";
    $("prizeName").textContent = "まもなく開始";
    $("prizeNote").textContent = "名前を入れて参加しておいてね";
  }else if(s.phase === "finished"){
    $("roundLabel").textContent = "全10景品 終了";
    $("prizeName").textContent = "🎉 競り終了！";
    $("prizeNote").textContent = "落札履歴を見てね。お疲れさま！";
  }else{
    $("roundLabel").textContent = "第" + (s.round+1) + "景品 / 全10";
    $("prizeName").textContent = prize.name;
    $("prizeNote").textContent = prize.note || "";
  }
  if(s.currentBid && s.phase === "bidding"){
    const w = s.players[s.currentBid.playerId];
    $("bidWho").textContent = "現在最高額：" + (w ? w.name : "？") + " さん";
    $("bidAmount").textContent = fmt(s.currentBid.amount) + " pt";
  }else{
    $("bidWho").textContent = s.phase === "bidding" ? "まだ入札なし" : "—";
    $("bidAmount").textContent = "0 pt";
  }

  const me = myId ? s.players[myId] : null;
  $("joinBox").classList.toggle("hidden", !!me);
  $("bidBox").classList.toggle("hidden", !me);
  if(me){
    $("myName").textContent = me.name;
    $("myPoints").textContent = fmt(me.points);
  }

  // 参加者表（残ポイント順）
  const wins = {};
  s.results.forEach(r => { if(r.winnerId) wins[r.winnerId] = (wins[r.winnerId]||0)+1; });
  const players = Object.entries(s.players)
    .sort((a,b) => b[1].points - a[1].points);
  $("playersBody").innerHTML = players.length ? players.map(([id,p]) =>
    `<tr class="${id===myId?"me":""}">
       <td>${IS_GM ? `<a href="#" data-adjust="${id}" title="クリックでポイント調整">${esc(p.name)}</a>` : esc(p.name)}${id===myId?"（自分）":""}</td>
       <td class="num">${fmt(p.points)} pt</td>
       <td class="num">${wins[id]||0}</td>
     </tr>`).join("")
    : `<tr><td colspan="3" class="hint">まだ誰もいないよ</td></tr>`;
  document.querySelectorAll("[data-adjust]").forEach(a =>
    a.addEventListener("click", e => { e.preventDefault(); adjustPoints(a.dataset.adjust); }));

  // 履歴
  $("historyList").innerHTML = s.results.length ? s.results.map(r =>
    `<li>第${r.round+1}景品「${esc(r.prize)}」→ ${
      r.winnerName ? `<b>${esc(r.winnerName)}</b> さんが ${fmt(r.amount)} pt で落札` : "流札"
    }</li>`).join("")
    : `<li class="hint">まだなし</li>`;

  // 景品一覧
  $("prizesBody").innerHTML = s.prizes.map((p,i) => {
    const r = s.results.find(x => x.round === i);
    const cls = r ? "done" : (s.phase==="bidding" && i===s.round ? "current" : "");
    const result = r ? (r.winnerName ? esc(r.winnerName)+" さん（"+fmt(r.amount)+" pt）" : "流札")
                     : (s.phase==="bidding" && i===s.round ? "競り中…" : "");
    return `<tr class="${cls}"><td>${i+1}</td><td>${esc(p.name)}</td><td>${esc(p.note||"")}</td><td>${result}</td></tr>`;
  }).join("");

  // GMフォーム（編集中は上書きしない）
  if(IS_GM && !gmFormDirty){
    $("initialInput").value = s.initialPoints;
    $("bonusInput").value = s.roundBonus;
    document.querySelectorAll(".prize-name").forEach((el,i) => el.value = s.prizes[i].name);
    document.querySelectorAll(".prize-note").forEach((el,i) => el.value = s.prizes[i].note || "");
  }
  if(IS_GM){
    $("startBtn").disabled = s.phase === "bidding";
    $("finalizeBtn").disabled = s.phase !== "bidding";
  }
}

/* ---------- 操作 ---------- */
function join(){
  const name = $("nameInput").value.trim();
  if(!name){ showMsg("名前を入れてね", false); return; }
  const id = ensureMyId();
  store.transact(s => {
    if(s.players[id]){ s.players[id].name = name; return; }
    // 途中参加は初期＋これまでの加算分をまとめて付与
    const catchUp = s.phase === "setup" ? 0 : s.roundBonus * s.round;
    s.players[id] = {name, points: s.initialPoints + catchUp, joinedAt: Date.now()};
  }, err => showMsg(err || (name + " さん、参加したよ！"), !err));
}

function bid(amount){
  if(!myId || !state.players[myId]){ showMsg("先に参加してね", false); return; }
  amount = Math.floor(Number(amount));
  if(!amount || amount <= 0){ showMsg("入札額を入れてね", false); return; }
  const id = myId;
  store.transact(s => {
    if(s.phase !== "bidding") return "今は競り中じゃないよ";
    const me = s.players[id];
    if(!me) return "参加者として登録されてないよ";
    if(s.currentBid && s.currentBid.playerId === id) return "今の最高額は自分だよ";
    if(s.currentBid && amount <= s.currentBid.amount)
      return "現在額（" + fmt(s.currentBid.amount) + " pt）より高く入れてね";
    if(amount > me.points) return "残ポイント（" + fmt(me.points) + " pt）を超えてるよ";
    s.currentBid = {playerId:id, amount, at:Date.now()};
  }, err => showMsg(err || (fmt(amount) + " pt で入札したよ！"), !err));
}

function adjustPoints(id){
  const p = state.players[id];
  if(!p) return;
  const v = prompt(p.name + " さんのポイントを増減（例: 100 / -50）", "0");
  if(v === null) return;
  const d = Math.floor(Number(v));
  if(!d) return;
  store.transact(s => {
    if(s.players[id]) s.players[id].points = Math.max(0, s.players[id].points + d);
  }, err => showMsg(err || "調整したよ", !err));
}

/* ---------- GM操作 ---------- */
function readGmSettings(s){
  s.initialPoints = Math.max(0, Math.floor(Number($("initialInput").value) || 0));
  s.roundBonus = Math.max(0, Math.floor(Number($("bonusInput").value) || 0));
  document.querySelectorAll(".prize-name").forEach((el,i) => {
    s.prizes[i].name = el.value.trim() || ("景品" + (i+1));
  });
  document.querySelectorAll(".prize-note").forEach((el,i) => {
    s.prizes[i].note = el.value.trim();
  });
}
function gmSave(){
  store.transact(s => { readGmSettings(s); },
    err => { gmFormDirty = false; showMsg(err || "設定を保存したよ", !err); });
}
function gmStart(){
  if(!confirm("競りを開始する？ 全員のポイントが初期値にリセットされるよ")) return;
  store.transact(s => {
    readGmSettings(s);
    Object.values(s.players).forEach(p => p.points = s.initialPoints);
    s.phase = "bidding"; s.round = 0; s.currentBid = null; s.results = [];
  }, err => { gmFormDirty = false; showMsg(err || "競り開始！第1景品からだよ", !err); });
}
function gmFinalize(){
  const s0 = state;
  const prize = s0.prizes[s0.round];
  const bidNow = s0.currentBid;
  const winner = bidNow ? s0.players[bidNow.playerId] : null;
  const label = winner
    ? `「${prize.name}」を ${winner.name} さんが ${fmt(bidNow.amount)} pt で落札で確定する？`
    : `「${prize.name}」は入札なし。流札で次へ進む？`;
  if(!confirm(label)) return;
  store.transact(s => {
    if(s.phase !== "bidding") return "競り中じゃないよ";
    const b = s.currentBid;
    const w = b ? s.players[b.playerId] : null;
    if(b && w) w.points = Math.max(0, w.points - b.amount);
    s.results.push({
      round:s.round, prize:s.prizes[s.round].name,
      winnerId: w ? b.playerId : null,
      winnerName: w ? w.name : null,
      amount: b ? b.amount : 0
    });
    s.currentBid = null;
    if(s.round >= 9){ s.phase = "finished"; }
    else{
      s.round += 1;
      Object.values(s.players).forEach(p => p.points += s.roundBonus);
    }
  }, err => showMsg(err || "確定したよ。次の景品へ！", !err));
}
function gmReset(){
  if(!confirm("リセットする？ 結果と入札が消えて準備中に戻るよ（参加者は残る）")) return;
  store.transact(s => {
    s.phase = "setup"; s.round = 0; s.currentBid = null; s.results = [];
    Object.values(s.players).forEach(p => p.points = s.initialPoints);
  }, err => showMsg(err || "リセットしたよ", !err));
}

/* ---------- Firebase設定の貼り付け ---------- */
function parseConfig(text){
  text = text.trim();
  try{ return JSON.parse(text); }catch(e){}
  // const firebaseConfig = { ... }; 形式からも拾う
  const obj = {};
  for(const key of ["apiKey","authDomain","databaseURL","projectId","storageBucket","messagingSenderId","appId"]){
    const m = text.match(new RegExp(key + '\\s*:\\s*["\']([^"\']+)["\']'));
    if(m) obj[key] = m[1];
  }
  return obj.databaseURL ? obj : null;
}

/* ---------- 初期化 ---------- */
function buildGmForm(){
  $("prizeEdit").innerHTML = DEFAULT_PRIZES.map((_,i) =>
    `<div class="prize-edit"><div class="no">${i+1}</div>
       <input type="text" class="prize-name" placeholder="景品名">
       <input type="text" class="prize-note" placeholder="メモ（任意）">
     </div>`).join("");
  document.querySelectorAll("#gmPanel input").forEach(el =>
    el.addEventListener("input", () => gmFormDirty = true));
  $("saveSettingsBtn").addEventListener("click", gmSave);
  $("startBtn").addEventListener("click", gmStart);
  $("finalizeBtn").addEventListener("click", gmFinalize);
  $("resetBtn").addEventListener("click", gmReset);
  const saved = localStorage.getItem(CONFIG_KEY);
  if(saved) $("configInput").value = saved;
  $("saveConfigBtn").addEventListener("click", () => {
    const cfg = parseConfig($("configInput").value);
    if(!cfg){ showMsg("configを読み取れなかった。databaseURLが入ってるか確認してね", false); return; }
    localStorage.setItem(CONFIG_KEY, JSON.stringify(cfg));
    location.reload();
  });
  $("clearConfigBtn").addEventListener("click", () => {
    localStorage.removeItem(CONFIG_KEY);
    location.reload();
  });
}

$("joinBtn").addEventListener("click", join);
$("nameInput").addEventListener("keydown", e => { if(e.key === "Enter") join(); });
$("bidBtn").addEventListener("click", () => bid($("bidInput").value));
$("bidInput").addEventListener("keydown", e => { if(e.key === "Enter") bid($("bidInput").value); });
document.querySelectorAll("[data-plus]").forEach(b =>
  b.addEventListener("click", () =>
    bid((state.currentBid ? state.currentBid.amount : 0) + Number(b.dataset.plus))));
$("allInBtn").addEventListener("click", () => {
  const me = myId && state.players[myId];
  if(me) bid(me.points);
});

if(IS_GM){ $("gmPanel").classList.remove("hidden"); buildGmForm(); }
initStore();
</script>
</body>
</html>
