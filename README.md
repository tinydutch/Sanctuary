import { useState, useEffect, useRef, useCallback } from "react";

// ── Storage ──────────────────────────────────────────────────
function useStorage(key, def) {
  const [v, setV] = useState(() => {
    try { const s = localStorage.getItem(key); return s ? JSON.parse(s) : def; }
    catch { return def; }
  });
  const set = useCallback((val) => {
    const next = typeof val === "function" ? val(v) : val;
    setV(next);
    try { localStorage.setItem(key, JSON.stringify(next)); } catch {}
  }, [key, v]);
  return [v, set];
}

const TODAY = () => new Date().toISOString().slice(0, 10);

// ── DATA ─────────────────────────────────────────────────────

const REGULAR_DAY = [
  { id:"rw",  time:"5:00 AM", dur:"5:00–5:10",  label:"Hard Wake",       icon:"⚡", color:"#e8c87a", type:"anchor",
    tasks:["Feet on floor in 60 sec — no snooze","Cold water on face immediately","Open window / step outside — morning light kills melatonin fast","Phone face-down until after journal"],
    note:"These 10 minutes set your cortisol rhythm for the entire day." },
  { id:"rwo", time:"5:10 AM", dur:"5:10–6:00",  label:"Workout",          icon:"🏋️", color:"#c97b4a", type:"body",
    tasks:["Clothes laid out the night before — no deciding","Glutes + strength OR Zone 2 cardio — alternate days","40–50 min max. Showing up beats perfect sessions","Pre-workout protein or BCAA if needed"],
    note:"Morning workout spikes cortisol at exactly the right time. Sets mood and energy for the whole day." },
  { id:"ra",  time:"6:00 AM", dur:"6:00–6:30",  label:"Anchor Block",     icon:"⚓", color:"#82c9a5", type:"anchor",
    tasks:["Shower + get ready","16 oz water + protein before caffeine","Peptides / supplements on schedule","Kids sorted, bag packed, tomorrow's workout planned"],
    note:"Moving through this without the phone tells your nervous system: I am in control." },
  { id:"rj",  time:"6:30 AM", dur:"6:30–6:45",  label:"Journal",          icon:"📓", color:"#9b8ec4", type:"mind",
    tasks:["3 specific gratitudes (not generic)","1 sentence: how do I want to feel today?","1 priority: what makes today a win?","Brain dump anything heavy — get it out of your head"],
    note:"15 minutes. Physical notebook. Lowers cortisol and gives your ADHD brain a container for the day." },
  { id:"rc",  time:"6:45 AM", dur:"6:45–7:00",  label:"Transition Out",   icon:"🚗", color:"#7a7570", type:"neutral",
    tasks:["Kids hand-off / school drop if needed","Leave by 6:45 for 8am start with 40 min commute","Commute = French audio (Pimsleur / Language Transfer)","No doom scrolling — audio only"],
    note:"The commute is your French classroom. 20 min each way = 40 min daily immersion." },
  { id:"rwk", time:"8:00 AM", dur:"8:00–4:30",  label:"Work",             icon:"💼", color:"#4a4a44", type:"work",
    tasks:["Lunch: eat away from desk if possible","Midday: 10 min walk — cortisol reset","3pm slump: water + protein, not sugar","Last 10 min: write tomorrow's one priority"],
    note:"You can't control work, but you can control the anchors within it." },
  { id:"rd",  time:"4:30 PM", dur:"4:30–5:00",  label:"Decompress",       icon:"🌬️", color:"#82c9a5", type:"recovery",
    tasks:["Change clothes — signals your nervous system the workday is done","5 min: what happened today? One sentence.","Drink water, eat something real","Check in with kids — presence over productivity"],
    note:"This 30 min transition stops work cortisol from bleeding into your evening." },
  { id:"rf",  time:"5:00 PM", dur:"5:00–8:30",  label:"Family / Free",    icon:"🏠", color:"#c4a882", type:"free",
    tasks:["Cook + eat dinner — phone in another room","Present with kids: homework, bath, connection","Reading block: 20 pages before 8:30","This is the highest ROI time in your day"],
    note:"You worked hard all day. This time is yours." },
  { id:"rwd", time:"8:30 PM", dur:"8:30–9:30",  label:"Wind-Down",        icon:"🌙", color:"#9b8ec4", type:"recovery",
    tasks:["Kids settled by 8:30","Lights dimmed — no overhead","Phone plugged in across the room by 9:00","GHK-Cu + evening supplements + skin care"],
    note:null },
  { id:"rs",  time:"9:30 PM", dur:"9:30–10:00", label:"Sleep Prep",       icon:"😴", color:"#3a3a50", type:"sleep",
    tasks:["Lights out by 10 PM","No phone in bed — ever","Lay out tomorrow's workout clothes","Journal beside bed for morning"],
    note:"7 hours from 10pm = 5am wake. Protect this end anchor as hard as the morning one." },
];

const DOUBLE_DAY = [
  { id:"dw",  time:"5:00 AM", dur:"5:00–5:10",  label:"Hard Wake",        icon:"⚡", color:"#e8c87a", type:"anchor",
    tasks:["Feet on floor — no negotiation","Today is a double. The morning is everything.","Cold water, morning light","Phone down until after journal"],
    note:"On double days the morning is your ONLY long free window. Every minute counts." },
  { id:"dwo", time:"5:10 AM", dur:"5:10–6:00",  label:"Workout",          icon:"🏋️", color:"#c97b4a", type:"body",
    tasks:["Non-negotiable — evening is gone","40 min max: intensity over duration","Plan decided the night before — no morning decisions","Pre-pack gym bag / clothes the night before"],
    note:"This is your only window. Don't decide in the morning — decide Sunday night." },
  { id:"da",  time:"6:00 AM", dur:"6:00–6:30",  label:"Anchor Block",     icon:"⚓", color:"#82c9a5", type:"anchor",
    tasks:["Shower, ready, supplements + peptides","Protein + water before caffeine","Pack dinner — you'll need to eat between jobs","Kids sorted"],
    note:null },
  { id:"dj",  time:"6:30 AM", dur:"6:30–6:40",  label:"Journal (short)",  icon:"📓", color:"#9b8ec4", type:"mind",
    tasks:["Keep it short: 3 gratitudes + 1 intention","Write how you want to feel at 11:45pm when you get home","What would make today survivable AND meaningful?"],
    note:"On hard days journaling is a nervous system anchor, not a luxury. 10 minutes is enough." },
  { id:"dc",  time:"6:45 AM", dur:"6:45–7:00",  label:"Commute",          icon:"🚗", color:"#7a7570", type:"neutral",
    tasks:["French audio on — Pimsleur / Language Transfer","No music, no news, no scrolling at lights","20 min of immersion even on hard days","Arrive 5 min early if possible"],
    note:null },
  { id:"dw1", time:"8:00 AM", dur:"8:00–4:30",  label:"Job 1",            icon:"💼", color:"#4a4a44", type:"work",
    tasks:["Pack your own lunch — you need real food today","Midday: 10 min walk outside, no phone","3pm: hydrate + protein","Last 10 min: write one task for tomorrow. Just one."],
    note:"You know today is a double. Pace yourself. Don't sprint." },
  { id:"dg",  time:"4:30 PM", dur:"4:30–5:15",  label:"Gap Window",       icon:"🌬️", color:"#c97b4a", type:"recovery",
    tasks:["THIS IS CRITICAL — do not skip it","Eat a full meal before Job 2","Change clothes if at all possible","10 min: eyes closed, slow breathing, zero screens","Even 10 min with kids counts"],
    note:"Food + breath + stillness. Your cortisol is high. Don't add stimulation — add recovery." },
  { id:"dw2", time:"5:30 PM", dur:"5:30–11:45", label:"Job 2",            icon:"🌆", color:"#3a3050", type:"work",
    tasks:["Water bottle with you all shift","Snack mid-shift if over 4 hours","Phone silent except kids' school / emergencies","End of shift: one sentence — I did it"],
    note:"You're working a double. That takes real strength. Stay fed. Stay hydrated." },
  { id:"dn",  time:"11:45 PM",dur:"11:45–12:15", label:"Decompress + Sleep",icon:"🌑",color:"#1e1e2e", type:"sleep",
    tasks:["No phone — brain is wired from shift","Magnesium + GHK-Cu","Warm water or herbal tea","3 slow deep breaths before you lie down","Alarm: 5:00 AM. Clothes ready."],
    note:"You get ~5 hours. Dark room, phone away, supplements in. You earned this rest." },
];

