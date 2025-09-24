#sih

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Manosahayak - Mental Health Platform</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: "Segoe UI", sans-serif; background: #f9fafb; color: #333; }

    /* Header */
    header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 15px 30px; background: white;
      border-bottom: 1px solid #e5e7eb; box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }
    header h1 { color: #15803d; font-size: 22px; font-weight: 700; }
    header .icons span { margin-left: 15px; cursor: pointer; font-size: 18px; }

    /* Navigation */
    nav {
      display: flex; flex-wrap: wrap; justify-content: center; gap: 12px;
      padding: 12px 30px; background: #dcfce7; border-bottom: 1px solid #e5e7eb;
    }
    nav button {
      display: flex; align-items: center; gap: 6px;
      padding: 8px 16px; border: none; border-radius: 20px;
      cursor: pointer; background: transparent; font-size: 14px;
      transition: all 0.2s; color: #111827;
    }
    nav button:hover { background: #bbf7d0; }
    nav button.active {
      background: #22c55e; color: white; font-weight: 600;
    }

    .container { padding: 20px 30px; max-width: 1200px; margin: auto; }
    h2.section-title { font-size: 20px; font-weight: bold; margin: 20px 0; display:flex; align-items:center; gap:10px; }

    /* Page Sections */
    .page-section {
      display: none;
    }
    .page-section.active {
      display: block;
    }

    /* ===== KNOWLEDGE CENTER STYLES ===== */
    /* Search Bar */
    .search-container {
      display: flex;
      margin: 20px 0;
      max-width: 500px;
    }
    .search-container input {
      flex: 1;
      padding: 10px 15px;
      border: 1px solid #d1d5db;
      border-radius: 8px 0 0 8px;
      font-size: 14px;
    }
    .search-container button {
      padding: 10px 15px;
      background: #15803d;
      color: white;
      border: none;
      border-radius: 0 8px 8px 0;
      cursor: pointer;
    }

    /* Filter Buttons */
    .filter-buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }
    .filter-buttons button {
      padding: 6px 12px;
      border: 1px solid #d1d5db;
      border-radius: 16px;
      background: white;
      cursor: pointer;
      font-size: 13px;
      transition: all 0.2s;
    }
    .filter-buttons button:hover {
      background: #f0fdf4;
    }
    .filter-buttons button.active {
      background: #22c55e;
      color: white;
      border-color: #22c55e;
    }

    /* Grid layout */
    .content-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
    }

    /* Featured Videos */
    .videos, .articles {
      border: 1px solid #d1d5db; border-radius: 12px; background: #fff;
      padding: 15px; box-shadow:0 2px 6px rgba(0,0,0,0.05);
    }
    .videos h3, .articles h3 {
      font-size: 16px; font-weight: 600;
      display:flex; align-items:center; gap:6px;
      margin-bottom: 12px;
    }

    .video-card {
      border: 1px solid #22c55e;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      transition: transform 0.2s;
    }
    .video-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .video-info {
      display:flex; gap:10px; align-items:center;
    }
    .video-info img {
      width:40px; height:40px; border-radius:8px;
    }
    .video-text {
      display:flex; flex-direction:column;
    }
    .video-text strong { font-size:14px; }
    .video-meta { font-size:12px; color:#555; display:flex; gap:10px; margin-top:4px; }
    .video-meta i { color:#15803d; }

    .videos button {
      width:100%; margin-top:8px;
      background:#15803d; color:white;
      border:none; padding:8px 12px;
      border-radius:8px; cursor:pointer;
      font-size:14px; font-weight:500;
    }
    .videos button:hover { background:#16a34a; }

    /* Articles */
    .article-card {
      border: 1px solid #22c55e;
      border-radius: 10px;
      padding: 10px;
      margin-bottom: 10px;
      background:#f0fdf4;
      cursor: pointer;
      transition: transform 0.2s;
    }
    .article-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    .article-card strong {
      font-size:14px;
      display:block;
      margin-bottom:4px;
    }
    .article-card .tag {
      float:right;
      background:#22c55e;
      color:white;
      padding:2px 8px;
      font-size:12px;
      border-radius:10px;
      font-weight:500;
    }
    .article-desc { font-size:13px; color:#444; margin-bottom:6px; }
    .article-time { font-size:12px; color:#15803d; }

    .articles button {
      width:100%;
      margin-top:8px;
      background:#15803d; color:white;
      border:none; padding:8px 12px;
      border-radius:8px; cursor:pointer;
      font-size:14px; font-weight:500;
    }
    .articles button:hover { background:#16a34a; }

    /* ===== COMMUNITY STYLES ===== */
    /* Community Guidelines */
    .guidelines {
      border: 1px solid #d1d5db; border-radius: 12px; background:#fff;
      margin-bottom: 20px; overflow:hidden; box-shadow:0 2px 6px rgba(0,0,0,0.05);
    }
    .guidelines img { width: 100%; height: 180px; object-fit: cover; }
    .guidelines-tags {
      display:flex; justify-content: space-around; padding:10px; background:#f0fdf4;
    }
    .guidelines-tags div {
      display:flex; align-items:center; gap:6px;
      border:1px solid #22c55e; border-radius:20px;
      padding:6px 12px; font-size:14px; font-weight:500;
    }
    .guidelines-tags div i { color:#22c55e; }

    /* Active Support Groups */
    .groups-header {
      display:flex; justify-content:space-between; align-items:center;
      margin-bottom:10px;
    }
    .groups-header h3 { font-size:16px; font-weight:600; }
    .groups-header a { font-size:14px; color:#15803d; text-decoration:none; }

    .groups-grid {
      display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:20px;
    }
    .group-card {
      border:1px solid #d1d5db; border-radius:12px;
      background:#fff; padding:15px;
      box-shadow:0 2px 6px rgba(0,0,0,0.05);
      transition: transform 0.2s;
    }
    .group-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    }
    .group-title {
      display:flex; justify-content:space-between; align-items:center;
      font-weight:600; font-size:15px; margin-bottom:6px;
    }
    .group-title span { display:flex; align-items:center; gap:8px; }
    .group-title .stats {
      display:flex; gap:10px; font-size:13px; color:#555;
    }
    .group-title .stats i { color:#15803d; }
    .group-desc { font-size:14px; color:#444; margin-bottom:6px; }
    .group-quote { font-size:13px; font-style:italic; color:#666; margin-bottom:6px; }
    .group-time { font-size:12px; color:#22c55e; margin-bottom:10px; }
    .group-card button {
      background:#15803d; color:white; border:none;
      padding:8px 14px; border-radius:6px;
      cursor:pointer; font-size:14px;
      width:100%; font-weight:500;
      transition: background 0.2s;
    }
    .group-card button:hover { background:#16a34a; }
    .group-card button.joined {
      background:#d1d5db;
      color: #666;
    }
    .group-card button.joined:hover {
      background:#9ca3af;
    }

    /* ===== DASHBOARD STYLES ===== */
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
    .card {
      border: 1px solid #e5e7eb; border-radius: 12px; padding: 20px; background: #fff;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }
    .card h3 { margin-bottom: 15px; font-size: 16px; font-weight: 600; }
    .overview-stat { text-align: center; margin-bottom: 20px; }
    .overview-stat p:first-child { font-size: 24px; font-weight: bold; }
    .progress-container { margin-bottom: 15px; }
    .progress-label { font-size: 14px; margin-bottom: 6px; }
    .progress-bar {
      width: 100%; height: 10px; background: #e5e7eb;
      border-radius: 6px; overflow: hidden;
    }
    .progress-bar span { display: block; height: 100%; border-radius: 6px; }
    
    /* Filter Controls */
    .filter-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 15px;
      margin: 20px 0;
      align-items: center;
    }
    .filter-controls select {
      padding: 8px 12px;
      border: 1px solid #d1d5db;
      border-radius: 6px;
      background: white;
      font-size: 14px;
    }
    
    /* Add Mood Button */
    .add-mood-btn {
      background: #15803d;
      color: white;
      border: none;
      padding: 8px 16px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 500;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    
    /* Modal Styles */
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.7);
      z-index: 1000;
      align-items: center;
      justify-content: center;
    }
    .modal-content {
      background: white;
      border-radius: 12px;
      padding: 20px;
      max-width: 500px;
      width: 90%;
      max-height: 80vh;
      overflow-y: auto;
    }
    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 15px;
      border-bottom: 1px solid #e5e7eb;
      padding-bottom: 10px;
    }
    .modal-header h3 {
      margin: 0;
      color: #15803d;
    }
    .close-modal {
      background: none;
      border: none;
      font-size: 24px;
      cursor: pointer;
      color: #666;
    }
    .modal-body {
      margin-bottom: 20px;
    }
    .modal-footer {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
    }
    .modal-footer button {
      padding: 8px 16px;
      border: none;
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 500;
    }
    .modal-footer .cancel-btn {
      background: #f3f4f6;
      color: #333;
    }
    .modal-footer .save-btn {
      background: #15803d;
      color: white;
    }
    
    /* Mood Rating */
    .mood-rating {
      display: flex;
      justify-content: space-between;
      margin: 15px 0;
    }
    .mood-option {
      text-align: center;
      cursor: pointer;
      padding: 10px;
      border-radius: 8px;
      transition: all 0.2s;
    }
    .mood-option:hover {
      background: #f0fdf4;
    }
    .mood-option.selected {
      background: #dcfce7;
      border: 1px solid #22c55e;
    }
    .mood-emoji {
      font-size: 24px;
      margin-bottom: 5px;
    }
    
    /* Goal Management */
    .goal-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 0;
      border-bottom: 1px solid #f3f4f6;
    }
    .goal-item:last-child {
      border-bottom: none;
    }
    .goal-actions {
      display: flex;
      gap: 10px;
    }
    .goal-actions button {
      background: none;
      border: none;
      cursor: pointer;
      font-size: 14px;
      color: #666;
    }
    .goal-actions button:hover {
      color: #15803d;
    }
    
    /* Responsive */
    @media (max-width: 768px) {
      .content-grid {
        grid-template-columns: 1fr;
      }
      .filter-controls {
        flex-direction: column;
        align-items: flex-start;
      }
      nav {
        flex-direction: column;
        align-items: center;
      }
      nav button {
        width: 100%;
        justify-content: center;
      }
      .groups-header {
        flex-direction: column;
        align-items: flex-start;
        gap: 10px;
      }
      .guidelines-tags {
        flex-direction: column;
        gap: 10px;
        align-items: center;
      }
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <h1>Manosahayak (मनोसहायक)</h1>
    <div class="icons">
      <span>🔔</span>
      <span>⚙️</span>
      <span>👤</span>
    </div>
  </header>

  <!-- Navigation -->
  <nav>
    <button data-page="overview"><i class="fa-solid fa-house"></i> Overview</button>
    <button data-page="sahara"><i class="fa-solid fa-handshake-angle"></i> Sahara</button>
    <button data-page="vyavastha"><i class="fa-solid fa-video"></i> Vyavastha</button>
    <button data-page="gyaan-kendra" class="active"><i class="fa-solid fa-book-open"></i> Gyaan Kendra</button>
    <button data-page="sangam"><i class="fa-solid fa-users"></i> Sangam</button>
    <button data-page="nirikshan"><i class="fa-solid fa-heart-pulse"></i> Nirikshan</button>
  </nav>

  <!-- Welcome Section (Common to all pages) -->
  <section class="container">
    <h2>Welcome back <span style="color:#15803d;">Priyasha!</span> 🎉</h2>
    <p style="margin-top:6px;color:#555;">How are you feeling today? Let's take care of your mental wellbeing together.</p>
  </section>

  <!-- ===== KNOWLEDGE CENTER PAGE ===== -->
  <div class="page-section active" id="gyaan-kendra-page">
    <div class="container">
      <h2 class="section-title"><i class="fa-solid fa-book-open"></i> Gyaan Kendra (ज्ञान केंद्र) – Knowledge Center</h2>

      <!-- Search Bar -->
      <div class="search-container">
        <input type="text" id="searchInput" placeholder="Search for videos, articles, or resources...">
        <button id="searchButton"><i class="fa-solid fa-search"></i></button>
      </div>

      <!-- Filter Buttons -->
      <div class="filter-buttons">
        <button class="filter-btn active" data-filter="all">All</button>
        <button class="filter-btn" data-filter="meditation">Meditation</button>
        <button class="filter-btn" data-filter="education">Education</button>
        <button class="filter-btn" data-filter="wellness">Wellness</button>
        <button class="filter-btn" data-filter="mental-health">Mental Health</button>
        <button class="filter-btn" data-filter="self-help">Self-Help</button>
        <button class="filter-btn" data-filter="psychology">Psychology</button>
      </div>

      <div class="content-grid">
        <!-- Featured Videos -->
        <div class="videos">
          <h3><i class="fa-solid fa-video"></i> Featured Videos</h3>
          
          <div class="video-card" data-category="meditation">
            <div class="video-info">
              <img src="https://img.icons8.com/color/96/yoga.png" alt="Meditation"/>
              <div class="video-text">
                <strong>5-Minute Breathing Exercise</strong>
                <div class="video-meta">
                  <span>Meditation</span> <span><i class="fa-regular fa-clock"></i> 5:23</span> <span><i class="fa-solid fa-eye"></i> 12.3k</span>
                </div>
              </div>
            </div>
          </div>

          <div class="video-card" data-category="education">
            <div class="video-info">
              <img src="https://img.icons8.com/color/96/brainstorm-skill.png" alt="Anxiety"/>
              <div class="video-text">
                <strong>Understanding Anxiety</strong>
                <div class="video-meta">
                  <span>Education</span> <span><i class="fa-regular fa-clock"></i> 12:45</span> <span><i class="fa-solid fa-eye"></i> 8.7k</span>
                </div>
              </div>
            </div>
          </div>

          <div class="video-card" data-category="wellness">
            <div class="video-info">
              <img src="https://img.icons8.com/color/96/sleeping.png" alt="Sleep"/>
              <div class="video-text">
                <strong>Sleep Hygiene Tips</strong>
                <div class="video-meta">
                  <span>Wellness</span> <span><i class="fa-regular fa-clock"></i> 8:30</span> <span><i class="fa-solid fa-eye"></i> 15.2k</span>
                </div>
              </div>
            </div>
          </div>

          <button id="viewVideos">View All Videos</button>
        </div>

        <!-- Articles -->
        <div class="articles">
          <h3><i class="fa-solid fa-newspaper"></i> Articles & Resources</h3>

          <div class="article-card" data-category="mental-health">
            <strong>10 Signs You Need Professional Help <span class="tag">Mental Health</span></strong>
            <div class="article-desc">Recognizing when to seek professional mental health support...</div>
            <div class="article-time">7 min read</div>
          </div>

          <div class="article-card" data-category="self-help">
            <strong>Building Resilience in Daily Life <span class="tag">Self-Help</span></strong>
            <div class="article-desc">Practical strategies to build emotional resilience and cope with stress...</div>
            <div class="article-time">5 min read</div>
          </div>

          <div class="article-card" data-category="psychology">
            <strong>The Science of Happiness <span class="tag">Psychology</span></strong>
            <div class="article-desc">Research-backed insights into what truly makes people happy...</div>
            <div class="article-time">6 min read</div>
          </div>

          <button id="viewArticles">Browse Articles</button>
        </div>
      </div>
    </div>
  </div>

  <!-- ===== COMMUNITY PAGE ===== -->
  <div class="page-section" id="sangam-page">
    <div class="container">
      <h2 class="section-title"><i class="fa-solid fa-users"></i> Sangam (संगम) - Peer Support Community 
        <span style="margin-left:10px; font-size:13px; background:#22c55e; color:white; padding:2px 8px; border-radius:10px;">Safe Space</span>
      </h2>

      <!-- Search and Filter -->
      <div class="search-filter-container">
        <div class="search-container">
          <input type="text" id="communitySearchInput" placeholder="Search for support groups...">
          <button id="communitySearchButton"><i class="fa-solid fa-search"></i></button>
        </div>
        <div class="filter-buttons">
          <button class="community-filter-btn active" data-filter="all">All Groups</button>
          <button class="community-filter-btn" data-filter="students">Students</button>
          <button class="community-filter-btn" data-filter="parents">Parents</button>
          <button class="community-filter-btn" data-filter="professionals">Professionals</button>
          <button class="community-filter-btn" data-filter="general">General</button>
        </div>
      </div>

      <!-- Community Guidelines -->
      <div class="guidelines">
        <img src="https://images.unsplash.com/photo-1531746790731-6c087fecd65a" alt="Community Guidelines"/>
        <div class="guidelines-tags">
          <div><i class="fa-solid fa-user-secret"></i> Anonymous & Safe</div>
          <div><i class="fa-solid fa-heart"></i> Supportive Community</div>
          <div><i class="fa-solid fa-shield-halved"></i> Moderated Groups</div>
        </div>
      </div>

      <!-- Active Support Groups -->
      <div class="groups-header">
        <h3>Active Support Groups</h3>
        <a href="#" id="viewMoreGroups">View More Groups <i class="fa-solid fa-arrow-right"></i></a>
      </div>

      <div class="groups-grid" id="groupsContainer">
        <!-- Groups will be dynamically populated -->
      </div>
    </div>
  </div>

  <!-- ===== DASHBOARD PAGE ===== -->
  <div class="page-section" id="nirikshan-page">
    <div class="container">
      <h2 class="section-title">Nirikshan (निरीक्षण) - Mental Health Analytics</h2>
      
      <!-- Filter Controls -->
      <div class="filter-controls">
        <select id="timeRange">
          <option value="week">This Week</option>
          <option value="month" selected>This Month</option>
          <option value="quarter">This Quarter</option>
        </select>
        <select id="metricType">
          <option value="all" selected>All Metrics</option>
          <option value="mood">Mood Only</option>
          <option value="goals">Goals Only</option>
        </select>
        <button class="add-mood-btn" id="addMoodBtn">
          <i class="fa-solid fa-plus"></i> Add Mood Entry
        </button>
      </div>

      <div class="grid">
        <!-- Overview -->
        <div class="card">
          <h3>Overview</h3>
          <div class="overview-stat">
            <p style="color:#22c55e;" id="avgMoodScore">8.2</p>
            <p>Avg Mood Score</p>
            <small id="moodChange">+0.5 this week</small>
          </div>
          <div class="overview-stat">
            <p style="color:#2563eb;" id="therapySessions">18</p>
            <p>Therapy Sessions</p>
            <small>This month</small>
          </div>
          <div class="overview-stat">
            <p style="color:#9333ea;" id="goalCompletion">89%</p>
            <p>Goal Completion</p>
            <small>This week</small>
          </div>
          <div class="overview-stat">
            <p style="color:#ec4899;" id="mindfulMinutes">127</p>
            <p>Mindful Minutes</p>
            <small>Today</small>
          </div>
        </div>

        <!-- Weekly Mood Trends -->
        <div class="card">
          <h3>Weekly Mood Trends</h3>
          <canvas id="moodChart" height="200"></canvas>
        </div>

        <!-- Emotion Distribution -->
        <div class="card">
          <h3>Emotion Distribution</h3>
          <canvas id="emotionChart" height="200"></canvas>
        </div>
      </div>

      <div class="grid" style="margin-top:20px;">
        <!-- Monthly Progress -->
        <div class="card">
          <h3>Monthly Progress</h3>
          <canvas id="progressChart" height="200"></canvas>
        </div>

        <!-- Personal Goals -->
        <div class="card">
          <div style="display: flex; justify-content: space-between; align-items: center;">
            <h3>Personal Goals</h3>
            <button id="addGoalBtn" style="background: none; border: none; cursor: pointer; color: #15803d;">
              <i class="fa-solid fa-plus"></i> Add Goal
            </button>
          </div>
          <div id="goalsList">
            <!-- Goals will be dynamically populated -->
          </div>
          <p style="color:#15803d; font-weight:bold; margin-top:15px;" id="overallProgress">Overall Progress: On Track</p>
        </div>
      </div>
    </div>
  </div>

  <!-- ===== MODALS (Shared across pages) ===== -->
  <!-- Content Modal (Knowledge Center) -->
  <div class="modal" id="contentModal">
    <div class="modal-content">
      <div class="modal-header">
        <h3 id="modalTitle">Content Title</h3>
        <button class="close-modal">&times;</button>
      </div>
      <div id="modalBody">
        <!-- Content will be loaded here -->
      </div>
    </div>
  </div>

  <!-- Join Group Modal (Community) -->
  <div class="modal" id="joinGroupModal">
    <div class="modal-content">
      <div class="modal-header">
        <h3 id="modalGroupTitle">Join Support Group</h3>
        <button class="close-modal">&times;</button>
      </div>
      <div class="modal-body" id="modalGroupBody">
        <!-- Group details will be loaded here -->
      </div>
      <div class="modal-footer">
        <button class="cancel-btn">Cancel</button>
        <button class="join-btn">Join Group</button>
      </div>
    </div>
  </div>

  <!-- Add Mood Modal (Dashboard) -->
  <div class="modal" id="moodModal">
    <div class="modal-content">
      <div class="modal-header">
        <h3>Add Mood Entry</h3>
        <button class="close-modal">&times;</button>
      </div>
      <div class="modal-body">
        <p>How are you feeling right now?</p>
        <div class="mood-rating">
          <div class="mood-option" data-value="1">
            <div class="mood-emoji">😢</div>
            <div>Very Low</div>
          </div>
          <div class="mood-option" data-value="3">
            <div class="mood-emoji">😕</div>
            <div>Low</div>
          </div>
          <div class="mood-option" data-value="5">
            <div class="mood-emoji">😐</div>
            <div>Neutral</div>
          </div>
          <div class="mood-option" data-value="7">
            <div class="mood-emoji">🙂</div>
            <div>Good</div>
          </div>
          <div class="mood-option" data-value="10">
            <div class="mood-emoji">😄</div>
            <div>Excellent</div>
          </div>
        </div>
        <div style="margin-top: 15px;">
          <label for="moodNotes">Notes (optional):</label>
          <textarea id="moodNotes" rows="3" style="width: 100%; padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; margin-top: 5px;"></textarea>
        </div>
      </div>
      <div class="modal-footer">
        <button class="cancel-btn">Cancel</button>
        <button class="save-btn">Save Entry</button>
      </div>
    </div>
  </div>

  <!-- Add Goal Modal (Dashboard) -->
  <div class="modal" id="goalModal">
    <div class="modal-content">
      <div class="modal-header">
        <h3 id="goalModalTitle">Add New Goal</h3>
        <button class="close-modal">&times;</button>
      </div>
      <div class="modal-body">
        <div style="margin-bottom: 15px;">
          <label for="goalTitle">Goal Title:</label>
          <input type="text" id="goalTitle" style="width: 100%; padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; margin-top: 5px;">
        </div>
        <div style="margin-bottom: 15px;">
          <label for="goalTarget">Target (per day/week):</label>
          <input type="text" id="goalTarget" style="width: 100%; padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; margin-top: 5px;">
        </div>
        <div style="margin-bottom: 15px;">
          <label for="goalProgress">Current Progress (%):</label>
          <input type="number" id="goalProgress" min="0" max="100" style="width: 100%; padding: 8px; border: 1px solid #d1d5db; border-radius: 6px; margin-top: 5px;"></div>
      </div>
      <div class="modal-footer">
        <button class="cancel-btn">Cancel</button>
        <button class="save-btn" id="saveGoalBtn">Save Goal</button>
      </div>
    </div>
  </div>

  <script>
    // ===== GLOBAL DATA =====
    // Sample content data (Knowledge Center)
    const contentData = {
      videos: [
        {
          id: 1,
          title: "5-Minute Breathing Exercise",
          category: "meditation",
          duration: "5:23",
          views: "12.3k",
          description: "A quick and effective breathing exercise to help calm your mind and reduce stress. Perfect for beginners and can be done anywhere.",
          content: `
            <div style="text-align: center; margin-bottom: 20px;">
              <img src="https://img.icons8.com/color/96/yoga.png" alt="Meditation" style="width: 80px; height: 80px;"/>
            </div>
            <p>This 5-minute breathing exercise is designed to help you center yourself and find calm amidst a busy day.</p>
            <h4>Steps:</h4>
            <ol>
              <li>Find a comfortable seated position</li>
              <li>Close your eyes and take a deep breath in through your nose</li>
              <li>Hold for a count of four</li>
              <li>Exhale slowly through your mouth for a count of six</li>
              <li>Repeat for 5 minutes</li>
            </ol>
            <p>Regular practice can help reduce anxiety and improve focus.</p>
          `
        },
        {
          id: 2,
          title: "Understanding Anxiety",
          category: "education",
          duration: "12:45",
          views: "8.7k",
          description: "Learn about the different types of anxiety, their symptoms, and evidence-based strategies for managing them.",
          content: `
            <div style="text-align: center; margin-bottom: 20px;">
              <img src="https://img.icons8.com/color/96/brainstorm-skill.png" alt="Anxiety" style="width: 80px; height: 80px;"/>
            </div>
            <p>Anxiety is a normal human emotion that everyone experiences at times. However, when anxiety becomes excessive or persistent, it can interfere with daily life.</p>
            <h4>Common Types of Anxiety:</h4>
            <ul>
              <li>Generalized Anxiety Disorder (GAD)</li>
              <li>Panic Disorder</li>
              <li>Social Anxiety Disorder</li>
              <li>Specific Phobias</li>
            </ul>
            <p>This video explores these conditions and provides practical tips for managing anxiety symptoms.</p>
          `
        },
        {
          id: 3,
          title: "Sleep Hygiene Tips",
          category: "wellness",
          duration: "8:30",
          views: "15.2k",
          description: "Improve your sleep quality with these science-backed tips for better sleep hygiene and restful nights.",
          content: `
            <div style="text-align: center; margin-bottom: 20px;">
              <img src="https://img.icons8.com/color/96/sleeping.png" alt="Sleep" style="width: 80px; height: 80px;"/>
            </div>
            <p>Good sleep is essential for mental and physical health. These tips can help you establish healthy sleep habits:</p>
            <h4>Sleep Hygiene Tips:</h4>
            <ul>
              <li>Maintain a consistent sleep schedule</li>
              <li>Create a relaxing bedtime routine</li>
              <li>Keep your bedroom cool, dark, and quiet</li>
              <li>Avoid screens before bedtime</li>
              <li>Limit caffeine and alcohol intake</li>
            </ul>
            <p>Implementing these strategies can significantly improve your sleep quality and overall wellbeing.</p>
          `
        }
      ],
      articles: [
        {
          id: 1,
          title: "10 Signs You Need Professional Help",
          category: "mental-health",
          readTime: "7 min read",
          description: "Recognizing when to seek professional mental health support...",
          content: `
            <p>Mental health is just as important as physical health, but sometimes it's hard to know when to seek professional help. Here are 10 signs that might indicate it's time to consult a mental health professional:</p>
            <ol>
              <li>Persistent feelings of sadness or hopelessness</li>
              <li>Difficulty functioning in daily life</li>
              <li>Changes in sleep or appetite</li>
              <li>Withdrawal from social activities</li>
              <li>Unexplained physical ailments</li>
              <li>Substance abuse</li>
              <li>Extreme mood swings</li>
              <li>Difficulty concentrating</li>
              <li>Thoughts of self-harm or suicide</li>
              <li>Feeling overwhelmed or unable to cope</li>
            </ol>
            <p>Remember, seeking help is a sign of strength, not weakness. Professional support can provide you with tools and strategies to improve your mental wellbeing.</p>
          `
        },
        {
          id: 2,
          title: "Building Resilience in Daily Life",
          category: "self-help",
          readTime: "5 min read",
          description: "Practical strategies to build emotional resilience and cope with stress...",
          content: `
            <p>Resilience is the ability to bounce back from adversity and adapt to challenging circumstances. Here are practical strategies to build resilience in your daily life:</p>
            <h4>Strategies for Building Resilience:</h4>
            <ul>
              <li><strong>Develop a positive outlook:</strong> Focus on what you can control and maintain hope.</li>
              <li><strong>Build strong relationships:</strong> Connect with supportive friends and family.</li>
              <li><strong>Practice self-care:</strong> Prioritize physical and emotional wellbeing.</li>
              <li><strong>Set realistic goals:</strong> Break large tasks into manageable steps.</li>
              <li><strong>Learn from experience:</strong> Reflect on past challenges and how you overcame them.</li>
              <li><strong>Develop problem-solving skills:</strong> Approach problems methodically.</li>
              <li><strong>Practice mindfulness:</strong> Stay present and reduce anxiety about the future.</li>
            </ul>
            <p>Building resilience is a process that takes time and practice, but these strategies can help you develop greater emotional strength.</p>
          `
        },
        {
          id: 3,
          title: "The Science of Happiness",
          category: "psychology",
          readTime: "6 min read",
          description: "Research-backed insights into what truly makes people happy...",
          content: `
            <p>Happiness is more than just a fleeting emotion - it's a state of wellbeing that researchers have studied extensively. Here are some science-backed insights into what truly contributes to happiness:</p>
            <h4>Key Factors in Happiness:</h4>
            <ul>
              <li><strong>Strong social connections:</strong> Meaningful relationships are one of the strongest predictors of happiness.</li>
              <li><strong>Gratitude practice:</strong> Regularly acknowledging what you're thankful for can boost happiness.</li>
              <li><strong>Acts of kindness:</strong> Helping others activates reward centers in the brain.</li>
              <li><strong>Mindfulness and presence:</strong> Being fully engaged in the present moment increases satisfaction.</li>
              <li><strong>Physical activity:</strong> Exercise releases endorphins that improve mood.</li>
              <li><strong>Purpose and meaning:</strong> Having goals and a sense of purpose contributes to long-term happiness.</li>
            </ul>
            <p>Research suggests that about 50% of our happiness is genetically determined, 10% is based on circumstances, and 40% is within our control through intentional activities and mindset.</p>
          `
        }
      ]
    };

    // Sample support groups data (Community)
    const supportGroups = [
      {
        id: 1,
        name: "Students Mental Health",
        category: "students",
        members: 234,
        activeConversations: 12,
        description: "Support group for students dealing with academic stress, exam anxiety, and campus life challenges.",
        latestPost: "Anyone else struggling with exam anxiety?",
        timeAgo: "15 min ago",
        tags: ["academic stress", "exam anxiety", "campus life"],
        guidelines: [
          "Respect everyone's academic journey",
          "Share study tips and coping strategies",
          "Maintain confidentiality about shared experiences"
        ]
      },
      {
        id: 2,
        name: "Working Parents Support",
        category: "parents",
        members: 189,
        activeConversations: 8,
        description: "Balancing work and family life discussion group for parents navigating career and parenting.",
        latestPost: "Tips for managing work-life balance",
        timeAgo: "1 hour ago",
        tags: ["work-life balance", "parenting", "career"],
        guidelines: [
          "Share practical parenting strategies",
          "Respect different parenting approaches",
          "Keep discussions focused on solutions"
        ]
      },
      {
        id: 3,
        name: "Anxiety & Depression Support",
        category: "general",
        members: 421,
        activeConversations: 23,
        description: "A safe space for individuals dealing with anxiety and depression to share experiences and coping strategies.",
        latestPost: "What helps you on difficult days?",
        timeAgo: "30 min ago",
        tags: ["anxiety", "depression", "coping strategies"],
        guidelines: [
          "Be compassionate and non-judgmental",
          "Share what has worked for you",
          "Respect different recovery journeys"
        ]
      },
      {
        id: 4,
        name: "Remote Workers Community",
        category: "professionals",
        members: 156,
        activeConversations: 5,
        description: "For professionals navigating the challenges and benefits of remote work arrangements.",
        latestPost: "How do you stay motivated working from home?",
        timeAgo: "2 hours ago",
        tags: ["remote work", "productivity", "isolation"],
        guidelines: [
          "Share productivity tips",
          "Discuss work-from-home challenges",
          "Respect professional boundaries"
        ]
      },
      {
        id: 5,
        name: "Mindfulness & Meditation",
        category: "general",
        members: 298,
        activeConversations: 15,
        description: "Group focused on mindfulness practices, meditation techniques, and mental clarity.",
        latestPost: "Favorite meditation apps?",
        timeAgo: "45 min ago",
        tags: ["mindfulness", "meditation", "mental clarity"],
        guidelines: [
          "Share meditation experiences",
          "Respect different practice styles",
          "Keep discussions focused and constructive"
        ]
      },
      {
        id: 6,
        name: "Graduate Student Support",
        category: "students",
        members: 127,
        activeConversations: 7,
        description: "Specifically for graduate students dealing with thesis pressure, research challenges, and academic life.",
        latestPost: "Thesis writing motivation tips?",
        timeAgo: "3 hours ago",
        tags: ["graduate studies", "thesis", "research"],
        guidelines: [
          "Share research strategies",
          "Respect academic integrity",
          "Support each other through challenges"
        ]
      }
    ];

    // Sample user data (Dashboard)
    const userData = {
      moodEntries: [
        { date: '2023-10-01', mood: 8, anxiety: 2, stress: 3 },
        { date: '2023-10-02', mood: 7, anxiety: 3, stress: 2 },
        { date: '2023-10-03', mood: 6, anxiety: 4, stress: 4 },
        { date: '2023-10-04', mood: 9, anxiety: 1, stress: 1 },
        { date: '2023-10-05', mood: 8, anxiety: 2, stress: 2 },
        { date: '2023-10-06', mood: 10, anxiety: 1, stress: 1 },
        { date: '2023-10-07', mood: 9, anxiety: 1, stress: 1 },
      ],
      goals: [
        { id: 1, title: 'Daily Meditation', target: '20 min/day', progress: 85 },
        { id: 2, title: 'Exercise Routine', target: '30 min/day', progress: 70 },
        { id: 3, title: 'Sleep Schedule', target: '8 hours/night', progress: 92 },
        { id: 4, title: 'Mood Tracking', target: 'Daily check-ins', progress: 78 }
      ],
      therapySessions: 18,
      mindfulMinutes: 127
    };

    // User's joined groups (Community)
    let userJoinedGroups = [1, 3]; // User is already in groups 1 and 3

    // Chart instances (Dashboard)
    let moodChart, emotionChart, progressChart;

    // ===== INITIALIZATION =====
    document.addEventListener('DOMContentLoaded', function() {
      // Initialize all pages
      initKnowledgeCenter();
      initCommunity();
      initDashboard();
      setupNavigation();
    });

    // ===== KNOWLEDGE CENTER FUNCTIONALITY =====
    function initKnowledgeCenter() {
      // DOM Elements
      const searchInput = document.getElementById('searchInput');
      const searchButton = document.getElementById('searchButton');
      const filterButtons = document.querySelectorAll('.filter-btn');
      const videoCards = document.querySelectorAll('.video-card');
      const articleCards = document.querySelectorAll('.article-card');
      const viewVideosBtn = document.getElementById('viewVideos');
      const viewArticlesBtn = document.getElementById('viewArticles');
      const modal = document.getElementById('contentModal');
      const modalTitle = document.getElementById('modalTitle');
      const modalBody = document.getElementById('modalBody');
      const closeModal = document.querySelector('.close-modal');

      // Filter functionality
      filterButtons.forEach(button => {
        button.addEventListener('click', () => {
          // Remove active class from all buttons
          filterButtons.forEach(btn => btn.classList.remove('active'));
          // Add active class to clicked button
          button.classList.add('active');
          
          const filter = button.getAttribute('data-filter');
          
          // Filter videos
          videoCards.forEach(card => {
            if (filter === 'all' || card.getAttribute('data-category') === filter) {
              card.style.display = 'flex';
            } else {
              card.style.display = 'none';
            }
          });
          
          // Filter articles
          articleCards.forEach(card => {
            if (filter === 'all' || card.getAttribute('data-category') === filter) {
              card.style.display = 'block';
            } else {
              card.style.display = 'none';
            }
          });
        });
      });

      // Search functionality
      searchButton.addEventListener('click', performSearch);
      searchInput.addEventListener('keyup', (e) => {
        if (e.key === 'Enter') {
          performSearch();
        }
      });

      function performSearch() {
        const searchTerm = searchInput.value.toLowerCase();
        
        if (searchTerm.trim() === '') {
          // If search is empty, show all content
          videoCards.forEach(card => card.style.display = 'flex');
          articleCards.forEach(card => card.style.display = 'block');
          return;
        }
        
        // Search in videos
        videoCards.forEach(card => {
          const title = card.querySelector('strong').textContent.toLowerCase();
          const category = card.querySelector('.video-meta span:first-child').textContent.toLowerCase();
          
          if (title.includes(searchTerm) || category.includes(searchTerm)) {
            card.style.display = 'flex';
          } else {
            card.style.display = 'none';
          }
        });
        
        // Search in articles
        articleCards.forEach(card => {
          const title = card.querySelector('strong').textContent.toLowerCase();
          const tag = card.querySelector('.tag').textContent.toLowerCase();
          const desc = card.querySelector('.article-desc').textContent.toLowerCase();
          
          if (title.includes(searchTerm) || tag.includes(searchTerm) || desc.includes(searchTerm)) {
            card.style.display = 'block';
          } else {
            card.style.display = 'none';
          }
        });
      }

      // Modal functionality
      function openModal(title, content) {
        modalTitle.textContent = title;
        modalBody.innerHTML = content;
        modal.style.display = 'flex';
      }

      function closeModalFunc() {
        modal.style.display = 'none';
      }

      // Add click events to video cards
      videoCards.forEach((card, index) => {
        card.addEventListener('click', () => {
          const video = contentData.videos[index];
          openModal(video.title, video.content);
        });
      });

      // Add click events to article cards
      articleCards.forEach((card, index) => {
        card.addEventListener('click', () => {
          const article = contentData.articles[index];
          openModal(article.title, article.content);
        });
      });

      // Close modal when clicking X or outside
      closeModal.addEventListener('click', closeModalFunc);
      window.addEventListener('click', (e) => {
        if (e.target === modal) {
          closeModalFunc();
        }
      });

      // View All buttons functionality
      viewVideosBtn.addEventListener('click', () => {
        alert('This would navigate to a full videos page in a complete application.');
      });

      viewArticlesBtn.addEventListener('click', () => {
        alert('This would navigate to a full articles page in a complete application.');
      });
    }

    // ===== COMMUNITY FUNCTIONALITY =====
    function initCommunity() {
      // DOM Elements
      const searchInput = document.getElementById('communitySearchInput');
      const searchButton = document.getElementById('communitySearchButton');
      const filterButtons = document.querySelectorAll('.community-filter-btn');
      const groupsContainer = document.getElementById('groupsContainer');
      const viewMoreGroups = document.getElementById('viewMoreGroups');
      const joinGroupModal = document.getElementById('joinGroupModal');
      const modalGroupTitle = document.getElementById('modalGroupTitle');
      const modalGroupBody = document.getElementById('modalGroupBody');
      const closeModal = document.querySelectorAll('.close-modal')[1];
      const cancelBtn = document.querySelectorAll('.cancel-btn')[0];
      const joinBtn = document.querySelectorAll('.join-btn')[0];

      // Render groups to the page
      function renderGroups(groups) {
        groupsContainer.innerHTML = '';
        
        if (groups.length === 0) {
          groupsContainer.innerHTML = `
            <div style="grid-column: 1 / -1; text-align: center; padding: 40px; color: #666;">
              <i class="fa-solid fa-users-slash" style="font-size: 48px; margin-bottom: 15px;"></i>
              <h3>No groups found</h3>
              <p>Try adjusting your search or filter criteria</p>
            </div>
          `;
          return;
        }
        
        groups.forEach(group => {
          const isJoined = userJoinedGroups.includes(group.id);
          const groupCard = document.createElement('div');
          groupCard.className = 'group-card';
          groupCard.setAttribute('data-category', group.category);
          groupCard.setAttribute('data-id', group.id);
          
          groupCard.innerHTML = `
            <div class="group-title">
              <span>${group.name}</span>
              <div class="stats">
                <span><i class="fa-solid fa-user-group"></i> ${group.members}</span>
                <span><i class="fa-solid fa-comment"></i> ${group.activeConversations}</span>
              </div>
            </div>
            <div class="group-desc">${group.description}</div>
            <div class="group-quote">"${group.latestPost}"</div>
            <div class="group-time">${group.timeAgo}</div>
            <button class="${isJoined ? 'joined' : ''}">${isJoined ? 'Joined' : 'Join Conversation'}</button>
          `;
          
          groupsContainer.appendChild(groupCard);
        });
      }

      // Filter functionality
      filterButtons.forEach(button => {
        button.addEventListener('click', () => {
          // Remove active class from all buttons
          filterButtons.forEach(btn => btn.classList.remove('active'));
          // Add active class to clicked button
          button.classList.add('active');
          
          const filter = button.getAttribute('data-filter');
          filterGroups(filter);
        });
      });

      // Filter groups by category
      function filterGroups(category) {
        if (category === 'all') {
          renderGroups(supportGroups);
          return;
        }
        
        const filteredGroups = supportGroups.filter(group => group.category === category);
        renderGroups(filteredGroups);
      }

      // Search groups
      function performSearch() {
        const searchTerm = searchInput.value.toLowerCase().trim();
        
        if (searchTerm === '') {
          // If search is empty, show all groups
          const activeFilter = document.querySelector('.community-filter-btn.active').getAttribute('data-filter');
          filterGroups(activeFilter);
          return;
        }
        
        const filteredGroups = supportGroups.filter(group => 
          group.name.toLowerCase().includes(searchTerm) ||
          group.description.toLowerCase().includes(searchTerm) ||
          group.tags.some(tag => tag.toLowerCase().includes(searchTerm))
        );
        
        renderGroups(filteredGroups);
      }

      // Show join group modal
      function showJoinGroupModal(group) {
        modalGroupTitle.textContent = `Join ${group.name}`;
        
        modalGroupBody.innerHTML = `
          <p><strong>Description:</strong> ${group.description}</p>
          <p><strong>Members:</strong> ${group.members} | <strong>Active Conversations:</strong> ${group.activeConversations}</p>
          
          <div style="margin: 15px 0;">
            <strong>Community Guidelines:</strong>
            <ul style="margin-top: 8px; padding-left: 20px;">
              ${group.guidelines.map(guideline => `<li>${guideline}</li>`).join('')}
            </ul>
          </div>
          
          <div style="margin: 15px 0;">
            <strong>Tags:</strong>
            <div style="display: flex; flex-wrap: wrap; gap: 5px; margin-top: 8px;">
              ${group.tags.map(tag => `<span style="background: #f0fdf4; color: #15803d; padding: 4px 8px; border-radius: 12px; font-size: 12px;">${tag}</span>`).join('')}
            </div>
          </div>
          
          <p style="font-style: italic; color: #666; margin-top: 15px;">
            By joining this group, you agree to follow the community guidelines and maintain a respectful environment.
          </p>
        `;
        
        joinGroupModal.style.display = 'flex';
        joinBtn.setAttribute('data-group-id', group.id);
      }

      // Close join group modal
      function closeJoinGroupModal() {
        joinGroupModal.style.display = 'none';
      }

      // Join group functionality
      function joinGroup() {
        const groupId = parseInt(joinBtn.getAttribute('data-group-id'));
        
        if (!userJoinedGroups.includes(groupId)) {
          userJoinedGroups.push(groupId);
          
          // Update the button text in the group card
          const groupCard = document.querySelector(`.group-card[data-id="${groupId}"] button`);
          groupCard.textContent = 'Joined';
          groupCard.classList.add('joined');
          
          // Show success message
          alert(`You've successfully joined the group!`);
        }
        
        closeJoinGroupModal();
      }

      // Setup event listeners
      searchButton.addEventListener('click', performSearch);
      searchInput.addEventListener('keyup', (e) => {
        if (e.key === 'Enter') {
          performSearch();
        }
      });

      // Join group button clicks
      groupsContainer.addEventListener('click', (e) => {
        if (e.target.tagName === 'BUTTON') {
          const groupCard = e.target.closest('.group-card');
          const groupId = parseInt(groupCard.getAttribute('data-id'));
          const group = supportGroups.find(g => g.id === groupId);
          
          if (userJoinedGroups.includes(groupId)) {
            // User is already in the group, navigate to group page
            alert(`Navigating to ${group.name} discussion page...`);
          } else {
            // Show join group modal
            showJoinGroupModal(group);
          }
        }
      });

      // Modal functionality
      closeModal.addEventListener('click', closeJoinGroupModal);
      cancelBtn.addEventListener('click', closeJoinGroupModal);
      joinBtn.addEventListener('click', joinGroup);
      
      // Close modal when clicking outside
      window.addEventListener('click', (e) => {
        if (e.target === joinGroupModal) {
          closeJoinGroupModal();
        }
      });

      // View more groups
      viewMoreGroups.addEventListener('click', (e) => {
        e.preventDefault();
        alert('This would show more groups in a complete application.');
      });

      // Initial render
      renderGroups(supportGroups);
    }

    // ===== DASHBOARD FUNCTIONALITY =====
    function initDashboard() {
      // DOM Elements
      const timeRangeSelect = document.getElementById('timeRange');
      const metricTypeSelect = document.getElementById('metricType');
      const addMoodBtn = document.getElementById('addMoodBtn');
      const addGoalBtn = document.getElementById('addGoalBtn');
      const moodModal = document.getElementById('moodModal');
      const goalModal = document.getElementById('goalModal');
      const closeModalButtons = document.querySelectorAll('.close-modal');
      const cancelButtons = document.querySelectorAll('.cancel-btn');
      const saveMoodBtn = document.querySelector('#moodModal .save-btn');
      const saveGoalBtn = document.getElementById('saveGoalBtn');
      const goalsList = document.getElementById('goalsList');
      const moodOptions = document.querySelectorAll('.mood-option');
      
      // Initialize the dashboard
      renderCharts();
      renderGoals();
      updateOverviewStats();
      setupEventListeners();

      // Render charts with current data
      function renderCharts() {
        // Weekly Mood Trends
        if (moodChart) moodChart.destroy();
        moodChart = new Chart(document.getElementById('moodChart'), {
          type: 'line',
          data: {
            labels: ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'],
            datasets: [
              { 
                label: 'Mood', 
                data: userData.moodEntries.map(entry => entry.mood), 
                borderColor:'#22c55e', 
                backgroundColor: 'rgba(34, 197, 94, 0.1)',
                fill: true, 
                tension: 0.3 
              },
              { 
                label: 'Anxiety', 
                data: userData.moodEntries.map(entry => entry.anxiety), 
                borderColor:'#ef4444', 
                backgroundColor: 'rgba(239, 68, 68, 0.1)',
                fill: true, 
                tension: 0.3 
              },
              { 
                label: 'Stress', 
                data: userData.moodEntries.map(entry => entry.stress), 
                borderColor:'#3b82f6', 
                backgroundColor: 'rgba(59, 130, 246, 0.1)',
                fill: true, 
                tension: 0.3 
              }
            ]
          },
          options: { 
            responsive: true, 
            plugins:{ legend:{ position:'bottom' } },
            scales: {
              y: {
                min: 0,
                max: 10
              }
            }
          }
        });

        // Emotion Distribution
        if (emotionChart) emotionChart.destroy();
        const emotionData = calculateEmotionDistribution();
        emotionChart = new Chart(document.getElementById('emotionChart'), {
          type: 'doughnut',
          data: {
            labels: ['Happy','Calm','Anxious','Sad','Stressed'],
            datasets: [{
              data: emotionData,
              backgroundColor: ['#22c55e','#3b82f6','#facc15','#f87171','#a78bfa']
            }]
          },
          options: { 
            responsive: true, 
            plugins:{ 
              legend:{ position:'bottom' },
              tooltip: {
                callbacks: {
                  label: function(context) {
                    return `${context.label}: ${context.raw}%`;
                  }
                }
              }
            } 
          }
        });

        // Monthly Progress
        if (progressChart) progressChart.destroy();
        progressChart = new Chart(document.getElementById('progressChart'), {
          type: 'bar',
          data: {
            labels: ['W1','W2','W3','W4'],
            datasets: [
              { 
                label: 'Goals Completed', 
                data: [2,3,3,4], 
                backgroundColor:'#22c55e' 
              },
              { 
                label: 'Therapy Sessions', 
                data: [3,2,4,3], 
                backgroundColor:'#3b82f6' 
              }
            ]
          },
          options: { 
            responsive: true, 
            plugins:{ legend:{ position:'bottom' } } 
          }
        });
      }

      // Calculate emotion distribution based on mood data
      function calculateEmotionDistribution() {
        // Simplified calculation based on mood scores
        const avgMood = userData.moodEntries.reduce((sum, entry) => sum + entry.mood, 0) / userData.moodEntries.length;
        
        if (avgMood >= 8) {
          return [40, 30, 15, 10, 5]; // Mostly happy/calm
        } else if (avgMood >= 6) {
          return [25, 30, 20, 15, 10]; // Mixed emotions
        } else {
          return [15, 20, 25, 25, 15]; // More negative emotions
        }
      }

      // Render goals list
      function renderGoals() {
        goalsList.innerHTML = '';
        
        userData.goals.forEach(goal => {
          const goalItem = document.createElement('div');
          goalItem.className = 'goal-item';
          goalItem.innerHTML = `
            <div>
              <div class="progress-label">${goal.title} (${goal.target})</div>
              <div class="progress-bar">
                <span style="width:${goal.progress}%; background:#22c55e;"></span>
              </div>
            </div>
            <div class="goal-actions">
              <button class="edit-goal" data-id="${goal.id}">
                <i class="fa-solid fa-pen"></i>
              </button>
              <button class="delete-goal" data-id="${goal.id}">
                <i class="fa-solid fa-trash"></i>
              </button>
            </div>
          `;
          goalsList.appendChild(goalItem);
        });
        
        // Update overall progress
        const avgProgress = userData.goals.reduce((sum, goal) => sum + goal.progress, 0) / userData.goals.length;
        document.getElementById('overallProgress').textContent = 
          `Overall Progress: ${avgProgress >= 80 ? 'On Track' : avgProgress >= 60 ? 'Moderate' : 'Needs Improvement'}`;
      }

      // Update overview statistics
      function updateOverviewStats() {
        const avgMood = userData.moodEntries.reduce((sum, entry) => sum + entry.mood, 0) / userData.moodEntries.length;
        document.getElementById('avgMoodScore').textContent = avgMood.toFixed(1);
        
        // Calculate mood change (simplified)
        const moodChange = (avgMood - 7.7).toFixed(1);
        document.getElementById('moodChange').textContent = 
          `${moodChange >= 0 ? '+' : ''}${moodChange} this week`;
        
        document.getElementById('therapySessions').textContent = userData.therapySessions;
        document.getElementById('mindfulMinutes').textContent = userData.mindfulMinutes;
        
        const goalCompletion = userData.goals.reduce((sum, goal) => sum + goal.progress, 0) / userData.goals.length;
        document.getElementById('goalCompletion').textContent = `${Math.round(goalCompletion)}%`;
      }

      // Setup event listeners
      function setupEventListeners() {
        // Filter controls
        timeRangeSelect.addEventListener('change', updateCharts);
        metricTypeSelect.addEventListener('change', updateCharts);

        // Mood modal
        addMoodBtn.addEventListener('click', () => {
          moodModal.style.display = 'flex';
          // Reset selection
          moodOptions.forEach(option => option.classList.remove('selected'));
        });

        // Goal modal
        addGoalBtn.addEventListener('click', () => {
          document.getElementById('goalModalTitle').textContent = 'Add New Goal';
          document.getElementById('goalTitle').value = '';
          document.getElementById('goalTarget').value = '';
          document.getElementById('goalProgress').value = '0';
          goalModal.style.display = 'flex';
        });

        // Mood selection
        moodOptions.forEach(option => {
          option.addEventListener('click', () => {
            moodOptions.forEach(opt => opt.classList.remove('selected'));
            option.classList.add('selected');
          });
        });

        // Close modals
        closeModalButtons.forEach(button => {
          button.addEventListener('click', () => {
            moodModal.style.display = 'none';
            goalModal.style.display = 'none';
          });
        });

        cancelButtons.forEach(button => {
          button.addEventListener('click', () => {
            moodModal.style.display = 'none';
            goalModal.style.display = 'none';
          });
        });

        // Save mood entry
        saveMoodBtn.addEventListener('click', () => {
          const selectedMood = document.querySelector('.mood-option.selected');
          if (!selectedMood) {
            alert('Please select a mood rating');
            return;
          }
          
          const moodValue = parseInt(selectedMood.getAttribute('data-value'));
          const notes = document.getElementById('moodNotes').value;
          
          // Add new mood entry (simplified - in real app would use current date)
          const today = new Date().toISOString().split('T')[0];
          userData.moodEntries.push({
            date: today,
            mood: moodValue,
            anxiety: Math.floor(Math.random() * 5) + 1, // Random for demo
            stress: Math.floor(Math.random() * 5) + 1   // Random for demo
          });
          
          // Update dashboard
          updateOverviewStats();
          renderCharts();
          
          moodModal.style.display = 'none';
          alert('Mood entry saved successfully!');
        });

        // Save goal
        saveGoalBtn.addEventListener('click', () => {
          const title = document.getElementById('goalTitle').value;
          const target = document.getElementById('goalTarget').value;
          const progress = parseInt(document.getElementById('goalProgress').value);
          
          if (!title || !target) {
            alert('Please fill in all required fields');
            return;
          }
          
          // Add new goal
          const newGoal = {
            id: userData.goals.length + 1,
            title,
            target,
            progress: progress || 0
          };
          
          userData.goals.push(newGoal);
          renderGoals();
          updateOverviewStats();
          
          goalModal.style.display = 'none';
          alert('Goal added successfully!');
        });

        // Goal actions (edit/delete)
        goalsList.addEventListener('click', (e) => {
          if (e.target.closest('.edit-goal')) {
            const goalId = parseInt(e.target.closest('.edit-goal').getAttribute('data-id'));
            const goal = userData.goals.find(g => g.id === goalId);
            
            if (goal) {
              document.getElementById('goalModalTitle').textContent = 'Edit Goal';
              document.getElementById('goalTitle').value = goal.title;
              document.getElementById('goalTarget').value = goal.target;
              document.getElementById('goalProgress').value = goal.progress;
              goalModal.style.display = 'flex';
              
              // Update save button to edit mode
              saveGoalBtn.textContent = 'Update Goal';
              saveGoalBtn.onclick = () => {
                goal.title = document.getElementById('goalTitle').value;
                goal.target = document.getElementById('goalTarget').value;
                goal.progress = parseInt(document.getElementById('goalProgress').value);
                
                renderGoals();
                updateOverviewStats();
                goalModal.style.display = 'none';
                alert('Goal updated successfully!');
              };
            }
          }
          
          if (e.target.closest('.delete-goal')) {
            const goalId = parseInt(e.target.closest('.delete-goal').getAttribute('data-id'));
            if (confirm('Are you sure you want to delete this goal?')) {
              userData.goals = userData.goals.filter(g => g.id !== goalId);
              renderGoals();
              updateOverviewStats();
            }
          }
        });
      }

      // Update charts based on filters
      function updateCharts() {
        // In a real application, this would filter the data based on the selected time range
        // For this demo, we'll just re-render the charts with the current data
        renderCharts();
      }
    }

    // ===== NAVIGATION FUNCTIONALITY =====
    function setupNavigation() {
      const navButtons = document.querySelectorAll('nav button');
      const pageSections = document.querySelectorAll('.page-section');
      
      navButtons.forEach(button => {
        button.addEventListener('click', () => {
          const targetPage = button.getAttribute('data-page');
          
          // Update active navigation button
          navButtons.forEach(btn => btn.classList.remove('active'));
          button.classList.add('active');
          
          // Show the corresponding page section
          pageSections.forEach(section => {
            section.classList.remove('active');
            if (section.id === `${targetPage}-page`) {
              section.classList.add('active');
            }
          });
          
          // If navigating to dashboard, reinitialize charts
          if (targetPage === 'nirikshan') {
            // Small delay to ensure the section is visible before rendering charts
            setTimeout(() => {
              if (moodChart) {
                moodChart.resize();
                emotionChart.resize();
                progressChart.resize();
              }
            }, 100);
          }
        });
      });
    }
  </script>
</body>
</html>
