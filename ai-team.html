<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<title>ทีม AI</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#EEF1F6; --card:#FFFFFF; --ink:#1B2430; --mute:#5E6B7C; --line:#D5DBE5;
  --claude:#6B4FD8; --gpt:#0E8F7A; --gem:#2F6FED; --err:#B3261E;
  color-scheme: light;
}
@media (prefers-color-scheme: dark){
  :root{ --bg:#12161D; --card:#1B212B; --ink:#E8ECF2; --mute:#98A3B3; --line:#2C3542;
    --claude:#9C86F5; --gpt:#3CC4AB; --gem:#6B9BFF; --err:#FF8A80; color-scheme: dark; }
}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--ink);font:16px/1.6 "Noto Sans Thai",system-ui,sans-serif;
  padding:env(safe-area-inset-top,0) 14px calc(env(safe-area-inset-bottom,0) + 24px);max-width:720px;margin:0 auto}
header{display:flex;align-items:center;justify-content:space-between;padding:14px 0 8px}
h1{font-size:22px;margin:0;font-weight:700}
.dots{display:inline-flex;gap:4px;margin-right:8px;vertical-align:middle}
.dots i{width:10px;height:10px;border-radius:50%;display:block}
button,select,textarea,input{font:inherit;color:inherit}
.ghost{background:none;border:1px solid var(--line);border-radius:10px;padding:6px 12px;cursor:pointer}
.tabs{display:flex;gap:6px;margin:6px 0 12px}
.tabs button{flex:1;padding:9px 6px;border:1px solid var(--line);background:var(--card);border-radius:10px;cursor:pointer;font-weight:500}
.tabs button[aria-selected="true"]{background:var(--ink);color:var(--bg);border-color:var(--ink)}
textarea{width:100%;min-height:96px;resize:vertical;padding:12px;border:1px solid var(--line);border-radius:12px;background:var(--card)}
.go{width:100%;margin-top:8px;padding:13px;border:0;border-radius:12px;background:var(--ink);color:var(--bg);font-weight:700;cursor:pointer}
.go:disabled{opacity:.5}
:focus-visible{outline:2px solid var(--gem);outline-offset:2px}
.team{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:10px 12px;margin-bottom:10px;font-size:14px}
.team .row{display:flex;align-items:center;gap:8px;margin:4px 0}
.team .row span{flex:1}
.team select{padding:5px 8px;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
.out{margin-top:14px;display:grid;gap:10px}
.res{background:var(--card);border:1px solid var(--line);border-left:5px solid var(--c);border-radius:12px;padding:10px 12px}
.res h3{margin:0 0 4px;font-size:14px;color:var(--c);font-weight:700}
.res .t{white-space:pre-wrap;word-break:break-word}
.res.err .t{color:var(--err)}
.res .w{color:var(--mute)}
dialog{border:1px solid var(--line);border-radius:14px;background:var(--card);color:var(--ink);width:min(92vw,520px);padding:16px}
dialog::backdrop{background:rgba(0,0,0,.5)}
dialog label{display:block;font-size:13px;color:var(--mute);margin-top:10px}
dialog input{width:100%;padding:9px 10px;border:1px solid var(--line);border-radius:8px;background:var(--bg)}
.note{font-size:13px;color:var(--mute);margin-top:12px}
.sec{margin-top:14px;font-weight:700}
</style>
</head>
<body>
<header>
  <h1><span class="dots"><i style="background:var(--claude)"></i><i style="background:var(--gpt)"></i><i style="background:var(--gem)"></i></span>ทีม AI</h1>
  <button class="ghost" id="openSet">ตั้งค่า</button>
</header>

<div class="tabs" role="tablist">
  <button role="tab" id="tabAll" aria-selected="true">ถามทุกตัว</button>
  <button role="tab" id="tabTeam" aria-selected="false">ทำงานเป็นทีม</button>
</div>

<div class="team" id="teamBox" hidden>
  <div class="row"><span>1. วางแผน</span><select data-step="0"></select></div>
  <div class="row"><span>2. ลงมือทำ</span><select data-step="1"></select></div>
  <div class="row"><span>3. ตรวจและวิจารณ์</span><select data-step="2"></select></div>
  <div class="row"><span>4. สรุปฉบับสุดท้าย</span><select data-step="3"></select></div>
</div>

<textarea id="q" placeholder="พิมพ์คำถามหรืองานที่อยากให้ AI ช่วย"></textarea>
<button class="go" id="go">ส่งให้ทุกตัว</button>
<div class="out" id="out"></div>

<dialog id="set">
  <div class="sec" style="margin-top:0">คีย์ API</div>
  <label>Claude (Anthropic)<input id="k_claude" type="password" autocomplete="off" placeholder="sk-ant-..."></label>
  <label>ChatGPT (OpenAI)<input id="k_gpt" type="password" autocomplete="off" placeholder="sk-..."></label>
  <label>Gemini (Google)<input id="k_gem" type="password" autocomplete="off" placeholder="AIza..."></label>
  <div class="sec">ชื่อโมเดล</div>
  <label>Claude<input id="m_claude"></label>
  <label>ChatGPT<input id="m_gpt"></label>
  <label>Gemini<input id="m_gem"></label>
  <p class="note">คีย์เก็บในเครื่องนี้เท่านั้น และถูกส่งตรงไปยังแต่ละค่าย ไม่ผ่านเซิร์ฟเวอร์อื่น ใช้ส่วนตัวเท่านั้น อย่าแชร์หน้านี้ที่กรอกคีย์ไว้แล้ว ถ้าโมเดลใช้ไม่ได้ ให้แก้ชื่อเป็นรุ่นปัจจุบันของค่ายนั้น</p>
  <button class="go" id="save">บันทึก</button>
</dialog>

<script>
const P = {
  claude:{name:"Claude", color:"var(--claude)", def:"claude-sonnet-5-5"},
  gpt:{name:"ChatGPT", color:"var(--gpt)", def:"gpt-4o"},
  gem:{name:"Gemini", color:"var(--gem)", def:"gemini-2.5-flash"}
};
const $ = id => document.getElementById(id);
const store = {
  get(k){ try{ return localStorage.getItem(k) || ""; }catch(e){ return ""; } },
  set(k,v){ try{ localStorage.setItem(k,v); }catch(e){} }
};
const key = p => store.get("k_"+p);
const model = p => store.get("m_"+p) || P[p].def;

async function ask(p, prompt, system){
  const k = key(p);
  if(!k) throw new Error("ยังไม่ได้ใส่คีย์ของ "+P[p].name+" (กด ตั้งค่า)");
  let r, d;
  if(p==="claude"){
    r = await fetch("https://api.anthropic.com/v1/messages",{method:"POST",
      headers:{"content-type":"application/json","x-api-key":k,"anthropic-version":"2023-06-01",
        "anthropic-dangerous-direct-browser-access":"true"},
      body:JSON.stringify({model:model(p),max_tokens:2000,system:system||undefined,
        messages:[{role:"user",content:prompt}]})});
    d = await r.json();
    if(!r.ok) throw new Error(d.error?.message || r.status);
    return d.content.map(c=>c.text||"").join("");
  }
  if(p==="gpt"){
    const msgs = (system?[{role:"system",content:system}]:[]).concat([{role:"user",content:prompt}]);
    r = await fetch("https://api.openai.com/v1/chat/completions",{method:"POST",
      headers:{"content-type":"application/json","authorization":"Bearer "+k},
      body:JSON.stringify({model:model(p),messages:msgs})});
    d = await r.json();
    if(!r.ok) throw new Error(d.error?.message || r.status);
    return d.choices[0].message.content;
  }
  r = await fetch("https://generativelanguage.googleapis.com/v1beta/models/"+encodeURIComponent(model(p))+":generateContent",{method:"POST",
    headers:{"content-type":"application/json","x-goog-api-key":k},
    body:JSON.stringify({systemInstruction:system?{parts:[{text:system}]}:undefined,
      contents:[{role:"user",parts:[{text:prompt}]}]})});
  d = await r.json();
  if(!r.ok) throw new Error(d.error?.message || r.status);
  return (d.candidates?.[0]?.content?.parts||[]).map(x=>x.text||"").join("") || "(ไม่มีคำตอบ)";
}

function card(title, p){
  const el = document.createElement("div");
  el.className = "res";
  el.style.setProperty("--c", P[p].color);
  el.innerHTML = '<h3></h3><div class="t w">กำลังคิด...</div>';
  el.querySelector("h3").textContent = title;
  $("out").appendChild(el);
  return {
    ok(t){ const x=el.querySelector(".t"); x.className="t"; x.textContent=t; },
    fail(e){ el.classList.add("err"); const x=el.querySelector(".t"); x.className="t"; x.textContent=String(e.message||e); }
  };
}

let mode = "all";
function setMode(m){
  mode = m;
  $("tabAll").setAttribute("aria-selected", m==="all");
  $("tabTeam").setAttribute("aria-selected", m==="team");
  $("teamBox").hidden = m!=="team";
  $("go").textContent = m==="all" ? "ส่งให้ทุกตัว" : "เริ่มทำงานเป็นทีม";
}
$("tabAll").onclick = () => setMode("all");
$("tabTeam").onclick = () => setMode("team");

const defaults = ["claude","gpt","gem","claude"];
document.querySelectorAll("select[data-step]").forEach(s=>{
  for(const p in P){ const o=document.createElement("option"); o.value=p; o.textContent=P[p].name; s.appendChild(o); }
  s.value = defaults[+s.dataset.step];
});

$("go").onclick = async () => {
  const q = $("q").value.trim();
  if(!q) return;
  $("go").disabled = true; $("out").innerHTML = "";
  try{
    if(mode==="all"){
      await Promise.all(Object.keys(P).map(async p=>{
        const c = card(P[p].name, p);
        try{ c.ok(await ask(p,q)); }catch(e){ c.fail(e); }
      }));
    } else {
      const who = [...document.querySelectorAll("select[data-step]")].map(s=>s.value);
      const th = "ตอบเป็นภาษาไทยเว้นแต่งานต้องการภาษาอื่น ";
      const steps = [
        ["1. วางแผน", p=>ask(p, "งานจากผู้ใช้:\n"+q, th+"คุณคือนักวางแผน แตกงานเป็นขั้นตอนสั้นๆ ชัดเจน ยังไม่ต้องทำงานจริง")],
        ["2. ลงมือทำ", (p,prev)=>ask(p, "งานจากผู้ใช้:\n"+q+"\n\nแผน:\n"+prev[0], th+"คุณคือผู้ลงมือทำ ทำงานตามแผนให้เสร็จเป็นฉบับร่าง")],
        ["3. ตรวจและวิจารณ์", (p,prev)=>ask(p, "งานจากผู้ใช้:\n"+q+"\n\nฉบับร่าง:\n"+prev[1], th+"คุณคือผู้ตรวจ ชี้ข้อผิดพลาดและจุดที่ควรแก้อย่างตรงไปตรงมา พร้อมข้อเสนอแก้")],
        ["4. สรุปฉบับสุดท้าย", (p,prev)=>ask(p, "งานจากผู้ใช้:\n"+q+"\n\nฉบับร่าง:\n"+prev[1]+"\n\nข้อวิจารณ์:\n"+prev[2], th+"คุณคือผู้สรุป ปรับฉบับร่างตามข้อวิจารณ์ แล้วส่งผลงานฉบับสุดท้ายที่พร้อมใช้")]
      ];
      const prev = [];
      for(let i=0;i<steps.length;i++){
        const c = card(steps[i][0]+" · "+P[who[i]].name, who[i]);
        try{ prev[i] = await steps[i][1](who[i], prev); c.ok(prev[i]); }
        catch(e){ c.fail(e); break; }
      }
    }
  } finally { $("go").disabled = false; }
};

$("openSet").onclick = () => {
  for(const p in P){ $("k_"+p).value = key(p); $("m_"+p).value = model(p); }
  $("set").showModal();
};
$("save").onclick = () => {
  for(const p in P){ store.set("k_"+p, $("k_"+p).value.trim()); store.set("m_"+p, $("m_"+p).value.trim()); }
  $("set").close();
};
if(!key("claude") && !key("gpt") && !key("gem")) $("openSet").click();
</script>
</body>
</html>