const WORKOUT_SPLIT = [
  { day:"Mon", focus:"Glutes + Hamstrings",   icon:"🍑", type:"strength" },
  { day:"Tue", focus:"Zone 2 Cardio",          icon:"🏃", type:"cardio"   },
  { day:"Wed", focus:"Upper Body + Core",      icon:"💪", type:"strength" },
  { day:"Thu", focus:"Zone 2 or Active Rest",  icon:"🚶", type:"cardio"   },
  { day:"Fri", focus:"Glutes + Full Body",     icon:"🍑", type:"strength" },
  { day:"Sat", focus:"Walk / Active Recovery", icon:"🌿", type:"recovery" },
  { day:"Sun", focus:"Full Rest",              icon:"😴", type:"rest"     },
];

const JOURNAL_PROMPTS = [
  "What's one thing I handled well this week that I haven't given myself credit for?",
  "What emotion have I been avoiding? What does it actually need from me?",
  "Describe who I'm becoming. Not who I was — who I'm becoming.",
  "What would I do differently yesterday if I could? What would I keep the same?",
  "What's one belief about myself I'm ready to let go of?",
  "Write about a moment this week when I felt like myself.",
  "What does my ideal nervous system feel like? What does that day look like?",
  "What am I afraid of? Say it plainly.",
  "Three things my kids will remember about this season of life.",
  "What do I want my life to look like in one year? Be specific.",
  "What have I been tolerating that I need to stop tolerating?",
  "Write a letter to yourself from five years in the future.",
];

const FREQUENCIES = [
  { id:"theta",    name:"Theta",     hz:"6 Hz",    desc:"Deep calm & hypnotic state",    emoji:"🌊", color:"#7eb8c9", freq:6,    carrier:200 },
  { id:"delta",    name:"Delta",     hz:"2 Hz",    desc:"Deep sleep & nervous system reset", emoji:"🌙", color:"#9b8ec4", freq:2,    carrier:150 },
  { id:"alpha",    name:"Alpha",     hz:"10 Hz",   desc:"Calm focus & stress relief",    emoji:"✨", color:"#82c9a5", freq:10,   carrier:220 },
  { id:"gamma",    name:"Gamma",     hz:"40 Hz",   desc:"Sharp focus & clarity",         emoji:"⚡", color:"#e8c87a", freq:40,   carrier:300 },
  { id:"schumann", name:"Schumann",  hz:"7.83 Hz", desc:"Earth's frequency — grounding", emoji:"🌍", color:"#c4a882", freq:7.83, carrier:180 },
];

const GROUNDING = [
  { id:"box", name:"Box Breathing", emoji:"📦", desc:"4-4-4-4 pattern — fastest nervous system reset",
    steps:["Inhale for 4","Hold for 4","Exhale for 4","Hold for 4"], timed:true },
  { id:"54321", name:"5-4-3-2-1", emoji:"🌿", desc:"Anchor yourself to the present moment",
    steps:["5 things you can SEE","4 things you can TOUCH","3 things you can HEAR","2 things you can SMELL","1 thing you can TASTE"], timed:false },
  { id:"scan", name:"Body Scan", emoji:"🫀", desc:"Release stored tension head to toe",
    steps:["Soften jaw and forehead","Roll shoulders back and down","Unclench your hands","Release your belly","Ungrip your feet and toes"], timed:false },
  { id:"butterfly", name:"Butterfly Hug", emoji:"🦋", desc:"Bilateral stimulation — EMDR-inspired",
    steps:["Cross arms over chest","Tap alternating shoulders slowly","Breathe deeply and evenly","Continue 1–2 minutes"], timed:false },
];

const HABITS = [
  { id:"wake",    label:"No snooze",               icon:"⚡" },
  { id:"noPhone", label:"Phone-free morning",       icon:"📵" },
  { id:"water",   label:"Water before caffeine",    icon:"💧" },
  { id:"workout", label:"Workout done",             icon:"🏋️" },
  { id:"journal", label:"Journaled today",          icon:"📓" },
  { id:"french",  label:"French practice",          icon:"🇫🇷" },
  { id:"read",    label:"20 min reading",           icon:"📖" },
  { id:"bed",     label:"Phone away by 9:30 PM",    icon:"🌙" },
];

const TRUTH_PILLS = [
  "Your nervous system learned chaos as a baseline. Routine feels boring because your brain equates calm with danger. It's lying.",
  "Discipline is not willpower. It's designing your environment so the right choice is the easy choice.",
  "Every time you pick up your phone out of habit, you train your brain that discomfort cannot be tolerated. Every time you don't, you train the opposite.",
  "Cortisol drops when your body can predict what's next. Unpredictability = threat. Routine = safety.",
  "ADHD makes starting hard. Reduce friction: same chair, same time, book already on the table.",
  "Your kids are watching you regulate — or not regulate. You are teaching them how to handle a nervous system.",
  "The chaos isn't who you are. It's a coping strategy from a time when you needed it. You don't need it anymore.",
  "One good morning doesn't change your life. Thirty good mornings does.",
  "20 minutes of French a day. You'll be ordering coffee in Paris like a local.",
];

// ── Binaural beat generator ──────────────────────────────────
function createBeat(freq, carrier, ctx) {
  const gain = ctx.createGain(); gain.gain.value = 0.08;
  const oL = ctx.createOscillator(), oR = ctx.createOscillator();
  oL.frequency.value = carrier; oR.frequency.value = carrier + freq;
  const merger = ctx.createChannelMerger(2);
  const gL = ctx.createGain(), gR = ctx.createGain();
  oL.connect(gL); oR.connect(gR);
  gL.connect(merger,0,0); gR.connect(merger,0,1);
  merger.connect(gain); gain.connect(ctx.destination);
  oL.start(); oR.start();
  return { gain, stop: () => { try{oL.stop();oR.stop();}catch{} } };
}

// ─────────────────────────────────────────────────────────────
// SECTION COMPONENTS
// ─────────────────────────────────────────────────────────────

function TypeTag({ type }) {
  const map = {
    anchor:   ["#e8c87a","rgba(232,200,122,0.1)"],
    body:     ["#c97b4a","rgba(201,123,74,0.1)"],
    mind:     ["#9b8ec4","rgba(155,142,196,0.1)"],
    learn:    ["#7eb8c9","rgba(126,184,201,0.1)"],
    work:     ["#6a6a60","rgba(106,106,96,0.1)"],
    recovery: ["#82c9a5","rgba(130,201,165,0.1)"],
    free:     ["#c4a882","rgba(196,168,130,0.1)"],
    sleep:    ["#8080a0","rgba(128,128,160,0.1)"],
    neutral:  ["#6a6a60","rgba(106,106,96,0.1)"],
  };
  const [c,bg] = map[type]||map.neutral;
  return <span className="type-tag" style={{color:c,background:bg}}>{type}</span>;
}

