<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BharatFit – Indian Gym Tracker</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@400;500;600;700&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --saffron: #FF6B35;
    --deep: #0D0D0D;
    --card: #161616;
    --card2: #1E1E1E;
    --border: #2A2A2A;
    --text: #F0EDE8;
    --muted: #7A7A7A;
    --green: #4CAF50;
    --red: #E53935;
    --gold: #FFC107;
    --blue: #2196F3;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  body { background: var(--deep); color: var(--text); font-family: 'DM Sans', sans-serif; min-height: 100vh; overflow-x: hidden; }
  
  /* HEADER */
  header {
    background: linear-gradient(135deg, #1a0800 0%, #0D0D0D 60%);
    border-bottom: 1px solid var(--border);
    padding: 0 24px;
    display: flex; align-items: center; justify-content: space-between;
    height: 64px; position: sticky; top: 0; z-index: 100;
  }
  .logo { font-family: 'Bebas Neue', sans-serif; font-size: 28px; color: var(--saffron); letter-spacing: 2px; }
  .logo span { color: var(--text); }
  .header-right { display: flex; align-items: center; gap: 16px; }
  .avatar { width:38px; height:38px; border-radius:50%; background: linear-gradient(135deg, var(--saffron), #c94a00); display:flex; align-items:center; justify-content:center; font-family:'Bebas Neue'; font-size:16px; cursor:pointer; }
  .streak { background: var(--card2); border: 1px solid var(--border); border-radius: 20px; padding: 6px 14px; font-size: 13px; color: var(--gold); font-weight: 600; display:flex; align-items:center; gap:6px; }

  /* NAV */
  nav {
    display: flex; gap: 4px; padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    overflow-x: auto; scrollbar-width: none;
    position: sticky; top: 64px; z-index: 99;
    background: var(--deep);
  }
  nav::-webkit-scrollbar { display:none; }
  .tab {
    padding: 8px 20px; border-radius: 8px; border: none; cursor: pointer;
    font-family: 'Rajdhani', sans-serif; font-weight: 700; font-size: 14px;
    letter-spacing: 0.5px; white-space: nowrap; transition: all 0.2s;
    background: transparent; color: var(--muted);
  }
  .tab.active { background: var(--saffron); color: #fff; }
  .tab:hover:not(.active) { background: var(--card2); color: var(--text); }

  /* MAIN */
  main { max-width: 900px; margin: 0 auto; padding: 24px 16px 100px; }
  .section { display: none; }
  .section.active { display: block; animation: fadeUp 0.3s ease; }
  @keyframes fadeUp { from { opacity:0; transform:translateY(12px); } to { opacity:1; transform:translateY(0); } }

  /* CARDS */
  .card { background: var(--card); border: 1px solid var(--border); border-radius: 14px; padding: 20px; margin-bottom: 16px; }
  .card-title { font-family: 'Rajdhani', sans-serif; font-size: 13px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 12px; }
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
  .grid4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }

  /* STATS */
  .stat-card { background: var(--card2); border: 1px solid var(--border); border-radius: 12px; padding: 16px; text-align: center; }
  .stat-val { font-family: 'Bebas Neue', sans-serif; font-size: 32px; color: var(--saffron); line-height: 1; }
  .stat-label { font-size: 12px; color: var(--muted); margin-top: 4px; font-weight: 500; }
  .stat-sub { font-size: 11px; color: var(--muted); margin-top: 2px; }

  /* PROGRESS RING */
  .macro-ring { display: flex; align-items: center; justify-content: center; flex-direction: column; }
  .ring-container { position: relative; width: 120px; height: 120px; }
  .ring-container svg { transform: rotate(-90deg); }
  .ring-center { position: absolute; top:50%; left:50%; transform: translate(-50%,-50%); text-align:center; }
  .ring-kcal { font-family:'Bebas Neue'; font-size:24px; color:var(--saffron); line-height:1; }
  .ring-sub { font-size:10px; color:var(--muted); }

  /* MACRO BARS */
  .macro-item { margin-bottom: 14px; }
  .macro-header { display: flex; justify-content: space-between; margin-bottom: 6px; font-size: 13px; font-weight: 500; }
  .macro-bar { height: 8px; background: var(--border); border-radius: 4px; overflow: hidden; }
  .macro-fill { height: 100%; border-radius: 4px; transition: width 0.8s ease; }
  .fill-protein { background: linear-gradient(90deg, #FF6B35, #ff9a6c); }
  .fill-carbs { background: linear-gradient(90deg, #2196F3, #64b5f6); }
  .fill-fat { background: linear-gradient(90deg, #FFC107, #ffe082); }

  /* FOOD LOG */
  .food-item { display: flex; align-items: center; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid var(--border); }
  .food-item:last-child { border-bottom: none; }
  .food-icon { width: 38px; height: 38px; border-radius: 10px; display: flex; align-items:center; justify-content:center; font-size: 18px; margin-right: 12px; flex-shrink:0; }
  .food-info { flex: 1; }
  .food-name { font-weight: 600; font-size: 14px; }
  .food-detail { font-size: 12px; color: var(--muted); }
  .food-kcal { font-family: 'Rajdhani', sans-serif; font-weight: 700; font-size: 15px; color: var(--saffron); }

  /* BUTTONS */
  .btn { padding: 10px 20px; border-radius: 8px; border: none; cursor: pointer; font-family: 'Rajdhani', sans-serif; font-weight: 700; font-size: 15px; transition: all 0.2s; }
  .btn-primary { background: var(--saffron); color: #fff; }
  .btn-primary:hover { background: #e55a25; transform: translateY(-1px); }
  .btn-ghost { background: var(--card2); color: var(--text); border: 1px solid var(--border); }
  .btn-ghost:hover { border-color: var(--saffron); color: var(--saffron); }
  .btn-sm { padding: 6px 14px; font-size: 13px; }
  .btn-full { width: 100%; padding: 14px; font-size: 16px; letter-spacing: 1px; }

  /* ADD FOOD MODAL */
  .modal-overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.7); z-index:200; align-items:center; justify-content:center; padding:16px; }
  .modal-overlay.open { display:flex; }
  .modal { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 24px; width: 100%; max-width: 480px; max-height: 80vh; overflow-y:auto; }
  .modal h3 { font-family: 'Bebas Neue'; font-size: 22px; color: var(--saffron); margin-bottom: 16px; }
  .search-box { background: var(--card2); border: 1px solid var(--border); border-radius: 8px; padding: 10px 14px; color: var(--text); font-size: 14px; width: 100%; font-family: 'DM Sans'; margin-bottom: 12px; }
  .search-box:focus { outline: none; border-color: var(--saffron); }
  .food-option { display:flex; align-items:center; justify-content:space-between; padding:10px 12px; border-radius:8px; cursor:pointer; transition:background 0.15s; }
  .food-option:hover { background: var(--card2); }
  .food-option-name { font-size:14px; font-weight:500; }
  .food-option-cal { font-size:12px; color:var(--muted); }

  /* WORKOUT */
  .workout-day { display:flex; align-items:center; gap:14px; padding:14px; border-radius:10px; border:1px solid var(--border); margin-bottom:10px; cursor:pointer; transition:all 0.2s; }
  .workout-day:hover { border-color:var(--saffron); background:rgba(255,107,53,0.05); }
  .workout-day.rest { opacity:0.5; }
  .day-badge { min-width:44px; height:44px; border-radius:10px; display:flex; align-items:center; justify-content:center; font-family:'Bebas Neue'; font-size:13px; flex-direction:column; line-height:1.1; }
  .day-badge.done { background:rgba(76,175,80,0.2); color:var(--green); border:1px solid var(--green); }
  .day-badge.today { background:var(--saffron); color:#fff; }
  .day-badge.upcoming { background:var(--card2); color:var(--muted); border:1px solid var(--border); }
  .day-badge.rest-day { background:var(--card2); color:var(--muted); border:1px solid var(--border); }
  .day-info { flex:1; }
  .day-name { font-family:'Rajdhani'; font-weight:700; font-size:16px; }
  .day-muscle { font-size:12px; color:var(--muted); }
  .day-status { font-size:12px; font-weight:600; }
  .day-status.done { color:var(--green); }
  .day-status.today { color:var(--saffron); }

  /* EXERCISES */
  .exercise-card { background:var(--card2); border-radius:10px; padding:14px; margin-bottom:8px; }
  .ex-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:8px; }
  .ex-name { font-weight:600; font-size:15px; }
  .ex-muscle { font-size:11px; color:var(--saffron); background:rgba(255,107,53,0.1); padding:2px 8px; border-radius:4px; font-weight:600; }
  .set-row { display:grid; grid-template-columns:30px 1fr 1fr 1fr; gap:8px; align-items:center; padding:6px 0; border-bottom:1px solid var(--border); font-size:13px; }
  .set-row:last-child { border-bottom:none; }
  .set-num { color:var(--muted); font-weight:600; }
  .set-input { background:var(--card); border:1px solid var(--border); border-radius:6px; padding:5px 8px; color:var(--text); font-size:13px; width:100%; text-align:center; font-family:'DM Sans'; }
  .set-input:focus { outline:none; border-color:var(--saffron); }

  /* DIET PLAN */
  .meal-section { margin-bottom: 20px; }
  .meal-time { font-family:'Bebas Neue'; font-size:20px; color:var(--saffron); margin-bottom:8px; display:flex; align-items:center; gap:8px; }
  .meal-tag { font-size:11px; background:rgba(255,107,53,0.15); color:var(--saffron); padding:2px 10px; border-radius:10px; font-family:'Rajdhani'; font-weight:700; }
  .indian-food-card { background:var(--card2); border-radius:10px; padding:12px 14px; margin-bottom:8px; display:flex; align-items:center; gap:12px; }
  .iff-icon { font-size:22px; width:40px; text-align:center; }
  .iff-info { flex:1; }
  .iff-name { font-weight:600; font-size:14px; }
  .iff-qty { font-size:12px; color:var(--muted); }
  .iff-macros { display:flex; gap:10px; margin-top:4px; }
  .macro-pill { font-size:11px; padding:2px 8px; border-radius:4px; font-weight:600; }
  .p-pill { background:rgba(255,107,53,0.15); color:#ff9a6c; }
  .c-pill { background:rgba(33,150,243,0.15); color:#64b5f6; }
  .f-pill { background:rgba(255,193,7,0.15); color:#ffe082; }
  .iff-cal { font-family:'Rajdhani'; font-weight:700; font-size:15px; color:var(--gold); white-space:nowrap; }

  /* PROGRESS */
  .progress-hero { background: linear-gradient(135deg, rgba(255,107,53,0.15), rgba(13,13,13,0)); border:1px solid rgba(255,107,53,0.3); border-radius:14px; padding:24px; margin-bottom:16px; text-align:center; }
  .progress-hero h2 { font-family:'Bebas Neue'; font-size:42px; color:var(--saffron); }
  .progress-hero p { color:var(--muted); font-size:14px; }

  .measurement-grid { display:grid; grid-template-columns:repeat(3,1fr); gap:10px; margin-bottom:16px; }
  .meas-card { background:var(--card2); border-radius:10px; padding:14px; text-align:center; border:1px solid var(--border); }
  .meas-val { font-family:'Bebas Neue'; font-size:26px; color:var(--text); }
  .meas-change { font-size:12px; font-weight:600; margin-top:2px; }
  .change-pos { color:var(--green); }
  .change-neg { color:var(--red); }
  .meas-label { font-size:11px; color:var(--muted); margin-top:2px; }

  /* CHART */
  .chart-area { background:var(--card2); border-radius:10px; padding:16px; border:1px solid var(--border); }
  .chart-title { font-family:'Rajdhani'; font-weight:700; font-size:13px; color:var(--muted); text-transform:uppercase; letter-spacing:1px; margin-bottom:12px; }
  canvas { width:100% !important; }

  /* WATER */
  .water-tracker { display:flex; gap:8px; flex-wrap:wrap; margin-top:10px; }
  .water-drop { width:36px; height:36px; border-radius:50%; border:2px solid var(--border); display:flex; align-items:center; justify-content:center; cursor:pointer; font-size:16px; transition:all 0.2s; }
  .water-drop.filled { background:rgba(33,150,243,0.25); border-color: #2196F3; }

  /* SETTINGS/PROFILE */
  .profile-header { text-align:center; padding:24px 0; }
  .profile-avatar { width:80px; height:80px; border-radius:50%; background:linear-gradient(135deg,var(--saffron),#c94a00); display:flex; align-items:center; justify-content:center; font-family:'Bebas Neue'; font-size:32px; margin:0 auto 12px; }
  .profile-name { font-family:'Bebas Neue'; font-size:28px; }
  .profile-sub { color:var(--muted); font-size:13px; margin-top:4px; }
  .input-group { margin-bottom:14px; }
  .input-label { font-size:12px; color:var(--muted); font-weight:600; text-transform:uppercase; letter-spacing:0.5px; margin-bottom:6px; display:block; }
  .input-field { background:var(--card2); border:1px solid var(--border); border-radius:8px; padding:10px 14px; color:var(--text); font-size:14px; width:100%; font-family:'DM Sans'; }
  .input-field:focus { outline:none; border-color:var(--saffron); }
  select.input-field { cursor:pointer; }

  /* BADGE SECTION */
  .badges { display:flex; gap:10px; flex-wrap:wrap; margin-top:8px; }
  .badge { background:var(--card2); border-radius:10px; padding:12px; text-align:center; width:80px; border:1px solid var(--border); }
  .badge-icon { font-size:24px; }
  .badge-name { font-size:10px; color:var(--muted); margin-top:4px; line-height:1.2; }
  .badge.earned { border-color: var(--gold); background: rgba(255,193,7,0.08); }

  /* TODAY CARD */
  .today-banner { background: linear-gradient(135deg, #1a0800 0%, #220f00 100%); border:1px solid rgba(255,107,53,0.4); border-radius:14px; padding:20px 24px; margin-bottom:20px; position:relative; overflow:hidden; }
  .today-banner::after { content:''; position:absolute; right:-30px; top:-30px; width:120px; height:120px; border-radius:50%; background:radial-gradient(circle, rgba(255,107,53,0.15), transparent); }
  .today-greeting { font-size:13px; color:var(--saffron); font-weight:600; text-transform:uppercase; letter-spacing:1px; }
  .today-name { font-family:'Bebas Neue'; font-size:30px; margin:2px 0; }
  .today-sub { font-size:13px; color:var(--muted); }
  .today-actions { display:flex; gap:10px; margin-top:14px; flex-wrap:wrap; }

  /* TAGS */
  .tag { display:inline-block; padding:4px 10px; border-radius:20px; font-size:11px; font-weight:700; font-family:'Rajdhani'; }
  .tag-goal { background:rgba(76,175,80,0.15); color:var(--green); border:1px solid rgba(76,175,80,0.3); }
  .tag-bulk { background:rgba(255,193,7,0.15); color:var(--gold); border:1px solid rgba(255,193,7,0.3); }

  /* DIVIDER */
  .divider { border:none; border-top:1px solid var(--border); margin:20px 0; }

  /* TOAST */
  .toast { position:fixed; bottom:80px; left:50%; transform:translateX(-50%); background:var(--green); color:#fff; padding:10px 20px; border-radius:8px; font-weight:600; font-size:14px; z-index:300; opacity:0; transition:opacity 0.3s; pointer-events:none; }
  .toast.show { opacity:1; }

  /* BOTTOM NAV (mobile feel) */
  .bottom-nav { position:fixed; bottom:0; left:0; right:0; background:var(--card); border-top:1px solid var(--border); display:none; z-index:99; }

  @media (max-width: 600px) {
    .grid4 { grid-template-columns: repeat(2,1fr); }
    .grid3 { grid-template-columns: 1fr 1fr; }
    .today-actions { flex-direction: column; }
    .measurement-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<header>
  <div class="logo">Bharat<span>Fit</span></div>
  <div class="header-right">
    <div class="streak">🔥 14 Days</div>
    <div class="avatar">RS</div>
  </div>
</header>

<nav id="mainNav">
  <button class="tab active" onclick="showSection('dashboard')">🏠 Dashboard</button>
  <button class="tab" onclick="showSection('calories')">🍽️ Calories</button>
  <button class="tab" onclick="showSection('diet')">🥗 Diet Plan</button>
  <button class="tab" onclick="showSection('workout')">💪 Workout</button>
  <button class="tab" onclick="showSection('progress')">📈 Progress</button>
  <button class="tab" onclick="showSection('profile')">👤 Profile</button>
</nav>

<main>

  <!-- DASHBOARD -->
  <div class="section active" id="dashboard">
    <div class="today-banner">
      <div class="today-greeting">Good Morning ☀️</div>
      <div class="today-name">Rahul Singh <span class="tag tag-bulk">Bulking</span></div>
      <div class="today-sub">Monday · Push Day · 2,800 kcal target</div>
      <div class="today-actions">
        <button class="btn btn-primary btn-sm" onclick="showSection('workout')">▶ Start Workout</button>
        <button class="btn btn-ghost btn-sm" onclick="showSection('calories')">+ Log Meal</button>
        <button class="btn btn-ghost btn-sm" onclick="showSection('progress')">📊 Check Progress</button>
      </div>
    </div>

    <div class="grid4" style="margin-bottom:16px;">
      <div class="stat-card">
        <div class="stat-val">2,140</div>
        <div class="stat-label">Calories Today</div>
        <div class="stat-sub">/ 2,800 kcal</div>
      </div>
      <div class="stat-card">
        <div class="stat-val" style="color:var(--green);">142g</div>
        <div class="stat-label">Protein</div>
        <div class="stat-sub">/ 180g goal</div>
      </div>
      <div class="stat-card">
        <div class="stat-val" style="color:var(--blue);">280g</div>
        <div class="stat-label">Carbs</div>
        <div class="stat-sub">/ 350g goal</div>
      </div>
      <div class="stat-card">
        <div class="stat-val" style="color:var(--gold);">62g</div>
        <div class="stat-label">Fat</div>
        <div class="stat-sub">/ 80g goal</div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Today's Macros Progress</div>
      <div class="macro-item">
        <div class="macro-header"><span>🥩 Protein</span><span style="color:var(--saffron)">142 / 180g</span></div>
        <div class="macro-bar"><div class="macro-fill fill-protein" style="width:79%"></div></div>
      </div>
      <div class="macro-item">
        <div class="macro-header"><span>🍚 Carbs</span><span style="color:#64b5f6">280 / 350g</span></div>
        <div class="macro-bar"><div class="macro-fill fill-carbs" style="width:80%"></div></div>
      </div>
      <div class="macro-item" style="margin-bottom:0">
        <div class="macro-header"><span>🥑 Fat</span><span style="color:var(--gold)">62 / 80g</span></div>
        <div class="macro-bar"><div class="macro-fill fill-fat" style="width:78%"></div></div>
      </div>
    </div>

    <div class="grid2">
      <div class="card">
        <div class="card-title">💧 Water Intake</div>
        <div style="font-family:'Bebas Neue';font-size:26px;color:#2196F3;">6 / 8 Glasses</div>
        <div class="water-tracker" id="waterDrops"></div>
      </div>
      <div class="card">
        <div class="card-title">🏋️ Today's Workout</div>
        <div style="font-family:'Bebas Neue';font-size:20px;color:var(--saffron);margin-bottom:6px;">Push Day A</div>
        <div style="font-size:13px;color:var(--muted);">Chest · Shoulders · Triceps</div>
        <div style="font-size:12px;color:var(--green);margin-top:8px;font-weight:600;">5 / 6 exercises done ✓</div>
        <button class="btn btn-ghost btn-sm" style="margin-top:10px;width:100%" onclick="showSection('workout')">Continue →</button>
      </div>
    </div>

    <div class="card">
      <div class="card-title">📅 Week Overview</div>
      <div style="display:flex;gap:6px;justify-content:space-between;">
        <div id="weekdays"></div>
      </div>
    </div>
  </div>

  <!-- CALORIES / FOOD LOG -->
  <div class="section" id="calories">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;">
      <div>
        <div style="font-family:'Bebas Neue';font-size:32px;">Calorie Tracker</div>
        <div style="font-size:13px;color:var(--muted);">Saturday, 28 Feb 2026</div>
      </div>
      <button class="btn btn-primary" onclick="openModal()">+ Add Food</button>
    </div>

    <div class="card" style="display:flex;align-items:center;gap:24px;flex-wrap:wrap;">
      <div class="macro-ring">
        <div class="ring-container">
          <svg width="120" height="120" viewBox="0 0 120 120">
            <circle cx="60" cy="60" r="50" fill="none" stroke="#2A2A2A" stroke-width="10"/>
            <circle cx="60" cy="60" r="50" fill="none" stroke="#FF6B35" stroke-width="10"
              stroke-dasharray="314" stroke-dashoffset="68" stroke-linecap="round"/>
          </svg>
          <div class="ring-center">
            <div class="ring-kcal">2140</div>
            <div class="ring-sub">kcal eaten</div>
          </div>
        </div>
      </div>
      <div style="flex:1;min-width:180px;">
        <div style="display:flex;justify-content:space-between;margin-bottom:10px;">
          <div style="text-align:center;">
            <div style="font-family:'Bebas Neue';font-size:22px;color:var(--saffron)">2800</div>
            <div style="font-size:11px;color:var(--muted)">GOAL</div>
          </div>
          <div style="text-align:center;">
            <div style="font-family:'Bebas Neue';font-size:22px;color:var(--green)">660</div>
            <div style="font-size:11px;color:var(--muted)">REMAINING</div>
          </div>
          <div style="text-align:center;">
            <div style="font-family:'Bebas Neue';font-size:22px;color:var(--blue)">320</div>
            <div style="font-size:11px;color:var(--muted)">BURNED</div>
          </div>
        </div>
        <div class="macro-item">
          <div class="macro-header" style="font-size:12px;"><span>Protein 142g</span><span>79%</span></div>
          <div class="macro-bar"><div class="macro-fill fill-protein" style="width:79%"></div></div>
        </div>
        <div class="macro-item">
          <div class="macro-header" style="font-size:12px;"><span>Carbs 280g</span><span>80%</span></div>
          <div class="macro-bar"><div class="macro-fill fill-carbs" style="width:80%"></div></div>
        </div>
        <div class="macro-item" style="margin-bottom:0">
          <div class="macro-header" style="font-size:12px;"><span>Fat 62g</span><span>78%</span></div>
          <div class="macro-bar"><div class="macro-fill fill-fat" style="width:78%"></div></div>
        </div>
      </div>
    </div>

    <div class="card" id="foodLog">
      <div class="card-title">Today's Food Log</div>
      <!-- Dynamically populated -->
    </div>

    <div class="card">
      <div class="card-title">💧 Water (6/8 glasses)</div>
      <div class="water-tracker" id="waterDrops2"></div>
    </div>
  </div>

  <!-- DIET PLAN -->
  <div class="section" id="diet">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:20px;flex-wrap:wrap;gap:10px;">
      <div>
        <div style="font-family:'Bebas Neue';font-size:32px;">Indian Diet Plan</div>
        <div style="font-size:13px;color:var(--muted);">Customized for Bulking · 2,800 kcal</div>
      </div>
      <div style="display:flex;gap:8px;">
        <button class="btn btn-ghost btn-sm tag-bulk" style="font-family:'Rajdhani';font-weight:700;">Bulk</button>
        <button class="btn btn-ghost btn-sm" onclick="switchDietPlan('cut')">Cut</button>
        <button class="btn btn-ghost btn-sm" onclick="switchDietPlan('maintain')">Maintain</button>
      </div>
    </div>

    <div id="dietPlanContent"></div>
  </div>

  <!-- WORKOUT -->
  <div class="section" id="workout">
    <div style="margin-bottom:20px;">
      <div style="font-family:'Bebas Neue';font-size:32px;">Workout Plan</div>
      <div style="font-size:13px;color:var(--muted);">PPL Split · 6 Days/Week</div>
    </div>

    <div id="workoutWeek"></div>

    <div class="card" style="margin-top:20px;" id="todayWorkout">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px;">
        <div>
          <div style="font-family:'Bebas Neue';font-size:24px;color:var(--saffron)">PUSH DAY A</div>
          <div style="font-size:13px;color:var(--muted)">Chest · Shoulders · Triceps</div>
        </div>
        <button class="btn btn-primary btn-sm" onclick="showToast('Workout logged! 💪')">Log Workout</button>
      </div>
      <div id="exerciseList"></div>
    </div>
  </div>

  <!-- PROGRESS -->
  <div class="section" id="progress">
    <div class="progress-hero">
      <div style="font-size:13px;color:var(--muted);margin-bottom:4px;">Week 8 of 16</div>
      <h2>Looking Stronger! 💪</h2>
      <p>You've gained 3.2 kg lean mass this cycle</p>
      <div class="badges" style="justify-content:center;margin-top:14px;">
        <div class="badge earned"><div class="badge-icon">🔥</div><div class="badge-name">14-Day Streak</div></div>
        <div class="badge earned"><div class="badge-icon">💪</div><div class="badge-name">50 Workouts</div></div>
        <div class="badge earned"><div class="badge-icon">🥗</div><div class="badge-name">Clean Eater</div></div>
        <div class="badge"><div class="badge-icon">🏆</div><div class="badge-name">100 Days</div></div>
        <div class="badge"><div class="badge-icon">⚡</div><div class="badge-name">PR Breaker</div></div>
      </div>
    </div>

    <div class="measurement-grid">
      <div class="meas-card">
        <div class="meas-val">73.2</div>
        <div class="meas-label">Weight (kg)</div>
        <div class="meas-change change-pos">▲ +3.2 kg</div>
      </div>
      <div class="meas-card">
        <div class="meas-val">16.4%</div>
        <div class="meas-label">Body Fat</div>
        <div class="meas-change change-pos">▲ +0.8%</div>
      </div>
      <div class="meas-card">
        <div class="meas-val">39.5</div>
        <div class="meas-label">Chest (in)</div>
        <div class="meas-change change-pos">▲ +1.5"</div>
      </div>
      <div class="meas-card">
        <div class="meas-val">32.0</div>
        <div class="meas-label">Waist (in)</div>
        <div class="meas-change change-neg">▼ -0.5"</div>
      </div>
      <div class="meas-card">
        <div class="meas-val">16.5</div>
        <div class="meas-label">Arms (in)</div>
        <div class="meas-change change-pos">▲ +0.75"</div>
      </div>
      <div class="meas-card">
        <div class="meas-val">25.0</div>
        <div class="meas-label">Thighs (in)</div>
        <div class="meas-change change-pos">▲ +1.0"</div>
      </div>
    </div>

    <div class="card">
      <div class="chart-title">Weight Progress (kg)</div>
      <canvas id="weightChart" height="150"></canvas>
    </div>

    <div class="card">
      <div class="chart-title">Strength Progress — Bench Press (kg)</div>
      <canvas id="strengthChart" height="150"></canvas>
    </div>

    <div class="card">
      <div class="card-title">📸 Log New Measurement</div>
      <div class="grid2">
        <div class="input-group">
          <label class="input-label">Weight (kg)</label>
          <input type="number" class="input-field" placeholder="73.2" step="0.1">
        </div>
        <div class="input-group">
          <label class="input-label">Body Fat (%)</label>
          <input type="number" class="input-field" placeholder="16.4" step="0.1">
        </div>
      </div>
      <button class="btn btn-primary btn-full" onclick="showToast('Measurements saved! 📊')">Save Measurements</button>
    </div>
  </div>

  <!-- PROFILE -->
  <div class="section" id="profile">
    <div class="card profile-header">
      <div class="profile-avatar">RS</div>
      <div class="profile-name">Rahul Singh</div>
      <div class="profile-sub">Member since Jan 2026 · Mumbai, Maharashtra</div>
      <div style="display:flex;gap:8px;justify-content:center;margin-top:10px;flex-wrap:wrap;">
        <span class="tag tag-bulk">Bulking Phase</span>
        <span class="tag tag-goal">Goal: +5kg Muscle</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Body Metrics</div>
      <div class="grid2">
        <div class="input-group">
          <label class="input-label">Age</label>
          <input class="input-field" type="number" value="24">
        </div>
        <div class="input-group">
          <label class="input-label">Gender</label>
          <select class="input-field"><option>Male</option><option>Female</option></select>
        </div>
        <div class="input-group">
          <label class="input-label">Height (cm)</label>
          <input class="input-field" type="number" value="175">
        </div>
        <div class="input-group">
          <label class="input-label">Weight (kg)</label>
          <input class="input-field" type="number" value="73.2" step="0.1">
        </div>
        <div class="input-group">
          <label class="input-label">Activity Level</label>
          <select class="input-field">
            <option>Sedentary</option>
            <option>Lightly Active</option>
            <option selected>Moderately Active</option>
            <option>Very Active</option>
          </select>
        </div>
        <div class="input-group">
          <label class="input-label">Goal</label>
          <select class="input-field" onchange="updateCalcGoal(this)">
            <option value="bulk" selected>Bulk (+500 kcal)</option>
            <option value="maintain">Maintain</option>
            <option value="cut">Cut (-500 kcal)</option>
          </select>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">📊 Calculated Targets</div>
      <div class="grid3">
        <div class="stat-card">
          <div class="stat-val" id="tdeeVal">2300</div>
          <div class="stat-label">TDEE (kcal)</div>
        </div>
        <div class="stat-card">
          <div class="stat-val" id="targetKcal">2800</div>
          <div class="stat-label">Daily Target</div>
        </div>
        <div class="stat-card">
          <div class="stat-val" id="targetProtein">180g</div>
          <div class="stat-label">Protein</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Dietary Preferences</div>
      <div class="input-group">
        <label class="input-label">Diet Type</label>
        <select class="input-field">
          <option selected>Vegetarian</option>
          <option>Non-Vegetarian</option>
          <option>Vegan</option>
          <option>Eggetarian</option>
        </select>
      </div>
      <div class="input-group">
        <label class="input-label">Allergies / Avoid</label>
        <input class="input-field" type="text" placeholder="e.g., Dairy, Gluten">
      </div>
      <div class="input-group" style="margin-bottom:0">
        <label class="input-label">Cuisine Preference</label>
        <select class="input-field">
          <option>North Indian</option>
          <option>South Indian</option>
          <option>Maharashtrian</option>
          <option>Mixed</option>
        </select>
      </div>
    </div>

    <button class="btn btn-primary btn-full" onclick="showToast('Profile updated! ✅')">Save Profile</button>
  </div>

</main>

<!-- ADD FOOD MODAL -->
<div class="modal-overlay" id="foodModal">
  <div class="modal">
    <h3>Add Food</h3>
    <div style="display:flex;gap:8px;margin-bottom:12px;">
      <button class="btn btn-primary btn-sm active-meal" id="mealBtn" onclick="">Breakfast</button>
      <button class="btn btn-ghost btn-sm" onclick="">Lunch</button>
      <button class="btn btn-ghost btn-sm" onclick="">Dinner</button>
      <button class="btn btn-ghost btn-sm" onclick="">Snack</button>
    </div>
    <input type="text" class="search-box" placeholder="Search Indian foods..." oninput="filterFoods(this.value)" id="foodSearch">
    <div id="foodSearchResults"></div>
    <button class="btn btn-ghost btn-full" style="margin-top:12px;" onclick="closeModal()">Cancel</button>
  </div>
</div>

<div class="toast" id="toast">Saved!</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<script>

// === DATA ===
const indianFoods = [
  { name: "Dal (Toor Dal)", icon: "🍲", cal: 116, p: 8, c: 18, f: 2, qty: "1 katori (100g)" },
  { name: "Paneer (100g)", icon: "🧀", cal: 265, p: 18, c: 3, f: 20, qty: "100g" },
  { name: "Boiled Egg", icon: "🥚", cal: 78, p: 6, c: 1, f: 5, qty: "1 whole" },
  { name: "Chicken Breast (grilled)", icon: "🍗", cal: 165, p: 31, c: 0, f: 4, qty: "100g" },
  { name: "Roti (Whole Wheat)", icon: "🫓", cal: 70, p: 3, c: 13, f: 1, qty: "1 roti (~30g)" },
  { name: "Basmati Rice (cooked)", icon: "🍚", cal: 130, p: 3, c: 28, f: 0, qty: "1 katori (100g)" },
  { name: "Dahi (Curd)", icon: "🥣", cal: 61, p: 3, c: 5, f: 3, qty: "1 katori (150g)" },
  { name: "Rajma", icon: "🫘", cal: 127, p: 8, c: 22, f: 1, qty: "1 katori (100g)" },
  { name: "Aloo (Boiled)", icon: "🥔", cal: 86, p: 2, c: 20, f: 0, qty: "1 medium (100g)" },
  { name: "Moong Dal Chilla", icon: "🥞", cal: 109, p: 7, c: 15, f: 2, qty: "1 piece" },
  { name: "Peanut Butter", icon: "🥜", cal: 188, p: 8, c: 6, f: 16, qty: "2 tbsp (32g)" },
  { name: "Banana", icon: "🍌", cal: 89, p: 1, c: 23, f: 0, qty: "1 medium" },
  { name: "Oats (cooked)", icon: "🌾", cal: 150, p: 5, c: 27, f: 3, qty: "1 bowl (50g dry)" },
  { name: "Milk (Full Fat)", icon: "🥛", cal: 61, p: 3, c: 5, f: 3, qty: "1 glass (200ml)" },
  { name: "Almonds", icon: "🌰", cal: 164, p: 6, c: 6, f: 14, qty: "25g (20 almonds)" },
  { name: "Sprouts (Moong)", icon: "🌱", cal: 30, p: 3, c: 6, f: 0, qty: "1 katori (50g)" },
  { name: "Whey Protein Shake", icon: "💪", cal: 120, p: 24, c: 5, f: 2, qty: "1 scoop (30g)" },
  { name: "Sabudana Khichdi", icon: "🍴", cal: 280, p: 4, c: 52, f: 8, qty: "1 bowl" },
  { name: "Palak Paneer", icon: "🥬", cal: 230, p: 14, c: 12, f: 14, qty: "1 katori" },
  { name: "Chhole (Chickpeas)", icon: "🫘", cal: 164, p: 9, c: 27, f: 3, qty: "1 katori (100g)" },
];

const foodLog = [
  { name: "Oats + Milk", icon: "🌾", cal: 211, time: "7:30 AM", meal: "Breakfast" },
  { name: "Boiled Eggs (3)", icon: "🥚", cal: 234, time: "7:30 AM", meal: "Breakfast" },
  { name: "Banana", icon: "🍌", cal: 89, time: "10:00 AM", meal: "Snack" },
  { name: "Almonds (25g)", icon: "🌰", cal: 164, time: "10:00 AM", meal: "Snack" },
  { name: "Chicken Breast", icon: "🍗", cal: 330, time: "1:00 PM", meal: "Lunch" },
  { name: "Basmati Rice", icon: "🍚", cal: 260, time: "1:00 PM", meal: "Lunch" },
  { name: "Dal + Roti (3)", icon: "🫓", cal: 326, time: "1:00 PM", meal: "Lunch" },
  { name: "Whey Protein", icon: "💪", cal: 120, time: "5:30 PM", meal: "Pre-Workout" },
  { name: "Paneer Sabzi", icon: "🧀", cal: 265, time: "8:00 PM", meal: "Dinner (so far)" },
  { name: "Dahi (150g)", icon: "🥣", cal: 91, time: "8:00 PM", meal: "Dinner" },
];

const dietPlan = {
  bulk: [
    {
      time: "7:00 AM – Pre-Workout / Breakfast",
      tag: "Breakfast",
      foods: [
        { name: "Oats with Milk", icon: "🌾", qty: "60g oats + 300ml milk", cal: 320, p: 15, c: 50, f: 8 },
        { name: "Boiled Eggs", icon: "🥚", qty: "3 whole + 2 whites", cal: 280, p: 28, c: 2, f: 16 },
        { name: "Banana", icon: "🍌", qty: "1 large", cal: 100, p: 1, c: 26, f: 0 },
      ]
    },
    {
      time: "10:30 AM – Mid-Morning Snack",
      tag: "Snack",
      foods: [
        { name: "Almonds + Walnuts", icon: "🌰", qty: "30g mixed", cal: 185, p: 5, c: 7, f: 16 },
        { name: "Dahi (Curd)", icon: "🥣", qty: "200g", cal: 120, p: 6, c: 10, f: 6 },
      ]
    },
    {
      time: "1:00 PM – Lunch",
      tag: "Lunch",
      foods: [
        { name: "Chicken Breast (grilled)", icon: "🍗", qty: "200g", cal: 330, p: 62, c: 0, f: 8 },
        { name: "Basmati Rice", icon: "🍚", qty: "2 katori cooked", cal: 260, p: 6, c: 56, f: 0 },
        { name: "Dal Tadka", icon: "🍲", qty: "1.5 katori", cal: 174, p: 12, c: 27, f: 3 },
        { name: "Salad (cucumber/tomato)", icon: "🥗", qty: "1 bowl", cal: 40, p: 2, c: 8, f: 0 },
      ]
    },
    {
      time: "4:30 PM – Pre-Workout",
      tag: "Pre-Workout",
      foods: [
        { name: "Whey Protein Shake", icon: "💪", qty: "1 scoop (30g)", cal: 120, p: 24, c: 5, f: 2 },
        { name: "Banana", icon: "🍌", qty: "1 medium", cal: 89, p: 1, c: 23, f: 0 },
      ]
    },
    {
      time: "7:30 PM – Post-Workout / Dinner",
      tag: "Post-Workout",
      foods: [
        { name: "Paneer Bhurji", icon: "🧀", qty: "150g paneer", cal: 397, p: 27, c: 5, f: 30 },
        { name: "Multigrain Roti", icon: "🫓", qty: "3 rotis", cal: 210, p: 9, c: 39, f: 3 },
        { name: "Palak Sabzi", icon: "🥬", qty: "1 katori", cal: 80, p: 4, c: 10, f: 3 },
      ]
    },
    {
      time: "10:00 PM – Before Bed",
      tag: "Snack",
      foods: [
        { name: "Milk (warm)", icon: "🥛", qty: "300ml", cal: 183, p: 9, c: 15, f: 9 },
        { name: "Peanut Butter Toast", icon: "🥜", qty: "2 tbsp + 1 brown bread", cal: 248, p: 10, c: 24, f: 18 },
      ]
    },
  ]
};

const workoutPlan = [
  { day: "Mon", name: "PUSH A", muscles: "Chest · Shoulders · Triceps", status: "done" },
  { day: "Tue", name: "PULL A", muscles: "Back · Biceps · Rear Delt", status: "done" },
  { day: "Wed", name: "LEGS A", muscles: "Quads · Hamstrings · Calves", status: "done" },
  { day: "Thu", name: "PUSH B", muscles: "Chest · Shoulders · Triceps", status: "today" },
  { day: "Fri", name: "PULL B", muscles: "Back · Biceps · Rear Delt", status: "upcoming" },
  { day: "Sat", name: "LEGS B", muscles: "Quads · Glutes · Calves", status: "upcoming" },
  { day: "Sun", name: "REST", muscles: "Active Recovery", status: "rest" },
];

const exercises = [
  { name: "Flat Bench Press", muscle: "CHEST", sets: [{ w: 60, r: 12 }, { w: 70, r: 10 }, { w: 80, r: 8 }, { w: 80, r: 6 }] },
  { name: "Incline Dumbbell Press", muscle: "UPPER CHEST", sets: [{ w: 22, r: 12 }, { w: 24, r: 10 }, { w: 26, r: 8 }] },
  { name: "Overhead Press (Barbell)", muscle: "SHOULDERS", sets: [{ w: 50, r: 10 }, { w: 55, r: 8 }, { w: 60, r: 6 }] },
  { name: "Lateral Raises", muscle: "SIDE DELT", sets: [{ w: 10, r: 15 }, { w: 12, r: 12 }, { w: 12, r: 10 }] },
  { name: "Cable Tricep Pushdown", muscle: "TRICEPS", sets: [{ w: 35, r: 15 }, { w: 40, r: 12 }, { w: 45, r: 10 }] },
  { name: "Skull Crushers", muscle: "TRICEPS", sets: [{ w: 30, r: 12 }, { w: 35, r: 10 }, { w: 35, r: 8 }] },
];

// === INIT ===
window.onload = function() {
  renderFoodLog();
  renderDietPlan();
  renderWorkoutWeek();
  renderExercises();
  initWater();
  initCharts();
  renderWeekDays();
};

function renderFoodLog() {
  const log = document.getElementById('foodLog');
  let html = '<div class="card-title">Today\'s Food Log</div>';
  let lastMeal = '';
  foodLog.forEach(f => {
    if (f.meal !== lastMeal) {
      if (lastMeal) {}
      html += `<div style="font-size:12px;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:1px;padding:8px 0 4px">${f.meal}</div>`;
      lastMeal = f.meal;
    }
    html += `<div class="food-item">
      <div class="food-icon" style="background:rgba(255,107,53,0.1)">${f.icon}</div>
      <div class="food-info">
        <div class="food-name">${f.name}</div>
        <div class="food-detail">${f.time}</div>
      </div>
      <div class="food-kcal">${f.cal} kcal</div>
    </div>`;
  });
  log.innerHTML = html;
}

function renderDietPlan() {
  const plan = dietPlan.bulk;
  let html = '';
  plan.forEach(meal => {
    html += `<div class="meal-section">
      <div class="meal-time">${meal.time} <span class="meal-tag">${meal.tag}</span></div>`;
    meal.foods.forEach(f => {
      html += `<div class="indian-food-card">
        <div class="iff-icon">${f.icon}</div>
        <div class="iff-info">
          <div class="iff-name">${f.name}</div>
          <div class="iff-qty">${f.qty}</div>
          <div class="iff-macros">
            <span class="macro-pill p-pill">P: ${f.p}g</span>
            <span class="macro-pill c-pill">C: ${f.c}g</span>
            <span class="macro-pill f-pill">F: ${f.f}g</span>
          </div>
        </div>
        <div class="iff-cal">${f.cal}</div>
      </div>`;
    });
    const totalCal = meal.foods.reduce((a, b) => a + b.cal, 0);
    html += `<div style="text-align:right;font-size:13px;color:var(--muted);padding-right:4px;margin-top:-4px;margin-bottom:8px;">Subtotal: <strong style="color:var(--saffron)">${totalCal} kcal</strong></div>`;
    html += `</div>`;
  });
  document.getElementById('dietPlanContent').innerHTML = html;
}

function renderWorkoutWeek() {
  let html = '';
  workoutPlan.forEach(w => {
    const statusClass = w.status === 'rest' ? 'rest' : '';
    const badgeClass = w.status === 'done' ? 'done' : w.status === 'today' ? 'today' : w.status === 'rest' ? 'rest-day' : 'upcoming';
    const statusIcon = w.status === 'done' ? '✓' : w.status === 'today' ? '→' : w.status === 'rest' ? '💤' : '○';
    const statusText = w.status === 'done' ? 'Done' : w.status === 'today' ? 'Today' : w.status === 'rest' ? 'Rest Day' : 'Upcoming';
    html += `<div class="workout-day ${statusClass}" onclick="selectDay('${w.day}')">
      <div class="day-badge ${badgeClass}"><div>${w.day}</div><div>${statusIcon}</div></div>
      <div class="day-info">
        <div class="day-name">${w.name}</div>
        <div class="day-muscle">${w.muscles}</div>
      </div>
      <div class="day-status ${w.status === 'done' ? 'done' : w.status === 'today' ? 'today' : ''}">${statusText}</div>
    </div>`;
  });
  document.getElementById('workoutWeek').innerHTML = html;
}

function renderExercises() {
  let html = '';
  exercises.forEach((ex, i) => {
    html += `<div class="exercise-card">
      <div class="ex-header">
        <div class="ex-name">${ex.name}</div>
        <div class="ex-muscle">${ex.muscle}</div>
      </div>
      <div class="set-row" style="color:var(--muted);font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:0.5px">
        <div>SET</div><div style="text-align:center">PREV</div><div style="text-align:center">KG</div><div style="text-align:center">REPS</div>
      </div>`;
    ex.sets.forEach((s, j) => {
      html += `<div class="set-row">
        <div class="set-num">${j + 1}</div>
        <div style="text-align:center;font-size:12px;color:var(--muted)">${s.w}×${s.r}</div>
        <input class="set-input" type="number" value="${s.w}" placeholder="kg">
        <input class="set-input" type="number" value="${s.r}" placeholder="reps">
      </div>`;
    });
    html += `</div>`;
  });
  document.getElementById('exerciseList').innerHTML = html;
}

let waterCount = 6;
function initWater() {
  ['waterDrops', 'waterDrops2'].forEach(id => {
    const el = document.getElementById(id);
    if (!el) return;
    let html = '';
    for (let i = 0; i < 8; i++) {
      html += `<div class="water-drop ${i < waterCount ? 'filled' : ''}" onclick="toggleWater(${i})" title="Glass ${i+1}">💧</div>`;
    }
    el.innerHTML = html;
  });
}

function toggleWater(idx) {
  waterCount = idx < waterCount ? idx : idx + 1;
  initWater();
}

function renderWeekDays() {
  const days = ['M', 'T', 'W', 'T', 'F', 'S', 'S'];
  const done = [true, true, true, false, false, false, false];
  let html = '<div style="display:flex;gap:6px;justify-content:space-between;width:100%">';
  days.forEach((d, i) => {
    const bg = i < 3 ? 'var(--green)' : i === 3 ? 'var(--saffron)' : 'var(--card2)';
    const c = i <= 3 ? '#fff' : 'var(--muted)';
    html += `<div style="text-align:center;flex:1">
      <div style="width:36px;height:36px;border-radius:50%;background:${bg};color:${c};display:flex;align-items:center;justify-content:center;font-weight:700;font-size:13px;margin:0 auto">${d}</div>
      <div style="font-size:10px;color:var(--muted);margin-top:4px">${i < 3 ? '✓' : i === 3 ? '→' : ''}</div>
    </div>`;
  });
  html += '</div>';
  document.querySelector('#dashboard .card:last-child').innerHTML = '<div class="card-title">📅 Week Overview</div>' + html;
}

function initCharts() {
  const chartDefaults = {
    borderColor: '#FF6B35',
    backgroundColor: 'rgba(255,107,53,0.1)',
    tension: 0.4,
    fill: true,
    pointBackgroundColor: '#FF6B35',
    pointRadius: 4,
  };

  if (document.getElementById('weightChart')) {
    new Chart(document.getElementById('weightChart'), {
      type: 'line',
      data: {
        labels: ['Wk1','Wk2','Wk3','Wk4','Wk5','Wk6','Wk7','Wk8'],
        datasets: [{ label: 'Weight (kg)', data: [70,70.3,70.8,71.2,71.5,72,72.7,73.2], ...chartDefaults }]
      },
      options: {
        plugins: { legend: { display: false } },
        scales: {
          x: { grid: { color: '#2A2A2A' }, ticks: { color: '#7A7A7A' } },
          y: { grid: { color: '#2A2A2A' }, ticks: { color: '#7A7A7A' }, min: 69, max: 75 }
        }
      }
    });

    new Chart(document.getElementById('strengthChart'), {
      type: 'line',
      data: {
        labels: ['Wk1','Wk2','Wk3','Wk4','Wk5','Wk6','Wk7','Wk8'],
        datasets: [{ label: 'Bench Press (kg)', data: [60,65,65,70,72.5,75,77.5,80], ...chartDefaults, borderColor: '#FFC107', backgroundColor: 'rgba(255,193,7,0.1)', pointBackgroundColor: '#FFC107' }]
      },
      options: {
        plugins: { legend: { display: false } },
        scales: {
          x: { grid: { color: '#2A2A2A' }, ticks: { color: '#7A7A7A' } },
          y: { grid: { color: '#2A2A2A' }, ticks: { color: '#7A7A7A' }, min: 55, max: 90 }
        }
      }
    });
  }
}

// === FOOD SEARCH ===
let filteredFoods = [...indianFoods];
function filterFoods(query) {
  filteredFoods = indianFoods.filter(f => f.name.toLowerCase().includes(query.toLowerCase()));
  renderFoodOptions();
}

function renderFoodOptions() {
  const el = document.getElementById('foodSearchResults');
  let html = '';
  (filteredFoods.length ? filteredFoods : indianFoods).slice(0, 8).forEach(f => {
    html += `<div class="food-option" onclick="addFoodToLog('${f.name}', '${f.icon}', ${f.cal})">
      <div style="display:flex;align-items:center;gap:10px">
        <span style="font-size:20px">${f.icon}</span>
        <div>
          <div class="food-option-name">${f.name}</div>
          <div class="food-option-cal">${f.qty} · P:${f.p}g C:${f.c}g F:${f.f}g</div>
        </div>
      </div>
      <div style="font-family:'Rajdhani';font-weight:700;color:var(--saffron)">${f.cal} kcal</div>
    </div>`;
  });
  el.innerHTML = html;
}

function openModal() {
  document.getElementById('foodModal').classList.add('open');
  document.getElementById('foodSearch').value = '';
  renderFoodOptions();
}
function closeModal() { document.getElementById('foodModal').classList.remove('open'); }
document.getElementById('foodModal').addEventListener('click', function(e) {
  if (e.target === this) closeModal();
});

function addFoodToLog(name, icon, cal) {
  foodLog.push({ name, icon, cal, time: 'Just now', meal: 'Added' });
  renderFoodLog();
  closeModal();
  showToast(`${icon} ${name} added!`);
}

// === UI HELPERS ===
function showSection(id) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  const tabs = { dashboard: 0, calories: 1, diet: 2, workout: 3, progress: 4, profile: 5 };
  document.querySelectorAll('.tab')[tabs[id]]?.classList.add('active');
  if (id === 'progress') setTimeout(initCharts, 100);
}

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

function selectDay(day) {
  showToast(`${day} workout selected`);
}

function updateCalcGoal(sel) {
  const goals = { bulk: [2800, 180], maintain: [2300, 160], cut: [1800, 200] };
  const [kcal, protein] = goals[sel.value];
  document.getElementById('targetKcal').textContent = kcal;
  document.getElementById('targetProtein').textContent = protein + 'g';
}

function switchDietPlan(type) {
  showToast(`Switched to ${type} plan`);
}
</script>
</body>
</html>
