# sih

#last page

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Mental Health Dashboard</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: "Segoe UI", sans-serif; background: #f9fafb; color: #333; }
    header {
      display: flex; justify-content: space-between; align-items: center;
      padding: 15px 30px; background: white;
      border-bottom: 1px solid #e5e7eb; box-shadow: 0 2px 6px rgba(0,0,0,0.05);
    }
    header h1 { color: #15803d; font-size: 22px; font-weight: 700; }
    header .icons span { margin-left: 15px; cursor: pointer; font-size: 18px; }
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
    h2.section-title { font-size: 20px; font-weight: bold; margin: 20px 0; }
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
    <button><i class="fa-solid fa-house"></i> Overview</button>
    <button><i class="fa-solid fa-handshake-angle"></i> Sahara</button>
    <button><i class="fa-solid fa-video"></i> Vyavastha</button>
    <button><i class="fa-solid fa-book-open"></i> Gyaan Kendra</button>
    <button><i class="fa-solid fa-users"></i> Sangam</button>
    <button class="active"><i class="fa-solid fa-heart-pulse"></i> Nirikshan</button>
  </nav>

  <!-- Welcome -->
  <section class="container">
    <h2>Welcome back <span style="color:#15803d;">Priyasha!</span> 🎉</h2>
    <p style="margin-top:6px;color:#555;">How are you feeling today? Let’s take care of your mental wellbeing together.</p>
  </section>

  <!-- Analytics -->
  <div class="container">
    <h2 class="section-title">Nirikshan (निरीक्षण) - Mental Health Analytics</h2>

    <div class="grid">
      <!-- Overview -->
      <div class="card">
        <div class="overview-stat">
          <p style="color:#22c55e;">8.2</p>
          <p>Avg Mood Score</p>
          <small>+0.5 this week</small>
        </div>
        <div class="overview-stat">
          <p style="color:#2563eb;">18</p>
          <p>Therapy Sessions</p>
          <small>This month</small>
        </div>
        <div class="overview-stat">
          <p style="color:#9333ea;">89%</p>
          <p>Goal Completion</p>
          <small>This week</small>
        </div>
        <div class="overview-stat">
          <p style="color:#ec4899;">127</p>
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
        <h3>Personal Goals</h3>
        <div class="progress-container">
          <div class="progress-label">Daily Meditation (20 min/day)</div>
          <div class="progress-bar"><span style="width:85%; background:#22c55e;"></span></div>
        </div>
        <div class="progress-container">
          <div class="progress-label">Exercise Routine (30 min/day)</div>
          <div class="progress-bar"><span style="width:70%; background:#2563eb;"></span></div>
        </div>
        <div class="progress-container">
          <div class="progress-label">Sleep Schedule (8 hours/night)</div>
          <div class="progress-bar"><span style="width:92%; background:#9333ea;"></span></div>
        </div>
        <div class="progress-container">
          <div class="progress-label">Mood Tracking (Daily check-ins)</div>
          <div class="progress-bar"><span style="width:78%; background:#f59e0b;"></span></div>
        </div>
        <p style="color:#15803d; font-weight:bold; margin-top:15px;">Overall Progress: On Track</p>
      </div>
    </div>
  </div>

  <!-- Chart.js Scripts -->
  <script>
    // Weekly Mood Trends
    new Chart(document.getElementById('moodChart'), {
      type: 'line',
      data: {
        labels: ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'],
        datasets: [
          { label: 'Mood', data: [6,7,5,8,9,10,9], borderColor:'#22c55e', fill:false, tension:0.3 },
          { label: 'Anxiety', data: [4,3,5,1,2,1,1], borderColor:'#ef4444', fill:false, tension:0.3 },
          { label: 'Stress', data: [3,2,4,2,1,1,1], borderColor:'#3b82f6', fill:false, tension:0.3 }
        ]
      },
      options: { responsive:true, plugins:{ legend:{ position:'bottom' } } }
    });

    // Emotion Distribution
    new Chart(document.getElementById('emotionChart'), {
      type: 'doughnut',
      data: {
        labels: ['Happy','Calm','Anxious','Sad','Stressed'],
        datasets: [{
          data: [35,25,20,12,8],
          backgroundColor: ['#22c55e','#3b82f6','#facc15','#f87171','#a78bfa']
        }]
      },
      options: { responsive:true, plugins:{ legend:{ position:'bottom' } } }
    });

    // Monthly Progress
    new Chart(document.getElementById('progressChart'), {
      type: 'bar',
      data: {
        labels: ['W1','W2','W3','W4'],
        datasets: [
          { label: 'Goals', data: [2,3,3,4], backgroundColor:'#22c55e' },
          { label: 'Therapy', data: [3,2,4,3], backgroundColor:'#3b82f6' }
        ]
      },
      options: { responsive:true, plugins:{ legend:{ position:'bottom' } } }
    });
  </script>
</body>
</html>





<<<<<<<<<<<2nd last page>>>>>>>>....


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Sangam - Peer Support Community</title>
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
    }
    .group-card button:hover { background:#16a34a; }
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
    <button><i class="fa-solid fa-house"></i> Overview</button>
    <button><i class="fa-solid fa-handshake-angle"></i> Sahara</button>
    <button><i class="fa-solid fa-video"></i> Vyavastha</button>
    <button><i class="fa-solid fa-book-open"></i> Gyaan Kendra</button>
    <button class="active"><i class="fa-solid fa-users"></i> Sangam</button>
    <button><i class="fa-solid fa-heart-pulse"></i> Nirikshan</button>
  </nav>

  <!-- Welcome -->
  <section class="container">
    <h2>Welcome back <span style="color:#15803d;">Priyasha!</span> 🎉</h2>
    <p style="margin-top:6px;color:#555;">How are you feeling today? Let’s take care of your mental wellbeing together.</p>
  </section>

  <!-- Sangam Community Section -->
  <div class="container">
    <h2 class="section-title"><i class="fa-solid fa-users"></i> Sangam (संगम) - Peer Support Community 
      <span style="margin-left:10px; font-size:13px; background:#22c55e; color:white; padding:2px 8px; border-radius:10px;">Safe Space</span>
    </h2>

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
      <a href="#">View More Groups <i class="fa-solid fa-arrow-right"></i></a>
    </div>

    <div class="groups-grid">
      <!-- Group 1 -->
      <div class="group-card">
        <div class="group-title">
          <span>Students Mental Health</span>
          <div class="stats">
            <span><i class="fa-solid fa-user-group"></i> 234</span>
            <span><i class="fa-solid fa-comment"></i> 12</span>
          </div>
        </div>
        <div class="group-desc">Support group for students dealing with academic stress</div>
        <div class="group-quote">"Anyone else struggling with exam anxiety?"</div>
        <div class="group-time">15 min ago</div>
        <button>Join Conversation</button>
      </div>

      <!-- Group 2 -->
      <div class="group-card">
        <div class="group-title">
          <span>Working Parents Support</span>
          <div class="stats">
            <span><i class="fa-solid fa-user-group"></i> 189</span>
            <span><i class="fa-solid fa-comment"></i> 8</span>
          </div>
        </div>
        <div class="group-desc">Balancing work and family life discussion group</div>
        <div class="group-quote">"Tips for managing work-life balance"</div>
        <div class="group-time">1 hour ago</div>
        <button>Join Conversation</button>
      </div>
    </div>
  </div>
</body>
</html>


<<<<<3rd last page>>>>>>>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Gyaan Kendra - Knowledge Center</title>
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
    <button><i class="fa-solid fa-house"></i> Overview</button>
    <button><i class="fa-solid fa-handshake-angle"></i> Sahara</button>
    <button><i class="fa-solid fa-video"></i> Vyavastha</button>
    <button class="active"><i class="fa-solid fa-book-open"></i> Gyaan Kendra</button>
    <button><i class="fa-solid fa-users"></i> Sangam</button>
    <button><i class="fa-solid fa-heart-pulse"></i> Nirikshan</button>
  </nav>

  <!-- Welcome -->
  <section class="container">
    <h2>Welcome back <span style="color:#15803d;">Priyasha!</span> 🎉</h2>
    <p style="margin-top:6px;color:#555;">How are you feeling today? Let’s take care of your mental wellbeing together.</p>
  </section>

  <!-- Knowledge Center -->
  <div class="container">
    <h2 class="section-title"><i class="fa-solid fa-book-open"></i> Gyaan Kendra (ज्ञान केंद्र) – Knowledge Center</h2>

    <div class="content-grid">
      <!-- Featured Videos -->
      <div class="videos">
        <h3><i class="fa-solid fa-video"></i> Featured Videos</h3>
        
        <div class="video-card">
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

        <div class="video-card">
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

        <div class="video-card">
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

        <button>View All Videos</button>
      </div>

      <!-- Articles -->
      <div class="articles">
        <h3><i class="fa-solid fa-newspaper"></i> Articles & Resources</h3>

        <div class="article-card">
          <strong>10 Signs You Need Professional Help <span class="tag">Mental Health</span></strong>
          <div class="article-desc">Recognizing when to seek professional mental health support...</div>
          <div class="article-time">7 min read</div>
        </div>

        <div class="article-card">
          <strong>Building Resilience in Daily Life <span class="tag">Self-Help</span></strong>
          <div class="article-desc">Practical strategies to build emotional resilience and cope with stress...</div>
          <div class="article-time">5 min read</div>
        </div>

        <div class="article-card">
          <strong>The Science of Happiness <span class="tag">Psychology</span></strong>
          <div class="article-desc">Research-backed insights into what truly makes people happy...</div>
          <div class="article-time">6 min read</div>
        </div>

        <button>Browse Articles</button>
      </div>
    </div>
  </div>
</body>
</html>