// SCHEDULE
function ScheduleSection({ mode }) {
  const sched = mode==="regular" ? REGULAR_DAY : DOUBLE_DAY;
  const [done, setDone] = useStorage(`os_sched_${mode}_${TODAY()}`, {});
  const [open, setOpen] = useState(null);
  const pct = Math.round((Object.values(done).filter(Boolean).length / sched.length)*100);

  return (
    <div className="section-body">
      {mode==="double" && <div className="double-banner">⚠️ Double Day — morning is your only free window</div>}
      <div className="prog-wrap">
        <div className="prog-bar"><div className="prog-fill" style={{width:`${pct}%`}}/></div>
        <span className="prog-label">{pct}% complete today</span>
      </div>
      <div className="timeline">
        {sched.map((b,i)=>{
          const isDone=!!done[b.id], isOpen=open===b.id;
          return (
            <div key={b.id} className="tl-row">
              <div className="tl-spine">
                <div className="tl-dot" style={{background:isDone?b.color:"var(--s3)",borderColor:b.color}}/>
                {i<sched.length-1 && <div className="tl-line"/>}
              </div>
              <div className={`tl-card ${isDone?"tl-done":""}`} style={{"--bc":b.color}}>
                <div className="tl-head" onClick={()=>setOpen(isOpen?null:b.id)}>
                  <div className="tl-meta"><span className="tl-time">{b.time}</span><TypeTag type={b.type}/></div>
                  <div className="tl-main">
                    <span className="tl-ico">{b.icon}</span>
                    <div className="tl-txt"><span className="tl-lbl">{b.label}</span><span className="tl-dur">{b.dur}</span></div>
                    <div className="tl-end">{isDone&&<span className="tl-chk">✓</span>}<span className="tl-arr">{isOpen?"▲":"▼"}</span></div>
                  </div>
                </div>
                {isOpen&&(
                  <div className="tl-detail">
                    <ul className="tl-list">{b.tasks.map((t,j)=><li key={j}>{t}</li>)}</ul>
                    {b.note&&<div className="tl-note">— {b.note}</div>}
                    <button className={`tl-btn ${isDone?"tl-undo":""}`} onClick={()=>setDone(d=>({...d,[b.id]:!isDone}))}>
                      {isDone?"Mark incomplete":"✓ Done"}
                    </button>
                  </div>
                )}
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

// WORKOUT
function WorkoutSection() {
  const days=["Sun","Mon","Tue","Wed","Thu","Fri","Sat"];
  const today=days[new Date().getDay()];
  const [log,setLog]=useStorage("os_workout_log",{});
  const [note,setNote]=useState("");
  const todayPlan=WORKOUT_SPLIT.find(w=>w.day===today);
  const entry=log[TODAY()];

  return (
    <div className="section-body">
      <div className="workout-card">
        <div className="wc-eye">TODAY · {today.toUpperCase()}</div>
        {todayPlan&&<div className="wc-plan"><span className="wc-ico">{todayPlan.icon}</span><div><div className="wc-focus">{todayPlan.focus}</div><div className="wc-type">{todayPlan.type}</div></div></div>}
        {entry
          ? <div className="wc-logged">✓ Logged{entry.note&&<span className="wc-note"> · {entry.note}</span>}</div>
          : <div className="wc-form">
              <input className="wc-input" placeholder="Quick note (optional)" value={note} onChange={e=>setNote(e.target.value)}/>
              <button className="wc-done" onClick={()=>{setLog(l=>({...l,[TODAY()]:{note,time:new Date().toLocaleTimeString([],{hour:"2-digit",minute:"2-digit"})}}));setNote("");}}>✓ Log Workout</button>
              <button className="wc-rest" onClick={()=>setLog(l=>({...l,[TODAY()]:{type:"rest",note:"rest day"}}))}>Rest day</button>
            </div>
        }
      </div>
      <div className="split-grid">
        {WORKOUT_SPLIT.map(w=>(
          <div key={w.day} className={`split-cell ${w.day===today?"sc-today":""} ${log[TODAY()]?.type!=="rest"&&w.day===today&&entry?"sc-done":""}`}>
            <div className="sc-day">{w.day}</div>
            <div className="sc-ico">{w.icon}</div>
            <div className="sc-focus">{w.focus}</div>
          </div>
        ))}
      </div>
    </div>
  );
}

// JOURNAL
function JournalSection() {
  const [entries,setEntries]=useStorage("os_journal",{});
  const [morning,setMorning]=useStorage("os_morning",{});
  const [pidx,setPidx]=useStorage("os_pidx",0);
  const today=TODAY();
  const [text,setText]=useState(entries[today]||"");
  useEffect(()=>{setText(entries[today]||"");},[today]);
  const save=(val)=>{setText(val);setEntries(e=>({...e,[today]:val}));};
  const todayMorn=morning[today]||["","","","",""];
  const setMornField=(i,val)=>{const a=[...todayMorn];a[i]=val;setMorning(m=>({...m,[today]:a}));};
  const streak=(()=>{let s=0,d=new Date();while(true){const k=d.toISOString().slice(0,10);if(entries[k]||morning[k]){s++;d.setDate(d.getDate()-1);}else break;}return s;})();

  return (
    <div className="section-body">
      <div className="j-hero">
        <div className="jh-streak"><span className="jh-n">{streak}</span><span className="jh-l">day streak</span></div>
        <div className="jh-date">{new Date().toLocaleDateString("en-US",{weekday:"long",month:"long",day:"numeric"})}</div>
      </div>
      <div className="prompt-card">
        <span className="pc-eye">PROMPT</span>
        <p className="pc-text">{JOURNAL_PROMPTS[pidx]}</p>
        <button className="pc-next" onClick={()=>setPidx(p=>(p+1)%JOURNAL_PROMPTS.length)}>next prompt →</button>
      </div>
      <div className="morn-form">
        <div className="mf-title">Morning Structure</div>
        {["Grateful for:","Grateful for:","Grateful for:","Today's intention:","One priority:"].map((l,i)=>(
          <div key={i} className="mf-row">
            <span className="mf-lbl">{l}</span>
            <input className="mf-in" value={todayMorn[i]||""} onChange={e=>setMornField(i,e.target.value)} placeholder="…"/>
          </div>
        ))}
      </div>
      <div className="fw-wrap">
        <div className="fw-title">Free Write</div>
        <textarea className="fw-ta" value={text} onChange={e=>save(e.target.value)} placeholder="Whatever needs to come out. No rules here." rows={9}/>
        <div className="fw-saved">{text?"✓ Saved":" "}</div>
      </div>
    </div>
  );
}

// FRENCH
function FrenchSection() {
  const [done,setDone]=useStorage("os_french_log",{});
  const today=TODAY();
  const streak=(()=>{let s=0,d=new Date();while(true){const k=d.toISOString().slice(0,10);if(done[k]){s++;d.setDate(d.getDate()-1);}else break;}return s;})();
  const paris=(()=>{const diff=Math.ceil((new Date("2026-07-01")-new Date())/(864e5));return Math.max(0,diff);})();

  return (
    <div className="section-body">
      <div className="fr-hero">
        <div className="fr-stat"><span className="fr-n">{paris}</span><span className="fr-l">days to Paris</span></div>
        <div className="fr-stat"><span className="fr-n">{streak}</span><span className="fr-l">day streak</span></div>
      </div>
      {!done[today]
        ? <button className="fr-log" onClick={()=>setDone(d=>({...d,[today]:true}))}>✓ Mark today's practice done</button>
        : <div className="fr-done-msg">✓ Practiced today — {paris} days until Paris 🗼</div>
      }
      <div className="phrase-card">
        <span className="ph-eye">PHRASE DU JOUR</span>
        <div className="ph-fr">Je suis en train de me reconstruire.</div>
        <div className="ph-en">"I am in the process of rebuilding myself."</div>
      </div>
      <div className="commute-card">
        <div className="cc-title">Your French Classroom: The Commute</div>
        <p className="cc-body">40 min/day (20 each way) × 5 days = <strong>200 min/week</strong> of immersion. That's more than most evening language classes. Use this:</p>
        {[
          {n:"Language Transfer",t:"Free audio",d:"Best for beginners — teaches you to think in French",i:"🧠"},
          {n:"Pimsleur French",t:"Audio course",d:"Conversational from day one, perfect for driving",i:"🎧"},
          {n:"Coffee Break French",t:"Podcast",d:"Calm, structured, great pacing",i:"☕"},
          {n:"Duolingo",t:"App",d:"5 min at red lights or walking — streak insurance",i:"🦉"},
        ].map((r,i)=>(
          <div key={i} className="cc-row">
            <span className="cc-ico">{r.i}</span>
            <div className="cc-info"><div className="cc-name">{r.n} <span className="cc-type">{r.t}</span></div><div className="cc-desc">{r.d}</div></div>
          </div>
        ))}
      </div>
    </div>
  );
}

// FREQUENCIES
function FreqSection() {
  const [playing,setPlaying]=useState(null);
  const [vol,setVol]=useState(0.5);
  const audioRef=useRef(null);
  const nodesRef=useRef(null);
  const stop=()=>{if(nodesRef.current){nodesRef.current.stop();nodesRef.current=null;}if(audioRef.current){audioRef.current.close();audioRef.current=null;}};
  const play=(f)=>{stop();if(playing===f.id){setPlaying(null);return;}try{const ctx=new(window.AudioContext||window.webkitAudioContext)();audioRef.current=ctx;const n=createBeat(f.freq,f.carrier,ctx);n.gain.gain.value=vol*0.15;nodesRef.current=n;setPlaying(f.id);}catch(e){console.error(e);}};
  useEffect(()=>{if(nodesRef.current)nodesRef.current.gain.gain.value=vol*0.15;},[vol]);
  useEffect(()=>()=>stop(),[]);

  return (
    <div className="section-body">
      <p className="freq-intro">Binaural beats require headphones. Each frequency targets a different brain state.</p>
      <div className="freq-grid">
        {FREQUENCIES.map(f=>(
          <button key={f.id} className={`freq-card ${playing===f.id?"freq-on":""}`} style={{"--fc":f.color}} onClick={()=>play(f)}>
            <div className="fc-top"><span className="fc-emo">{f.emoji}</span>{playing===f.id&&<span className="fc-live">▶ on</span>}</div>
            <div className="fc-name">{f.name}</div>
            <div className="fc-hz">{f.hz}</div>
            <div className="fc-desc">{f.desc}</div>
          </button>
        ))}
      </div>
      <div className="vol-row">
        <span>🔈</span>
        <input type="range" min="0" max="1" step="0.05" value={vol} onChange={e=>setVol(+e.target.value)} className="vol-slider"/>
        <span>🔊</span>
      </div>
      <p className="vol-note">Headphones required for true binaural effect. Start low.</p>
    </div>
  );
}

// GROUNDING
function GroundSection() {
  const [active,setActive]=useState(null);
  const [phase,setPhase]=useState(null);
  const [count,setCount]=useState(0);
  const timerRef=useRef(null);
  const startBox=()=>{
    setActive("box");
    const phases=["Inhale…","Hold…","Exhale…","Hold…"];
    let i=0,c=0; setPhase(phases[0]); setCount(0);
    timerRef.current=setInterval(()=>{i=(i+1)%4;if(i===0)c++;setPhase(phases[i]);setCount(c);},4000);
  };
  const stopBox=()=>{clearInterval(timerRef.current);setActive(null);setPhase(null);setCount(0);};
  useEffect(()=>()=>clearInterval(timerRef.current),[]);

  return (
    <div className="section-body">
      {active==="box"&&(
        <div className="breath-wrap">
          <div className="breath-ring" key={phase}>
            <span className="br-phase">{phase}</span>
            <span className="br-count">Round {count+1}</span>
          </div>
          <button className="br-stop" onClick={stopBox}>Stop</button>
        </div>
      )}
      {GROUNDING.map(g=>(
        <div key={g.id} className="ground-card">
          <div className="gc-top">
            <span className="gc-ico">{g.emoji}</span>
            <div><div className="gc-name">{g.name}</div><div className="gc-desc">{g.desc}</div></div>
          </div>
          <ol className="gc-steps">{g.steps.map((s,i)=><li key={i}>{s}</li>)}</ol>
          {g.timed&&<button className="gc-btn" onClick={startBox}>Start Guided</button>}
        </div>
      ))}
    </div>
  );
}

// STREAKS
function StreaksSection() {
  const [log,setLog]=useStorage("os_habits",{});
  const today=TODAY();
  const todayLog=log[today]||{};
  const toggle=(id)=>setLog(l=>({...l,[today]:{...todayLog,[id]:!todayLog[id]}}));
  const streak=(id)=>{let s=0,d=new Date();while(true){const k=d.toISOString().slice(0,10);if(log[k]?.[id]){s++;d.setDate(d.getDate()-1);}else break;}return s;};
  const last7=Array.from({length:7},(_,i)=>{const d=new Date();d.setDate(d.getDate()-(6-i));return d.toISOString().slice(0,10);});
  const done=HABITS.filter(h=>todayLog[h.id]).length;

  return (
    <div className="section-body">
      <div className="st-hero"><span className="st-n">{done}</span><span className="st-of">/{HABITS.length}</span><span className="st-l">habits today</span></div>
      {HABITS.map(h=>{
        const isDone=!!todayLog[h.id], s=streak(h.id);
        return (
          <div key={h.id} className={`habit-row ${isDone?"hr-done":""}`}>
            <button className="hr-check" onClick={()=>toggle(h.id)}>{isDone?"✓":"○"}</button>
            <span className="hr-ico">{h.icon}</span>
            <span className="hr-lbl">{h.label}</span>
            {s>0&&<span className="hr-streak">🔥{s}</span>}
            <div className="hr-dots">{last7.map(d=><span key={d} className={`dot ${log[d]?.[h.id]?"dot-on":""} ${d===today?"dot-cur":""}`}/>)}</div>
          </div>
        );
      })}
      <p className="st-note">Miss a day — start again. A broken chain is not a broken person.</p>
    </div>
  );
}

// MOOD TRACKER
function TrackerSection() {
  const [moodLog,setMoodLog]=useStorage("os_mood",[]);
  const [sleepLog,setSleepLog]=useStorage("os_sleep",[]);
  const [mood,setMood]=useState(3);
  const [energy,setEnergy]=useState(3);
  const [bed,setBed]=useState("22:00");
  const [wake,setWake]=useState("05:00");
  const [sq,setSq]=useState(3);
  const [saved,setSaved]=useState(null);
  const moodE=["😵","😔","😐","🙂","😊"];
  const eneE=["🪫","😴","⚡","🔥","✨"];

  return (
    <div className="section-body">
      <div className="tr-card">
        <div className="tr-title">Today's Check-in</div>
        <div className="tr-row"><span className="tr-lbl">Mood</span><div className="tr-btns">{[1,2,3,4,5].map(n=><button key={n} className={`tr-btn ${mood===n?"tr-sel":""}`} onClick={()=>setMood(n)}>{moodE[n-1]}</button>)}</div></div>
        <div className="tr-row"><span className="tr-lbl">Energy</span><div className="tr-btns">{[1,2,3,4,5].map(n=><button key={n} className={`tr-btn ${energy===n?"tr-sel":""}`} onClick={()=>setEnergy(n)}>{eneE[n-1]}</button>)}</div></div>
        <button className="tr-log" onClick={()=>{setMoodLog(l=>[{date:new Date().toLocaleDateString(),mood,energy,ts:Date.now()},...l].slice(0,30));setSaved("mood");setTimeout(()=>setSaved(null),2000);}}>
          {saved==="mood"?"✓ Saved!":"Log Check-in"}
        </button>
      </div>
      <div className="tr-card">
        <div className="tr-title">Sleep Log</div>
        <div className="tr-srow"><label>Bedtime</label><input type="time" value={bed} onChange={e=>setBed(e.target.value)} className="tr-time"/></div>
        <div className="tr-srow"><label>Wake</label><input type="time" value={wake} onChange={e=>setWake(e.target.value)} className="tr-time"/></div>
        <div className="tr-row" style={{marginTop:"0.6rem"}}><span className="tr-lbl">Quality</span><div className="tr-btns">{[1,2,3,4,5].map(n=><button key={n} className={`tr-btn ${sq===n?"tr-sel":""}`} onClick={()=>setSq(n)}>{n}</button>)}</div></div>
        <button className="tr-log" onClick={()=>{setSleepLog(l=>[{date:new Date().toLocaleDateString(),bed,wake,quality:sq},...l].slice(0,30));setSaved("sleep");setTimeout(()=>setSaved(null),2000);}}>
          {saved==="sleep"?"✓ Saved!":"Log Sleep"}
        </button>
      </div>
      {moodLog.length>0&&<div className="tr-history">
        <div className="th-title">Recent Mood</div>
        {moodLog.slice(0,5).map((e,i)=><div key={i} className="th-row"><span className="th-date">{e.date}</span><span>{moodE[e.mood-1]}</span><span>{eneE[e.energy-1]}</span></div>)}
      </div>}
    </div>
  );
}

// NOTES
function NotesSection() {
  const [notes,setNotes]=useStorage("os_notes","");
  const [saved,setSaved]=useState(false);
  return (
    <div className="section-body">
      <p className="notes-intro">Your private space. Brain dumps, wins, hard moments — all of it belongs here.</p>
      <textarea className="notes-ta" value={notes} onChange={e=>{setNotes(e.target.value);setSaved(true);setTimeout(()=>setSaved(false),2000);}} placeholder="Whatever's on your mind…" rows={16}/>
      <div className="notes-saved">{saved?"✓ Saved":" "}</div>
    </div>
  );
}

// ─────────────────────────────────────────────────────────────
// APP SHELL
// ─────────────────────────────────────────────────────────────

const NAV = [
  { id:"today",    label:"Today",      icon:"☀️" },
  { id:"regulate", label:"Regulate",   icon:"🌿" },
  { id:"build",    label:"Build",      icon:"🔥" },
  { id:"track",    label:"Track",      icon:"📊" },
  { id:"notes",    label:"Notes",      icon:"📝" },
];

const SECTIONS = {
  today:    [
    { key:"schedule",  label:"Schedule",  icon:"⏰", sub:"Your day, block by block" },
    { key:"workout",   label:"Workout",   icon:"🏋️", sub:"Log + weekly split" },
    { key:"journal",   label:"Journal",   icon:"📓", sub:"Morning structure + free write" },
    { key:"french",    label:"French",    icon:"🇫🇷", sub:"Commute practice + Paris countdown" },
  ],
  regulate: [
    { key:"frequencies", label:"Frequencies", icon:"🎵", sub:"Binaural beats — use headphones" },
    { key:"grounding",   label:"Grounding",   icon:"🌿", sub:"Box breathing + nervous system tools" },
  ],
  build:    [
    { key:"streaks",   label:"Habit Streaks", icon:"🔥", sub:"Daily habits + 7-day view" },
  ],
  track:    [
    { key:"tracker",   label:"Mood & Sleep",  icon:"📊", sub:"Daily check-in + history" },
  ],
  notes:    [
    { key:"notes",     label:"Notes",         icon:"📝", sub:"Brain dump space" },
  ],
};

export default function App() {
  const [nav, setNav] = useState("today");
  const [active, setActive] = useState(null);
  const [schedMode, setSchedMode] = useStorage("os_schedmode","regular");
  const [pill, setPill] = useState(()=>Math.floor(Math.random()*TRUTH_PILLS.length));
  const hour = new Date().getHours();
  const greeting = hour<7?"Rise up":hour<12?"Good morning":hour<17?"Good afternoon":"Good evening";

  const sections = SECTIONS[nav] || [];

  const renderSection = (key) => {
    if(key==="schedule") return <ScheduleSection mode={schedMode}/>;
    if(key==="workout")  return <WorkoutSection/>;
    if(key==="journal")  return <JournalSection/>;
    if(key==="french")   return <FrenchSection/>;
    if(key==="frequencies") return <FreqSection/>;
    if(key==="grounding") return <GroundSection/>;
    if(key==="streaks")  return <StreaksSection/>;
    if(key==="tracker")  return <TrackerSection/>;
    if(key==="notes")    return <NotesSection/>;
    return null;
  };

  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Barlow:wght@300;400;500;600&display=swap');
        *,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
        :root{
          --bg:#0c0c0a; --s1:#141412; --s2:#1a1a17; --s3:#202020; --s4:#282826;
          --border:rgba(255,255,255,0.06); --border2:rgba(255,255,255,0.11);
          --text:#ede9e0; --muted:#7a7570; --muted2:#5a5550;
          --gold:#d4a84b; --sage:#7db89a; --steel:#6fa8be; --rust:#c97b4a; --lav:#9b8ec4;
          --fd:'Cormorant Garamond',serif; --fb:'Barlow',sans-serif; --r:14px;
        }
        body{background:var(--bg);color:var(--text);font-family:var(--fb);font-weight:300;}
        .app{max-width:480px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column;background:var(--bg);}

        /* HEADER */
        .header{
          padding:1.5rem 1.25rem 1rem;
          background:linear-gradient(180deg,#111108 0%,transparent 100%);
          border-bottom:1px solid var(--border);
        }
        .h-eye{font-size:.6rem;letter-spacing:.2em;text-transform:uppercase;color:var(--gold);margin-bottom:.2rem;}
        .h-title{font-family:var(--fd);font-size:2rem;font-weight:300;color:var(--text);line-height:1.1;}
        .h-date{font-size:.72rem;color:var(--muted);margin-top:.3rem;}

        /* TRUTH PILL */
        .pill{
          margin:.75rem 1.25rem 0;
          background:linear-gradient(135deg,#141210,#121414);
          border:1px solid rgba(212,168,75,.15);border-radius:var(--r);
          padding:.85rem 1rem;display:flex;flex-direction:column;gap:.4rem;
        }
        .pill-eye{font-size:.58rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);}
        .pill-txt{font-family:var(--fd);font-style:italic;font-size:.88rem;line-height:1.6;color:var(--text);}
        .pill-next{background:none;border:none;color:var(--muted);font-size:.7rem;cursor:pointer;font-family:var(--fb);padding:0;text-align:left;}

        /* BOTTOM NAV */
        .bottom-nav{
          display:flex;background:var(--s1);border-top:1px solid var(--border);
          position:sticky;bottom:0;z-index:30;
        }
        .bn-btn{
          flex:1;display:flex;flex-direction:column;align-items:center;gap:.15rem;
          padding:.55rem .2rem;background:none;border:none;border-top:2px solid transparent;
          color:var(--muted);cursor:pointer;font-family:var(--fb);font-size:.58rem;
          font-weight:500;letter-spacing:.07em;text-transform:uppercase;
          transition:color .2s;margin-top:-1px;
        }
        .bn-btn.on{color:var(--gold);border-top-color:var(--gold);}
        .bn-ico{font-size:.95rem;}

        /* PAGE */
        .page{padding:1rem 1.1rem 1rem;display:flex;flex-direction:column;gap:.7rem;flex:1;overflow-y:auto;}

        /* SCHEDULE MODE TOGGLE */
        .mode-row{display:flex;gap:.5rem;align-items:center;}
        .mode-eye{font-size:.6rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-right:.25rem;}
        .mode-toggle{display:flex;background:var(--s3);border:1px solid var(--border);border-radius:20px;padding:.2rem;gap:.2rem;}
        .mt{background:none;border:none;border-radius:16px;padding:.3rem .85rem;cursor:pointer;font-family:var(--fb);font-size:.7rem;font-weight:500;color:var(--muted);transition:all .2s;}
        .mt.mt-on{background:var(--gold);color:#0c0c0a;}
        .mt.mt-double.mt-on{background:var(--rust);}

        /* ACCORDION CARDS */
        .acc-card{
          background:var(--s1);border:1px solid var(--border);border-radius:var(--r);
          overflow:hidden;transition:border-color .2s;
        }
        .acc-head{
          display:flex;align-items:center;gap:.75rem;padding:.95rem 1rem;cursor:pointer;
          transition:background .15s;
        }
        .acc-head:hover{background:var(--s2);}
        .acc-ico{font-size:1.4rem;flex-shrink:0;}
        .acc-info{flex:1;}
        .acc-label{font-size:.95rem;font-weight:500;display:block;}
        .acc-sub{font-size:.7rem;color:var(--muted);margin-top:.1rem;}
        .acc-arr{color:var(--muted);font-size:.6rem;flex-shrink:0;}
        .acc-body{border-top:1px solid var(--border);}

        /* SECTION SHARED */
        .section-body{padding:.85rem .95rem;display:flex;flex-direction:column;gap:.85rem;}

        /* TYPE TAG */
        .type-tag{font-size:.56rem;letter-spacing:.1em;text-transform:uppercase;padding:.12rem .45rem;border-radius:20px;font-weight:500;}

        /* PROGRESS */
        .prog-wrap{display:flex;flex-direction:column;gap:.3rem;}
        .prog-bar{height:3px;background:var(--s4);border-radius:2px;overflow:hidden;}
        .prog-fill{height:100%;background:linear-gradient(90deg,var(--gold),var(--rust));border-radius:2px;transition:width .4s ease;}
        .prog-label{font-size:.68rem;color:var(--muted);text-align:right;}
        .double-banner{background:rgba(201,123,74,.1);border:1px solid rgba(201,123,74,.25);border-radius:10px;padding:.55rem .85rem;font-size:.8rem;color:var(--rust);line-height:1.4;}

        /* TIMELINE */
        .timeline{display:flex;flex-direction:column;}
        .tl-row{display:flex;gap:0;}
        .tl-spine{display:flex;flex-direction:column;align-items:center;padding-top:.95rem;flex-shrink:0;width:26px;}
        .tl-dot{width:9px;height:9px;border-radius:50%;border:2px solid;flex-shrink:0;z-index:1;transition:background .3s;}
        .tl-line{flex:1;width:1px;background:var(--border2);margin:3px 0;min-height:20px;}
        .tl-card{flex:1;margin-bottom:.55rem;background:var(--s1);border:1px solid var(--border);border-radius:var(--r);overflow:hidden;transition:border-color .2s;}
        .tl-card:hover{border-color:var(--border2);}
        .tl-card.tl-done{border-color:rgba(125,184,154,.2);opacity:.72;}
        .tl-head{padding:.7rem .85rem;cursor:pointer;}
        .tl-meta{display:flex;align-items:center;gap:.45rem;margin-bottom:.4rem;}
        .tl-time{font-size:.65rem;color:var(--muted);letter-spacing:.04em;}
        .tl-main{display:flex;align-items:center;gap:.6rem;}
        .tl-ico{font-size:1.25rem;flex-shrink:0;}
        .tl-txt{flex:1;}
        .tl-lbl{display:block;font-size:.92rem;font-weight:500;color:var(--bc,var(--text));}
        .tl-dur{font-size:.67rem;color:var(--muted);}
        .tl-end{display:flex;align-items:center;gap:.35rem;}
        .tl-chk{color:var(--sage);font-size:.82rem;}
        .tl-arr{color:var(--muted);font-size:.58rem;}
        .tl-detail{padding:0 .85rem .85rem;border-top:1px solid var(--border);display:flex;flex-direction:column;gap:.7rem;}
        .tl-list{list-style:none;padding-top:.6rem;display:flex;flex-direction:column;gap:.4rem;}
        .tl-list li{font-size:.82rem;line-height:1.5;color:var(--text);padding-left:1rem;position:relative;}
        .tl-list li::before{content:"→";position:absolute;left:0;color:var(--bc,var(--gold));font-size:.72rem;}
        .tl-note{font-family:var(--fd);font-style:italic;font-size:.8rem;color:var(--muted);line-height:1.6;}
        .tl-btn{background:rgba(125,184,154,.1);border:1px solid rgba(125,184,154,.25);border-radius:20px;padding:.5rem;color:var(--sage);cursor:pointer;font-family:var(--fb);font-size:.8rem;font-weight:500;transition:background .2s;}
        .tl-btn:hover{background:rgba(125,184,154,.18);}
        .tl-btn.tl-undo{color:var(--muted);background:none;border-color:var(--border);}

        /* WORKOUT */
        .workout-card{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:1rem;display:flex;flex-direction:column;gap:.65rem;}
        .wc-eye{font-size:.6rem;letter-spacing:.18em;text-transform:uppercase;color:var(--muted);}
        .wc-plan{display:flex;align-items:center;gap:.7rem;}
        .wc-ico{font-size:1.8rem;}
        .wc-focus{font-family:var(--fd);font-size:1.15rem;}
        .wc-type{font-size:.7rem;color:var(--muted);text-transform:capitalize;}
        .wc-logged{font-size:.85rem;color:var(--sage);}
        .wc-note{color:var(--muted);}
        .wc-form{display:flex;flex-direction:column;gap:.45rem;}
        .wc-input{background:var(--s3);border:1px solid var(--border);border-radius:10px;padding:.55rem .8rem;color:var(--text);font-family:var(--fb);font-size:.83rem;outline:none;}
        .wc-input::placeholder{color:var(--muted2);}
        .wc-done{background:rgba(201,123,74,.12);border:1px solid rgba(201,123,74,.28);border-radius:20px;padding:.55rem;color:var(--rust);cursor:pointer;font-family:var(--fb);font-size:.83rem;font-weight:500;}
        .wc-rest{background:none;border:1px solid var(--border);border-radius:20px;padding:.45rem;color:var(--muted);cursor:pointer;font-family:var(--fb);font-size:.78rem;}
        .split-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:.35rem;}
        .split-cell{background:var(--s2);border:1px solid var(--border);border-radius:10px;padding:.45rem .2rem;display:flex;flex-direction:column;align-items:center;gap:.18rem;}
        .split-cell.sc-today{border-color:rgba(212,168,75,.4);}
        .split-cell.sc-done{border-color:rgba(125,184,154,.4);background:rgba(125,184,154,.06);}
        .sc-day{font-size:.58rem;color:var(--muted);text-transform:uppercase;letter-spacing:.04em;}
        .sc-ico{font-size:.95rem;}
        .sc-focus{font-size:.52rem;color:var(--muted);text-align:center;line-height:1.3;}

        /* JOURNAL */
        .j-hero{display:flex;justify-content:space-between;align-items:center;padding:.25rem 0;}
        .jh-streak{display:flex;flex-direction:column;}
        .jh-n{font-family:var(--fd);font-size:2.8rem;color:var(--lav);line-height:1;}
        .jh-l{font-size:.62rem;color:var(--muted);letter-spacing:.1em;text-transform:uppercase;}
        .jh-date{font-family:var(--fd);font-style:italic;font-size:.9rem;color:var(--muted);text-align:right;line-height:1.4;}
        .prompt-card{background:linear-gradient(135deg,#13111a,#111318);border:1px solid rgba(155,142,196,.2);border-radius:var(--r);padding:1rem;display:flex;flex-direction:column;gap:.45rem;}
        .pc-eye{font-size:.58rem;letter-spacing:.18em;text-transform:uppercase;color:var(--lav);}
        .pc-text{font-family:var(--fd);font-style:italic;font-size:.92rem;line-height:1.6;color:var(--text);}
        .pc-next{background:none;border:none;color:var(--muted);font-size:.7rem;cursor:pointer;font-family:var(--fb);padding:0;text-align:left;}
        .morn-form{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:.95rem;}
        .mf-title{font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:.6rem;}
        .mf-row{display:flex;align-items:center;gap:.5rem;margin-bottom:.4rem;}
        .mf-lbl{font-size:.72rem;color:var(--muted);min-width:115px;}
        .mf-in{flex:1;background:var(--s3);border:1px solid var(--border);border-radius:8px;padding:.38rem .65rem;color:var(--text);font-family:var(--fb);font-size:.8rem;outline:none;}
        .mf-in::placeholder{color:var(--muted2);}
        .fw-wrap{display:flex;flex-direction:column;gap:.35rem;}
        .fw-title{font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);}
        .fw-ta{width:100%;background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:.95rem;color:var(--text);font-family:var(--fd);font-size:.88rem;line-height:1.8;resize:none;outline:none;}
        .fw-ta:focus{border-color:rgba(155,142,196,.3);}
        .fw-ta::placeholder{color:var(--muted);font-style:italic;}
        .fw-saved{font-size:.68rem;color:var(--muted);text-align:right;min-height:1em;}

        /* FRENCH */
        .fr-hero{display:grid;grid-template-columns:1fr 1fr;gap:.7rem;}
        .fr-stat{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:.95rem;display:flex;flex-direction:column;align-items:center;gap:.2rem;}
        .fr-n{font-family:var(--fd);font-size:2.4rem;color:var(--gold);line-height:1;}
        .fr-l{font-size:.62rem;color:var(--muted);text-align:center;letter-spacing:.05em;}
        .fr-log{background:rgba(212,168,75,.1);border:1px solid rgba(212,168,75,.28);border-radius:20px;padding:.7rem;color:var(--gold);cursor:pointer;font-family:var(--fb);font-size:.88rem;font-weight:500;width:100%;}
        .fr-done-msg{background:rgba(125,184,154,.1);border:1px solid rgba(125,184,154,.25);border-radius:20px;padding:.7rem;font-size:.85rem;color:var(--sage);text-align:center;}
        .phrase-card{background:linear-gradient(135deg,#121614,#141210);border:1px solid rgba(212,168,75,.15);border-radius:var(--r);padding:1rem;display:flex;flex-direction:column;gap:.38rem;}
        .ph-eye{font-size:.58rem;letter-spacing:.18em;text-transform:uppercase;color:var(--gold);}
        .ph-fr{font-family:var(--fd);font-style:italic;font-size:1.15rem;color:var(--text);line-height:1.4;}
        .ph-en{font-size:.78rem;color:var(--muted);}
        .commute-card{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:1rem;display:flex;flex-direction:column;gap:.7rem;}
        .cc-title{font-family:var(--fd);font-size:1.05rem;font-weight:600;}
        .cc-body{font-size:.8rem;color:var(--muted);line-height:1.6;}
        .cc-body strong{color:var(--text);}
        .cc-row{display:flex;align-items:flex-start;gap:.65rem;}
        .cc-ico{font-size:1.15rem;flex-shrink:0;margin-top:.1rem;}
        .cc-info{}
        .cc-name{font-size:.85rem;font-weight:500;}
        .cc-type{font-size:.62rem;color:var(--muted);background:var(--s4);border-radius:4px;padding:.1rem .35rem;margin-left:.3rem;}
        .cc-desc{font-size:.73rem;color:var(--muted);margin-top:.1rem;line-height:1.4;}

        /* FREQUENCIES */
        .freq-intro{font-size:.8rem;color:var(--muted);font-style:italic;line-height:1.6;}
        .freq-grid{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;}
        .freq-card{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:.95rem;cursor:pointer;text-align:left;transition:all .25s;font-family:var(--fb);color:var(--text);}
        .freq-card:hover{border-color:var(--fc);}
        .freq-card.freq-on{border-color:var(--fc);background:color-mix(in srgb,var(--fc) 10%,var(--s2));box-shadow:0 0 18px color-mix(in srgb,var(--fc) 18%,transparent);}
        .fc-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:.45rem;}
        .fc-emo{font-size:1.35rem;}
        .fc-live{font-size:.58rem;color:var(--fc);letter-spacing:.05em;}
        .fc-name{font-size:.88rem;font-weight:500;margin-bottom:.12rem;}
        .fc-hz{font-size:.68rem;color:var(--fc);margin-bottom:.3rem;}
        .fc-desc{font-size:.7rem;color:var(--muted);line-height:1.4;}
        .vol-row{display:flex;align-items:center;gap:.7rem;}
        .vol-slider{flex:1;accent-color:var(--gold);cursor:pointer;}
        .vol-note{font-size:.72rem;color:var(--muted);text-align:center;font-style:italic;}

        /* GROUNDING */
        .breath-wrap{background:linear-gradient(135deg,#111a14,#14111a);border:1px solid rgba(130,201,165,.25);border-radius:18px;padding:1.75rem;display:flex;flex-direction:column;align-items:center;gap:1.25rem;}
        .breath-ring{width:130px;height:130px;border-radius:50%;border:2px solid var(--sage);display:flex;flex-direction:column;align-items:center;justify-content:center;animation:breathe 4s ease-in-out infinite;box-shadow:0 0 28px rgba(125,184,154,.18);}
        @keyframes breathe{0%,100%{transform:scale(1);}50%{transform:scale(1.1);}}
        .br-phase{font-family:var(--fd);font-size:1.25rem;font-weight:300;color:var(--sage);}
        .br-count{font-size:.7rem;color:var(--muted);margin-top:.2rem;}
        .br-stop{background:none;border:1px solid var(--border);border-radius:20px;padding:.45rem 1.25rem;color:var(--muted);cursor:pointer;font-family:var(--fb);font-size:.8rem;}
        .ground-card{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:1rem;}
        .gc-top{display:flex;gap:.7rem;align-items:flex-start;margin-bottom:.75rem;}
        .gc-ico{font-size:1.4rem;}
        .gc-name{font-family:var(--fd);font-size:1.05rem;font-weight:300;}
        .gc-desc{font-size:.75rem;color:var(--muted);margin-top:.12rem;}
        .gc-steps{list-style:none;display:flex;flex-direction:column;gap:.38rem;padding-left:.2rem;}
        .gc-steps li{font-size:.82rem;color:var(--muted);padding-left:1.1rem;position:relative;line-height:1.4;}
        .gc-steps li::before{content:"→";position:absolute;left:0;color:var(--sage);}
        .gc-btn{margin-top:.85rem;background:rgba(130,201,165,.1);border:1px solid rgba(130,201,165,.28);border-radius:20px;padding:.5rem 1.1rem;color:var(--sage);cursor:pointer;font-family:var(--fb);font-size:.8rem;width:100%;}

        /* STREAKS */
        .st-hero{text-align:center;padding:.5rem 0;}
        .st-n{font-family:var(--fd);font-size:3.5rem;color:var(--gold);line-height:1;}
        .st-of{font-size:1.8rem;color:var(--muted);}
        .st-l{display:block;font-size:.68rem;color:var(--muted);letter-spacing:.12em;text-transform:uppercase;margin-top:.2rem;}
        .habit-row{display:flex;align-items:center;gap:.55rem;padding:.75rem .9rem;background:var(--s2);border:1px solid var(--border);border-radius:12px;transition:border-color .2s;}
        .habit-row.hr-done{border-color:rgba(125,184,154,.22);}
        .hr-check{width:26px;height:26px;background:var(--s3);border:1px solid var(--border2);border-radius:7px;color:var(--sage);cursor:pointer;font-size:.8rem;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
        .hr-done .hr-check{background:rgba(125,184,154,.14);}
        .hr-ico{font-size:.95rem;flex-shrink:0;}
        .hr-lbl{font-size:.82rem;flex:1;line-height:1.3;}
        .hr-streak{font-size:.7rem;color:var(--gold);flex-shrink:0;}
        .hr-dots{display:flex;gap:3px;flex-shrink:0;}
        .dot{width:6px;height:6px;border-radius:50%;background:var(--s3);border:1px solid var(--border);}
        .dot.dot-on{background:var(--sage);border-color:var(--sage);}
        .dot.dot-cur{border-color:var(--gold);}
        .st-note{font-size:.75rem;color:var(--muted);font-style:italic;text-align:center;line-height:1.6;padding:.4rem;}

        /* TRACKER */
        .tr-card{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:1rem;display:flex;flex-direction:column;gap:.65rem;}
        .tr-title{font-family:var(--fd);font-size:1.1rem;font-weight:300;}
        .tr-row{display:flex;align-items:center;justify-content:space-between;}
        .tr-lbl{font-size:.8rem;color:var(--muted);}
        .tr-btns{display:flex;gap:.35rem;}
        .tr-btn{width:36px;height:36px;background:var(--s3);border:1px solid var(--border);border-radius:9px;cursor:pointer;font-size:1.05rem;display:flex;align-items:center;justify-content:center;transition:all .15s;}
        .tr-btn.tr-sel{border-color:var(--gold);background:rgba(212,168,75,.14);}
        .tr-log{background:rgba(212,168,75,.1);border:1px solid rgba(212,168,75,.25);border-radius:20px;padding:.55rem;color:var(--gold);cursor:pointer;font-family:var(--fb);font-size:.83rem;font-weight:500;transition:background .2s;}
        .tr-srow{display:flex;justify-content:space-between;align-items:center;font-size:.83rem;}
        .tr-srow label{color:var(--muted);}
        .tr-time{background:var(--s3);border:1px solid var(--border);border-radius:8px;padding:.38rem .65rem;color:var(--text);font-family:var(--fb);font-size:.83rem;}
        .tr-history{background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:.95rem;}
        .th-title{font-size:.62rem;letter-spacing:.15em;text-transform:uppercase;color:var(--muted);margin-bottom:.6rem;}
        .th-row{display:flex;gap:.75rem;align-items:center;padding:.38rem 0;border-bottom:1px solid var(--border);}
        .th-row:last-child{border-bottom:none;}
        .th-date{font-size:.72rem;color:var(--muted);min-width:70px;}

        /* NOTES */
        .notes-intro{font-size:.82rem;color:var(--muted);font-style:italic;line-height:1.6;}
        .notes-ta{width:100%;background:var(--s2);border:1px solid var(--border);border-radius:var(--r);padding:1rem;color:var(--text);font-family:var(--fd);font-size:.88rem;line-height:1.8;resize:none;outline:none;}
        .notes-ta:focus{border-color:rgba(212,168,75,.2);}
        .notes-ta::placeholder{color:var(--muted);font-style:italic;}
        .notes-saved{font-size:.68rem;color:var(--muted);text-align:right;min-height:1em;}
      `}</style>

      <div className="app">
        {/* HEADER */}
        <header className="header">
          <div className="h-eye">{greeting}</div>
          <h1 className="h-title">Sanctuary OS</h1>
          <div className="h-date">{new Date().toLocaleDateString("en-US",{weekday:"long",month:"long",day:"numeric"})}</div>
        </header>

        {/* TRUTH PILL — only on Today tab */}
        {nav==="today"&&(
          <div className="pill">
            <span className="pill-eye">Today's Truth</span>
            <p className="pill-txt">"{TRUTH_PILLS[pill]}"</p>
            <button className="pill-next" onClick={()=>setPill(p=>(p+1)%TRUTH_PILLS.length)}>next →</button>
          </div>
        )}

        {/* MAIN PAGE */}
        <div className="page">
          {sections.map(s=>{
            const isOpen = active===s.key;
            return (
              <div key={s.key} className="acc-card">
                {/* Schedule mode toggle sits inside the schedule card header */}
                <div className="acc-head" onClick={()=>setActive(isOpen?null:s.key)}>
                  <span className="acc-ico">{s.icon}</span>
                  <div className="acc-info">
                    <span className="acc-label">{s.label}</span>
                    <span className="acc-sub">
                      {s.key==="schedule"
                        ? (schedMode==="regular"?"Regular Day · 5am–10pm":"Double Day · 5am–midnight")
                        : s.sub}
                    </span>
                  </div>
                  <span className="acc-arr">{isOpen?"▲":"▼"}</span>
                </div>
                {isOpen&&(
                  <div className="acc-body">
                    {s.key==="schedule"&&(
                      <div className="section-body" style={{paddingBottom:0}}>
                        <div className="mode-row">
                          <span className="mode-eye">Day type:</span>
                          <div className="mode-toggle">
                            <button className={`mt ${schedMode==="regular"?"mt-on":""}`} onClick={e=>{e.stopPropagation();setSchedMode("regular");}}>Regular</button>
                            <button className={`mt mt-double ${schedMode==="double"?"mt-on":""}`} onClick={e=>{e.stopPropagation();setSchedMode("double");}}>Double</button>
                          </div>
                        </div>
                      </div>
                    )}
                    {renderSection(s.key)}
                  </div>
                )}
              </div>
            );
          })}
        </div>

        {/* BOTTOM NAV */}
        <nav className="bottom-nav">
          {NAV.map(t=>(
            <button key={t.id} className={`bn-btn ${nav===t.id?"on":""}`} onClick={()=>{setNav(t.id);setActive(null);}}>
              <span className="bn-ico">{t.icon}</span>
              <span>{t.label}</span>
            </button>
          ))}
        </nav>
      </div>
    </>
  );
}

