<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <style>
  @import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap');

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0
  }

  :root {
    --bg: #0a0e1a;
    --surface: #111827;
    --card: #1a2235;
    --border: #2a3550;
    --accent: #4f9eff;
    --accent2: #7c3aed;
    --accent3: #10b981;
    --accent4: #f59e0b;
    --text: #f0f4ff;
    --muted: #8892b0;
    --red: #ef4444;
    --green: #10b981;
  }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden
  }

  h1,
  h2,
  h3,
  h4 {
    font-family: 'Syne', sans-serif
  }

  /* NAV */
  .nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 20px;
    background: var(--surface);
    border-bottom: 1px solid var(--border);
    position: sticky;
    top: 0;
    z-index: 100
  }

  .nav-logo {
    font-family: 'Syne', sans-serif;
    font-size: 18px;
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent
  }

  .lang-btns {
    display: flex;
    gap: 6px
  }

  .lang-btn {
    padding: 5px 10px;
    border-radius: 6px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    font-size: 11px;
    font-weight: 500;
    transition: all .2s
  }

  .lang-btn.active {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent)
  }

  /* TABS */
  .tabs {
    display: flex;
    gap: 4px;
    padding: 16px 20px 0;
    background: var(--surface);
    border-bottom: 1px solid var(--border)
  }

  .tab {
    padding: 8px 14px;
    border-radius: 8px 8px 0 0;
    border: none;
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    font-size: 13px;
    font-weight: 500;
    transition: all .2s;
    font-family: 'DM Sans', sans-serif
  }

  .tab.active {
    background: var(--bg);
    color: var(--text);
    border: 1px solid var(--border);
    border-bottom: 1px solid var(--bg);
    margin-bottom: -1px
  }

  /* MAIN */
  .main {
    padding: 20px;
    max-width: 900px;
    margin: 0 auto
  }

  /* TOPICS GRID */
  .topics-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 12px;
    margin-top: 16px
  }

  .topic-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    cursor: pointer;
    transition: all .25s;
    position: relative;
    overflow: hidden
  }

  .topic-card:hover {
    border-color: var(--accent);
    transform: translateY(-2px)
  }

  .topic-card::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    height: 3px
  }

  .topic-card.level-a1::before {
    background: var(--green)
  }

  .topic-card.level-a2::before {
    background: #06b6d4
  }

  .topic-card.level-b1::before {
    background: var(--accent)
  }

  .topic-card.level-b2::before {
    background: var(--accent2)
  }

  .topic-card.level-c1::before {
    background: var(--accent4)
  }

  .topic-icon {
    font-size: 24px;
    margin-bottom: 8px
  }

  .topic-name {
    font-size: 13px;
    font-weight: 600;
    margin-bottom: 4px
  }

  .topic-desc {
    font-size: 11px;
    color: var(--muted);
    line-height: 1.4
  }

  .topic-level {
    display: inline-block;
    font-size: 10px;
    padding: 2px 7px;
    border-radius: 20px;
    margin-top: 6px;
    font-weight: 600
  }

  .level-a1 .topic-level {
    background: rgba(16, 185, 129, .15);
    color: var(--green)
  }

  .level-a2 .topic-level {
    background: rgba(6, 182, 212, .15);
    color: #06b6d4
  }

  .level-b1 .topic-level {
    background: rgba(79, 158, 255, .15);
    color: var(--accent)
  }

  .level-b2 .topic-level {
    background: rgba(124, 58, 237, .15);
    color: var(--accent2)
  }

  .level-c1 .topic-level {
    background: rgba(245, 158, 11, .15);
    color: var(--accent4)
  }

  /* LESSON VIEW */
  .lesson-view {
    display: none
  }

  .lesson-header {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 16px
  }

  .lesson-title {
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 8px
  }

  .lesson-content {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px;
    margin-bottom: 16px;
    line-height: 1.8;
    font-size: 14px
  }

  .lesson-content h4 {
    color: var(--accent);
    margin: 12px 0 8px;
    font-size: 15px
  }

  .lesson-content .example {
    background: rgba(79, 158, 255, .08);
    border-left: 3px solid var(--accent);
    padding: 10px 14px;
    border-radius: 0 8px 8px 0;
    margin: 8px 0;
    font-style: italic
  }

  .lesson-content table {
    width: 100%;
    border-collapse: collapse;
    margin: 12px 0
  }

  .lesson-content td,
  .lesson-content th {
    padding: 8px 12px;
    border: 1px solid var(--border);
    font-size: 13px
  }

  .lesson-content th {
    background: rgba(79, 158, 255, .1);
    color: var(--accent)
  }

  .btn {
    padding: 10px 20px;
    border-radius: 8px;
    border: none;
    cursor: pointer;
    font-weight: 600;
    font-size: 13px;
    transition: all .2s;
    font-family: 'DM Sans', sans-serif
  }

  .btn-primary {
    background: var(--accent);
    color: #fff
  }

  .btn-primary:hover {
    background: #3b8df0
  }

  .btn-outline {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text)
  }

  .btn-outline:hover {
    border-color: var(--accent);
    color: var(--accent)
  }

  /* QUIZ */
  .quiz-view {
    display: none
  }

  .quiz-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px
  }

  .progress-bar {
    height: 6px;
    background: var(--border);
    border-radius: 3px;
    flex: 1;
    margin: 0 16px
  }

  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    border-radius: 3px;
    transition: width .3s
  }

  .question-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 16px
  }

  .question-num {
    font-size: 12px;
    color: var(--muted);
    margin-bottom: 8px
  }

  .question-text {
    font-size: 16px;
    font-weight: 600;
    margin-bottom: 20px;
    line-height: 1.5
  }

  .options {
    display: grid;
    gap: 10px
  }

  .option {
    padding: 12px 16px;
    border: 1px solid var(--border);
    border-radius: 8px;
    cursor: pointer;
    transition: all .2s;
    font-size: 14px;
    background: var(--surface);
    text-align: left
  }

  .option:hover {
    border-color: var(--accent);
    background: rgba(79, 158, 255, .08)
  }

  .option.correct {
    border-color: var(--green);
    background: rgba(16, 185, 129, .12);
    color: var(--green)
  }

  .option.wrong {
    border-color: var(--red);
    background: rgba(239, 68, 68, .12);
    color: var(--red)
  }

  .option.disabled {
    pointer-events: none
  }

  /* RESULTS */
  .results-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 32px;
    text-align: center
  }

  .score-circle {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    margin: 0 auto 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 32px;
    font-weight: 800;
    border: 4px solid
  }

  .score-good {
    border-color: var(--green);
    color: var(--green);
    background: rgba(16, 185, 129, .1)
  }

  .score-ok {
    border-color: var(--accent4);
    color: var(--accent4);
    background: rgba(245, 158, 11, .1)
  }

  .score-bad {
    border-color: var(--red);
    color: var(--red);
    background: rgba(239, 68, 68, .1)
  }

  /* AI CHAT */
  .chat-view {
    display: none
  }

  .chat-container {
    height: 500px;
    display: flex;
    flex-direction: column;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden
  }

  .chat-messages {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px
  }

  .msg {
    max-width: 80%;
    padding: 10px 14px;
    border-radius: 10px;
    font-size: 13px;
    line-height: 1.6
  }

  .msg-user {
    background: var(--accent);
    color: #fff;
    align-self: flex-end;
    border-radius: 10px 10px 2px 10px
  }

  .msg-ai {
    background: var(--surface);
    border: 1px solid var(--border);
    align-self: flex-start;
    border-radius: 10px 10px 10px 2px
  }

  .msg-ai strong {
    color: var(--accent)
  }

  .chat-input-row {
    display: flex;
    gap: 8px;
    padding: 12px;
    border-top: 1px solid var(--border)
  }

  .chat-input {
    flex: 1;
    padding: 10px 14px;
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--text);
    font-size: 13px;
    font-family: 'DM Sans', sans-serif;
    outline: none
  }

  .chat-input:focus {
    border-color: var(--accent)
  }

  .send-btn {
    padding: 10px 16px;
    background: var(--accent);
    color: #fff;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-size: 13px;
    font-weight: 600
  }

  .typing {
    color: var(--muted);
    font-size: 12px;
    padding: 0 16px 8px;
    font-style: italic
  }

  /* SECTION TITLE */
  .section-title {
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 4px
  }

  .section-sub {
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 16px
  }

  .filter-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 16px
  }

  .filter-btn {
    padding: 5px 12px;
    border-radius: 20px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    font-size: 12px;
    font-weight: 500;
    transition: all .2s
  }

  .filter-btn.active {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent)
  }

  .back-btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 7px 14px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    font-size: 12px;
    margin-bottom: 14px;
    transition: all .2s
  }

  .back-btn:hover {
    color: var(--text);
    border-color: var(--text)
  }

  .quick-qs {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 8px 12px;
    border-top: 1px solid var(--border)
  }

  .quick-q {
    padding: 5px 10px;
    border: 1px solid var(--border);
    border-radius: 20px;
    background: transparent;
    color: var(--muted);
    cursor: pointer;
    font-size: 11px;
    transition: all .2s
  }

  .quick-q:hover {
    border-color: var(--accent);
    color: var(--accent)
  }
</style>

<div class="nav">
  <div class="nav-logo">English school</div>
  <div style="display:flex;align-items:center;gap:12px">
    <span style="font-size:11px;color:var(--muted)" id="ai-status">● AI Online</span>
    <div class="lang-btns">
      <button class="lang-btn active" onclick="setLang('ru')">RU</button>
      <button class="lang-btn" onclick="setLang('uz')">UZ</button>
      <button class="lang-btn" onclick="setLang('en')">EN</button>
      <button class="lang-btn" onclick="setLang('tr')">TR</button>
    </div>
  </div>
</div>

<div class="tabs">
  <button class="tab active" onclick="switchTab('topics')" id="tab-topics">📚 <span data-t="topics">Темы</span></button>
  <button class="tab" onclick="switchTab('quiz')" id="tab-quiz">✏️ <span data-t="tests">Тесты</span></button>
  <button class="tab" onclick="switchTab('ai')" id="tab-ai">🤖 <span data-t="assistant">AI-Ассистент</span></button>
</div>

<div class="main">

  <!-- TOPICS TAB -->
  <div id="tab-topics-view">
    <div id="topics-list-view">
      <h2 class="section-title" data-t="allTopics">Все темы английского</h2>
      <p class="section-sub" data-t="topicsSub">Выберите тему для изучения</p>
      <div class="filter-row">
        <button class="filter-btn active" onclick="filterLevel('all',this)" data-t="all">Все</button>
        <button class="filter-btn" onclick="filterLevel('a1',this)">A1 Beginner</button>
        <button class="filter-btn" onclick="filterLevel('a2',this)">A2 Elementary</button>
        <button class="filter-btn" onclick="filterLevel('b1',this)">B1 Intermediate</button>
        <button class="filter-btn" onclick="filterLevel('b2',this)">B2 Upper-Int</button>
        <button class="filter-btn" onclick="filterLevel('c1',this)">C1 Advanced</button>
      </div>
      <div class="topics-grid" id="topicsGrid"></div>
    </div>
    <div id="lesson-view" class="lesson-view">
      <button class="back-btn" onclick="showTopicsList()">← <span data-t="back">Назад</span></button>
      <div class="lesson-header">
        <div style="display:flex;justify-content:space-between;align-items:flex-start">
          <div>
            <div id="lesson-icon" style="font-size:32px;margin-bottom:8px"></div>
            <div class="lesson-title" id="lesson-title"></div>
            <div style="font-size:13px;color:var(--muted)" id="lesson-level-text"></div>
          </div>
          <button class="btn btn-primary" onclick="startTopicQuiz()" style="white-space:nowrap" data-t="takeTest">Пройти
            тест →</button>
        </div>
      </div>
      <div class="lesson-content" id="lesson-content"></div>
      <div style="display:flex;gap:10px;margin-top:8px">
        <button class="btn btn-primary" onclick="startTopicQuiz()" data-t="takeTest">Пройти тест →</button>
        <button class="btn btn-outline" onclick="askAboutTopic()" data-t="askAI">Спросить AI</button>
      </div>
    </div>
  </div>

  <!-- QUIZ TAB -->
  <div id="tab-quiz-view" style="display:none">
    <div id="quiz-select">
      <h2 class="section-title" data-t="tests">Тесты</h2>
      <p class="section-sub" data-t="testsSub">50 вопросов по каждой теме</p>
      <div class="topics-grid" id="quizTopicsGrid"></div>
    </div>
    <div id="quiz-active" class="quiz-view" style="display:none">
      <div class="quiz-header">
        <button class="back-btn" style="margin:0" onclick="exitQuiz()">←</button>
        <div class="progress-bar">
          <div class="progress-fill" id="progressFill" style="width:0%"></div>
        </div>
        <span style="font-size:13px;color:var(--muted)" id="qCounter">1/50</span>
      </div>
      <div id="quiz-topic-label" style="font-size:13px;color:var(--muted);margin-bottom:12px;font-weight:600"></div>
      <div class="question-card">
        <div class="question-num" id="qNum"></div>
        <div class="question-text" id="qText"></div>
        <div class="options" id="qOptions"></div>
      </div>
      <div id="qFeedback" style="display:none;margin-top:8px"></div>
    </div>
    <div id="quiz-results" style="display:none">
      <button class="back-btn" onclick="exitQuiz()">← <span data-t="back">Назад</span></button>
      <div class="results-card">
        <div id="scoreCircle" class="score-circle score-good">0%</div>
        <h3 style="font-size:20px;font-weight:700;margin-bottom:8px" id="resultTitle"></h3>
        <p style="color:var(--muted);font-size:14px;margin-bottom:20px" id="resultSub"></p>
        <div id="resultStats" style="display:flex;gap:16px;justify-content:center;margin-bottom:20px"></div>
        <div style="display:flex;gap:10px;justify-content:center;flex-wrap:wrap">
          <button class="btn btn-primary" onclick="retryQuiz()" data-t="retry">Пройти снова</button>
          <button class="btn btn-outline" onclick="exitQuiz()" data-t="otherTopics">Другие темы</button>
        </div>
      </div>
    </div>
  </div>

  <!-- AI CHAT TAB -->
  <div id="tab-ai-view" style="display:none">
    <h2 class="section-title" data-t="aiTitle">AI-Ассистент</h2>
    <p class="section-sub" data-t="aiSub">Задавайте любые вопросы об английском 24/7</p>
    <div class="chat-container">
      <div class="chat-messages" id="chatMessages">
        <div class="msg msg-ai" id="welcomeMsg"></div>
      </div>
      <div id="typingIndicator" class="typing" style="display:none">AI печатает...</div>
      <div class="quick-qs" id="quickQs"></div>
      <div class="chat-input-row">
        <input class="chat-input" id="chatInput" placeholder="Напишите вопрос об английском..."
          onkeydown="if(event.key==='Enter')sendMsg()">
        <button class="send-btn" onclick="sendMsg()">→</button>
      </div>
    </div>
  </div>

</div>

<script>
  const LANGS = {
    ru: {
      topics: "Темы", tests: "Тесты", assistant: "AI-Ассистент", allTopics: "Все темы английского", topicsSub: "Выберите тему для изучения",
      testsSub: "50 вопросов по каждой теме", back: "Назад", takeTest: "Пройти тест →", askAI: "Спросить AI",
      aiTitle: "AI-Ассистент 24/7", aiSub: "Задавайте любые вопросы об английском языке", all: "Все",
      retry: "Пройти снова", otherTopics: "Другие темы",
      welcome: "Привет! 👋 Я ваш AI-ассистент по английскому языку. Работаю 24/7. Могу объяснить грамматику, помочь с произношением, перевести текст, проверить ваши предложения и многое другое. Что вас интересует?",
      quickQs: ["Как образуется Past Simple?", "Разница между a и the", "Как правильно: do or make?", "Что такое Conditionals?", "Как улучшить произношение?"]
    },
    uz: {
      topics: "Mavzular", tests: "Testlar", assistant: "AI-Yordamchi", allTopics: "Ingliz tili barcha mavzulari", topicsSub: "O'rganish uchun mavzu tanlang",
      testsSub: "Har bir mavzu bo'yicha 50 ta savol", back: "Orqaga", takeTest: "Test topshirish →", askAI: "AIdan so'rash",
      aiTitle: "AI-Yordamchi 24/7", aiSub: "Ingliz tili haqida istalgan savolni bering", all: "Barchasi",
      retry: "Qayta topshirish", otherTopics: "Boshqa mavzular",
      welcome: "Salom! 👋 Men sizning ingliz tili bo'yicha AI-yordamchingizman. 24/7 ishlayman. Grammatikani tushuntira olaman, talaffuzga yordam beraman, matnni tarjima qilaman va boshqa ko'p narsalarni. Nima qiziqtiradi?",
      quickQs: ["Past Simple qanday hosil bo'ladi?", "a va the farqi", "do yoki make: qaysi to'g'ri?", "Conditionals nima?", "Talaffuzni qanday yaxshilash mumkin?"]
    },
    en: {
      topics: "Topics", tests: "Tests", assistant: "AI Assistant", allTopics: "All English Topics", topicsSub: "Choose a topic to study",
      testsSub: "50 questions per topic", back: "Back", takeTest: "Take Test →", askAI: "Ask AI",
      aiTitle: "AI Assistant 24/7", aiSub: "Ask any question about English anytime", all: "All",
      retry: "Try Again", otherTopics: "Other Topics",
      welcome: "Hello! 👋 I'm your English learning AI assistant. I'm available 24/7. I can explain grammar, help with pronunciation, translate text, check your sentences and much more. What would you like to know?",
      quickQs: ["How to form Past Simple?", "Difference between a and the", "Do or make: which is correct?", "What are Conditionals?", "How to improve pronunciation?"]
    },
    tr: {
      topics: "Konular", tests: "Testler", assistant: "AI Asistan", allTopics: "Tüm İngilizce Konuları", topicsSub: "Çalışmak için bir konu seçin",
      testsSub: "Her konu için 50 soru", back: "Geri", takeTest: "Test Yap →", askAI: "AI'ya Sor",
      aiTitle: "AI Asistan 24/7", aiSub: "İngilizce hakkında her soruyu 7/24 sorun", all: "Tümü",
      retry: "Tekrar Dene", otherTopics: "Diğer Konular",
      welcome: "Merhaba! 👋 İngilizce öğrenme AI asistanınızım. 7/24 hizmetinizdeyim. Gramer açıklayabilirim, telaffuz konusunda yardımcı olabilirim, metin çevirebilirim ve çok daha fazlasını yapabilirim. Ne öğrenmek istersiniz?",
      quickQs: ["Past Simple nasıl oluşturulur?", "a ve the arasındaki fark", "Do mu make mi: hangisi doğru?", "Conditionals nedir?", "Telaffuz nasıl geliştirilir?"]
    }
  };

  const TOPICS = [
    {
      id: 'alphabet', icon: '🔤', level: 'a1', en: 'Alphabet & Sounds', ru: 'Алфавит и звуки', uz: 'Alifbo va tovushlar', tr: 'Alfabe ve Sesler',
      content: {
        ru: `<h4>Английский алфавит</h4>
<p>В английском алфавите 26 букв: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z</p>
<h4>Гласные буквы</h4>
<p>A, E, I, O, U — основные гласные. В зависимости от позиции они читаются по-разному.</p>
<h4>Основные правила чтения</h4>
<table><tr><th>Буква</th><th>Звук</th><th>Пример</th></tr>
<tr><td>A</td><td>[æ] или [eɪ]</td><td>cat, cake</td></tr>
<tr><td>E</td><td>[e] или [iː]</td><td>bed, here</td></tr>
<tr><td>I</td><td>[ɪ] или [aɪ]</td><td>big, bike</td></tr>
<tr><td>O</td><td>[ɒ] или [oʊ]</td><td>hot, home</td></tr>
<tr><td>U</td><td>[ʌ] или [juː]</td><td>cup, cute</td></tr></table>
<h4>Полезные фразы</h4>
<div class="example">How do you spell your name? — Как пишется ваше имя?</div>
<div class="example">Could you spell that, please? — Можете произнести по буквам?</div>`,
        uz: `<h4>Ingliz alifbosi</h4><p>Ingliz alifbosida 26 ta harf bor: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z</p>
<h4>Unli harflar</h4><p>A, E, I, O, U — asosiy unlilar.</p>
<div class="example">How do you spell your name? — Ismingiz qanday yoziladi?</div>`,
        en: `<h4>The English Alphabet</h4><p>26 letters: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z</p>
<h4>Vowels</h4><p>A, E, I, O, U — the five vowels. They can have long or short sounds.</p>
<div class="example">How do you spell your name? — Used when asking someone to spell a word.</div>`,
        tr: `<h4>İngiliz Alfabesi</h4><p>26 harf: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z</p>
<h4>Ünlüler</h4><p>A, E, I, O, U — beş ünlü harf. Uzun veya kısa ses çıkarabilirler.</p>
<div class="example">How do you spell your name? — İsmini nasıl yazarsın?</div>`
      }
    },

    {
      id: 'greetings', icon: '👋', level: 'a1', en: 'Greetings & Introductions', ru: 'Приветствия и знакомство', uz: 'Salomlashish va tanishish', tr: 'Selamlaşma ve Tanışma',
      content: {
        ru: `<h4>Приветствия</h4>
<table><tr><th>Английский</th><th>Русский</th><th>Время использования</th></tr>
<tr><td>Hello / Hi</td><td>Привет</td><td>Любое время</td></tr>
<tr><td>Good morning</td><td>Доброе утро</td><td>До 12:00</td></tr>
<tr><td>Good afternoon</td><td>Добрый день</td><td>12:00–18:00</td></tr>
<tr><td>Good evening</td><td>Добрый вечер</td><td>После 18:00</td></tr>
<tr><td>Good night</td><td>Спокойной ночи</td><td>Прощание ночью</td></tr></table>
<h4>Знакомство</h4>
<div class="example">My name is Anna. — Меня зовут Анна.</div>
<div class="example">Nice to meet you! — Приятно познакомиться!</div>
<div class="example">Where are you from? — Откуда вы?</div>
<div class="example">I'm from Russia. — Я из России.</div>
<h4>Как дела?</h4>
<div class="example">How are you? — I'm fine, thank you!</div>
<div class="example">How's it going? — Pretty good, thanks!</div>`,
        uz: `<h4>Salomlashish</h4>
<table><tr><th>Inglizcha</th><th>O'zbekcha</th></tr>
<tr><td>Hello / Hi</td><td>Salom</td></tr>
<tr><td>Good morning</td><td>Xayrli tong</td></tr>
<tr><td>Good afternoon</td><td>Xayrli kun</td></tr>
<tr><td>Good evening</td><td>Xayrli oqshom</td></tr></table>
<div class="example">My name is Bobur. — Mening ismim Bobur.</div>
<div class="example">Nice to meet you! — Tanishganimdan xursandman!</div>`,
        en: `<h4>Greetings</h4>
<table><tr><th>Phrase</th><th>Usage</th></tr>
<tr><td>Hello / Hi</td><td>Anytime</td></tr>
<tr><td>Good morning</td><td>Before noon</td></tr>
<tr><td>Good afternoon</td><td>Noon to 6pm</td></tr>
<tr><td>Good evening</td><td>After 6pm</td></tr></table>
<div class="example">My name is Sarah. Nice to meet you!</div>
<div class="example">How are you? — I'm doing well, thanks!</div>`,
        tr: `<h4>Selamlaşma</h4>
<table><tr><th>İfade</th><th>Türkçe</th></tr>
<tr><td>Hello / Hi</td><td>Merhaba</td></tr>
<tr><td>Good morning</td><td>Günaydın</td></tr>
<tr><td>Good afternoon</td><td>İyi günler</td></tr>
<tr><td>Good evening</td><td>İyi akşamlar</td></tr></table>
<div class="example">My name is Ali. Nice to meet you! — Adım Ali. Tanıştığımıza memnun oldum!</div>`
      }
    },

    {
      id: 'numbers', icon: '🔢', level: 'a1', en: 'Numbers & Counting', ru: 'Числа и счёт', uz: 'Sonlar va hisoblash', tr: 'Sayılar ve Sayma',
      content: {
        ru: `<h4>Числа 1–20</h4>
<table><tr><th>Цифра</th><th>Слово</th><th>Цифра</th><th>Слово</th></tr>
<tr><td>1</td><td>one</td><td>11</td><td>eleven</td></tr>
<tr><td>2</td><td>two</td><td>12</td><td>twelve</td></tr>
<tr><td>3</td><td>three</td><td>13</td><td>thirteen</td></tr>
<tr><td>4</td><td>four</td><td>14</td><td>fourteen</td></tr>
<tr><td>5</td><td>five</td><td>15</td><td>fifteen</td></tr>
<tr><td>6</td><td>six</td><td>20</td><td>twenty</td></tr>
<tr><td>7</td><td>seven</td><td>30</td><td>thirty</td></tr>
<tr><td>8</td><td>eight</td><td>100</td><td>one hundred</td></tr></table>
<h4>Большие числа</h4>
<div class="example">1,000 = one thousand</div>
<div class="example">1,000,000 = one million</div>
<div class="example">How old are you? I'm twenty-five (25).</div>`,
        uz: `<h4>1 dan 20 gacha sonlar</h4>
<p>1-one, 2-two, 3-three, 4-four, 5-five, 6-six, 7-seven, 8-eight, 9-nine, 10-ten</p>
<p>11-eleven, 12-twelve, 13-thirteen, 14-fourteen, 15-fifteen, 20-twenty, 100-hundred</p>
<div class="example">How old are you? — Nechasiz? / I am twenty years old.</div>`,
        en: `<h4>Numbers 1-20</h4>
<p>1-one, 2-two, 3-three, 4-four, 5-five, 6-six, 7-seven, 8-eight, 9-nine, 10-ten, 11-eleven, 12-twelve, 13-thirteen, 14-fourteen, 15-fifteen, 16-sixteen, 17-seventeen, 18-eighteen, 19-nineteen, 20-twenty</p>
<h4>Larger Numbers</h4>
<div class="example">100 = one hundred, 1000 = one thousand, 1,000,000 = one million</div>`,
        tr: `<h4>1'den 20'ye Sayılar</h4>
<p>1-one, 2-two, 3-three, 4-four, 5-five, 6-six, 7-seven, 8-eight, 9-nine, 10-ten</p>
<div class="example">How old are you? — Kaç yaşındasın? / I am twenty-five years old.</div>`
      }
    },

    {
      id: 'present-simple', icon: '🕐', level: 'a2', en: 'Present Simple', ru: 'Present Simple', uz: "Present Simple", tr: 'Present Simple',
      content: {
        ru: `<h4>Что такое Present Simple?</h4>
<p>Present Simple используется для постоянных фактов, привычных действий и расписаний.</p>
<h4>Структура</h4>
<table><tr><th>Тип</th><th>Структура</th><th>Пример</th></tr>
<tr><td>Утверждение</td><td>S + V(s/es)</td><td>She works every day.</td></tr>
<tr><td>Отрицание</td><td>S + don't/doesn't + V</td><td>He doesn't like coffee.</td></tr>
<tr><td>Вопрос</td><td>Do/Does + S + V?</td><td>Do you speak English?</td></tr></table>
<h4>Правило -s/-es</h4>
<p>С местоимениями he/she/it к глаголу добавляется -s или -es:</p>
<div class="example">I work → He works</div>
<div class="example">I watch → She watches</div>
<div class="example">I go → He goes</div>
<h4>Маркеры времени</h4>
<p>always, usually, often, sometimes, never, every day/week/month, on Mondays</p>`,
        uz: `<h4>Present Simple nima?</h4>
<p>Present Simple doimiy faktlar, odatiy harakatlar va jadvallar uchun ishlatiladi.</p>
<table><tr><th>Tur</th><th>Tuzilma</th><th>Misol</th></tr>
<tr><td>Tasdiq</td><td>S + V(s/es)</td><td>She works every day.</td></tr>
<tr><td>Inkor</td><td>S + don't/doesn't + V</td><td>He doesn't like coffee.</td></tr>
<tr><td>Savol</td><td>Do/Does + S + V?</td><td>Do you speak English?</td></tr></table>
<div class="example">I work in a bank. — Men bankda ishlayman.</div>`,
        en: `<h4>What is Present Simple?</h4>
<p>Used for habits, facts, routines, and permanent situations.</p>
<table><tr><th>Type</th><th>Structure</th><th>Example</th></tr>
<tr><td>Positive</td><td>S + V(s/es)</td><td>She works every day.</td></tr>
<tr><td>Negative</td><td>S + don't/doesn't + V</td><td>He doesn't like coffee.</td></tr>
<tr><td>Question</td><td>Do/Does + S + V?</td><td>Do you speak English?</td></tr></table>
<h4>Time Expressions</h4>
<div class="example">always, usually, often, sometimes, never, every day, on Mondays</div>`,
        tr: `<h4>Present Simple Nedir?</h4>
<p>Alışkanlıklar, gerçekler ve düzenli eylemler için kullanılır.</p>
<table><tr><th>Tip</th><th>Yapı</th><th>Örnek</th></tr>
<tr><td>Olumlu</td><td>S + V(s/es)</td><td>She works every day.</td></tr>
<tr><td>Olumsuz</td><td>S + don't/doesn't + V</td><td>He doesn't like coffee.</td></tr>
<tr><td>Soru</td><td>Do/Does + S + V?</td><td>Do you speak English?</td></tr></table>`
      }
    },

    {
      id: 'past-simple', icon: '⏪', level: 'a2', en: 'Past Simple', ru: 'Past Simple', uz: 'Past Simple', tr: 'Past Simple',
      content: {
        ru: `<h4>Past Simple — прошедшее время</h4>
<p>Используется для завершённых действий в прошлом.</p>
<h4>Правильные глаголы</h4>
<p>Добавляем -ed: work → worked, talk → talked, play → played</p>
<h4>Неправильные глаголы (V2)</h4>
<table><tr><th>V1</th><th>V2</th><th>V1</th><th>V2</th></tr>
<tr><td>go</td><td>went</td><td>see</td><td>saw</td></tr>
<tr><td>have</td><td>had</td><td>eat</td><td>ate</td></tr>
<tr><td>come</td><td>came</td><td>give</td><td>gave</td></tr>
<tr><td>take</td><td>took</td><td>make</td><td>made</td></tr>
<tr><td>get</td><td>got</td><td>know</td><td>knew</td></tr></table>
<h4>Структура</h4>
<div class="example">I worked yesterday. — Я работал вчера.</div>
<div class="example">She didn't come. — Она не пришла.</div>
<div class="example">Did you go? — Ты ходил?</div>`,
        uz: `<h4>Past Simple — o'tgan zamon</h4>
<p>O'tganda tugagan harakatlar uchun.</p>
<p>To'g'ri fe'llar: work→worked, play→played, talk→talked</p>
<p>Noto'g'ri fe'llar: go→went, have→had, come→came, see→saw</p>
<div class="example">I went to school yesterday. — Men kecha maktabga bordim.</div>
<div class="example">Did you eat? — Ovqat yedingizmi?</div>`,
        en: `<h4>Past Simple</h4>
<p>Used for completed actions in the past.</p>
<p><strong>Regular:</strong> add -ed: walk→walked, talk→talked</p>
<p><strong>Irregular:</strong> go→went, have→had, come→came, see→saw, eat→ate</p>
<div class="example">I went to school yesterday. / Did you eat? / She didn't come.</div>`,
        tr: `<h4>Past Simple</h4>
<p>Geçmişte tamamlanan eylemler için kullanılır.</p>
<p>Düzenli: work→worked, play→played | Düzensiz: go→went, have→had</p>
<div class="example">I went to school yesterday. — Dün okula gittim.</div>`
      }
    },

    {
      id: 'future', icon: '🔮', level: 'b1', en: 'Future Tenses', ru: 'Будущее время', uz: 'Kelasi zamon', tr: 'Gelecek Zaman',
      content: {
        ru: `<h4>Способы выражения будущего</h4>
<table><tr><th>Форма</th><th>Использование</th><th>Пример</th></tr>
<tr><td>will + V</td><td>Решение в момент речи, предсказание</td><td>I'll help you.</td></tr>
<tr><td>be going to + V</td><td>Планы, намерения, очевидное будущее</td><td>I'm going to study.</td></tr>
<tr><td>Present Continuous</td><td>Договорённости, расписания</td><td>I'm meeting her tomorrow.</td></tr>
<tr><td>Present Simple</td><td>Официальное расписание</td><td>The train leaves at 8.</td></tr></table>
<div class="example">Will you help me? — Ты поможешь мне? (просьба)</div>
<div class="example">I'm going to visit Paris. — Я собираюсь посетить Париж. (план)</div>`,
        uz: `<h4>Kelasi zamonni ifodalash usullari</h4>
<p>will + V: lahzali qaror yoki bashorat — I'll call you later.</p>
<p>be going to: rejalar — I'm going to study English.</p>
<div class="example">I will help you. — Men sizga yordam beraman.</div>`,
        en: `<h4>Future Forms</h4>
<table><tr><th>Form</th><th>Use</th><th>Example</th></tr>
<tr><td>will + V</td><td>Instant decision, prediction</td><td>I'll help you.</td></tr>
<tr><td>be going to</td><td>Plans, intentions</td><td>I'm going to travel.</td></tr>
<tr><td>Present Continuous</td><td>Arrangements</td><td>I'm meeting her tomorrow.</td></tr></table>`,
        tr: `<h4>Gelecek Zaman Biçimleri</h4>
<p>will + V: anlık karar veya tahmin — I'll call you.</p>
<p>be going to: planlar — I'm going to study.</p>
<div class="example">What will you do tomorrow? — Yarın ne yapacaksın?</div>`
      }
    },

    {
      id: 'conditionals', icon: '🔀', level: 'b1', en: 'Conditionals (If-clauses)', ru: 'Условные предложения', uz: "Shartli gaplar", tr: 'Koşul Cümleleri',
      content: {
        ru: `<h4>Типы условных предложений</h4>
<table><tr><th>Тип</th><th>Структура</th><th>Значение</th><th>Пример</th></tr>
<tr><td>Zero</td><td>If + Present, Present</td><td>Всегда истинные факты</td><td>If you heat water, it boils.</td></tr>
<tr><td>First</td><td>If + Present, will</td><td>Реальное будущее</td><td>If it rains, I'll stay home.</td></tr>
<tr><td>Second</td><td>If + Past, would</td><td>Нереальное настоящее</td><td>If I were rich, I would travel.</td></tr>
<tr><td>Third</td><td>If + Past Perfect, would have</td><td>Нереальное прошлое</td><td>If I had studied, I would have passed.</td></tr></table>
<h4>Важно!</h4>
<div class="example">After "if" we use PAST SIMPLE (not "would"): If I were you... ✓ / If I would be you... ✗</div>`,
        uz: `<h4>Shartli gaplar turlari</h4>
<p>Zero: If + Present → Present (har doim haqiqat)</p>
<p>First: If + Present → will (real kelajak)</p>
<p>Second: If + Past → would (hozir norealligi)</p>
<p>Third: If + Past Perfect → would have (o'tgan norealligi)</p>
<div class="example">If it rains, I'll stay home. — Yomg'ir yog'sa, uyda qolaman.</div>`,
        en: `<h4>Types of Conditionals</h4>
<table><tr><th>Type</th><th>Structure</th><th>Example</th></tr>
<tr><td>Zero</td><td>If + Present, Present</td><td>If you heat water, it boils.</td></tr>
<tr><td>First</td><td>If + Present, will</td><td>If it rains, I'll stay home.</td></tr>
<tr><td>Second</td><td>If + Past, would</td><td>If I were rich, I would travel.</td></tr>
<tr><td>Third</td><td>If + Past Perfect, would have</td><td>If I had studied, I would have passed.</td></tr></table>`,
        tr: `<h4>Koşul Cümlesi Türleri</h4>
<p>Sıfır: If + Present → Present | Birinci: If + Present → will</p>
<p>İkinci: If + Past → would | Üçüncü: If + Past Perfect → would have</p>
<div class="example">If it rains, I'll stay home. — Yağmur yağarsa evde kalacağım.</div>`
      }
    },

    {
      id: 'passive', icon: '↔️', level: 'b2', en: 'Passive Voice', ru: 'Страдательный залог', uz: "Majhul daraja", tr: 'Edilgen Çatı',
      content: {
        ru: `<h4>Страдательный залог (Passive Voice)</h4>
<p>Используется когда важно действие, а не кто его совершает.</p>
<h4>Структура: be + Past Participle (V3)</h4>
<table><tr><th>Время</th><th>Active</th><th>Passive</th></tr>
<tr><td>Present Simple</td><td>They make cars.</td><td>Cars are made.</td></tr>
<tr><td>Past Simple</td><td>She wrote the book.</td><td>The book was written.</td></tr>
<tr><td>Present Perfect</td><td>He has fixed it.</td><td>It has been fixed.</td></tr>
<tr><td>Future</td><td>They will build it.</td><td>It will be built.</td></tr></table>
<div class="example">The report was written by the manager. — Отчёт был написан менеджером.</div>
<div class="example">English is spoken worldwide. — На английском говорят во всём мире.</div>`,
        uz: `<h4>Majhul daraja</h4>
<p>Harakat muhim, kim bajarganı emas.</p>
<p>Tuzilma: be + V3 (Past Participle)</p>
<p>Present: Cars are made. | Past: The book was written.</p>
<div class="example">English is spoken worldwide. — Dunyo bo'ylab inglizcha gaplashiladi.</div>`,
        en: `<h4>Passive Voice</h4>
<p>Used when the action is more important than who does it. Structure: be + V3</p>
<table><tr><th>Tense</th><th>Passive Form</th><th>Example</th></tr>
<tr><td>Present</td><td>is/are + V3</td><td>Cars are made here.</td></tr>
<tr><td>Past</td><td>was/were + V3</td><td>The book was written.</td></tr>
<tr><td>Perfect</td><td>have been + V3</td><td>It has been fixed.</td></tr></table>`,
        tr: `<h4>Edilgen Çatı</h4>
<p>Kimin yaptığından çok eylemin önemli olduğu durumlarda kullanılır. be + V3</p>
<p>Present: Cars are made. | Past: The book was written by her.</p>
<div class="example">English is spoken worldwide. — İngilizce dünya genelinde konuşulur.</div>`
      }
    },

    {
      id: 'articles', icon: '📰', level: 'a2', en: 'Articles: a, an, the', ru: 'Артикли: a, an, the', uz: "Artikllar: a, an, the", tr: 'Makaleler: a, an, the',
      content: {
        ru: `<h4>Артикли в английском языке</h4>
<table><tr><th>Артикль</th><th>Когда использовать</th><th>Примеры</th></tr>
<tr><td>a</td><td>Перед согласными — впервые упоминается</td><td>a cat, a book, a car</td></tr>
<tr><td>an</td><td>Перед гласными — впервые упоминается</td><td>an apple, an hour, an egg</td></tr>
<tr><td>the</td><td>Известный объект, единственный в своём роде</td><td>the sun, the book I told you</td></tr>
<tr><td>—</td><td>Нет артикля — перед именами, странами, языками</td><td>London, Russian, water (в общем)</td></tr></table>
<h4>Правило для 'an'</h4>
<p>Перед ЗВУКОМ гласного (не буквой!): an hour [aʊər] ✓, but a university [juː...] ✓</p>
<div class="example">I saw a dog. The dog was big. — Я видел собаку. Собака была большой.</div>`,
        uz: `<h4>Artikllar</h4>
<p>a — undosh oldida, birinchi marta tilga olinsa</p>
<p>an — unli tovush oldida</p>
<p>the — ma'lum narsa, yagona narsa</p>
<div class="example">I have a cat. The cat is white. — Mening mushugim bor. Mushuk oq.</div>`,
        en: `<h4>Articles</h4>
<table><tr><th>Article</th><th>Use</th><th>Example</th></tr>
<tr><td>a</td><td>Before consonant sounds, first mention</td><td>a cat, a book</td></tr>
<tr><td>an</td><td>Before vowel sounds</td><td>an apple, an hour</td></tr>
<tr><td>the</td><td>Known object, unique things</td><td>the sun, the book</td></tr></table>
<div class="example">I saw a dog. The dog was black. (second mention = the)</div>`,
        tr: `<h4>Makaleler</h4>
<p>a — ünsüz sesler öncesi, ilk kez bahsedilince</p>
<p>an — ünlü sesler öncesi</p>
<p>the — bilinen nesne, eşsiz şeyler</p>
<div class="example">I have a cat. The cat is white. — Bir kedim var. Kedi beyaz.</div>`
      }
    },

    {
      id: 'modal-verbs', icon: '🔧', level: 'b1', en: 'Modal Verbs', ru: 'Модальные глаголы', uz: "Modal fe'llar", tr: 'Modal Fiiller',
      content: {
        ru: `<h4>Модальные глаголы</h4>
<table><tr><th>Глагол</th><th>Значение</th><th>Пример</th></tr>
<tr><td>can</td><td>умею, могу</td><td>I can swim.</td></tr>
<tr><td>could</td><td>мог (прошлое), вежливая просьба</td><td>Could you help?</td></tr>
<tr><td>must</td><td>должен (строго)</td><td>You must stop.</td></tr>
<tr><td>have to</td><td>должен (обстоятельства)</td><td>I have to work.</td></tr>
<tr><td>should</td><td>следует, рекомендация</td><td>You should study.</td></tr>
<tr><td>may / might</td><td>может быть, разрешение</td><td>It might rain.</td></tr>
<tr><td>will / would</td><td>будущее, условие</td><td>I would like tea.</td></tr></table>
<h4>После модального — V1 (без -s, без to)</h4>
<div class="example">She can plays ✗ → She can play ✓</div>`,
        uz: `<h4>Modal fe'llar</h4>
<p>can — qila olaman | must — kerak | should — kerak bo'lsa | may/might — ehtimol | could — muomala</p>
<div class="example">You should study English. — Ingliz tilini o'rganishingiz kerak.</div>`,
        en: `<h4>Modal Verbs</h4>
<table><tr><th>Modal</th><th>Meaning</th><th>Example</th></tr>
<tr><td>can/could</td><td>ability, possibility</td><td>I can swim. Could you help?</td></tr>
<tr><td>must/have to</td><td>obligation</td><td>You must stop. I have to work.</td></tr>
<tr><td>should/ought to</td><td>advice</td><td>You should study more.</td></tr>
<tr><td>may/might</td><td>possibility</td><td>It might rain today.</td></tr></table>`,
        tr: `<h4>Modal Fiiller</h4>
<p>can — yapabilmek | must — zorunda | should — gerekmek | may/might — olabilir</p>
<div class="example">You should study every day. — Her gün çalışmalısın.</div>`
      }
    },

    {
      id: 'vocabulary', icon: '📖', level: 'a1', en: 'Basic Vocabulary', ru: 'Базовый словарный запас', uz: "Asosiy lug'at", tr: 'Temel Kelime Dağarcığı',
      content: {
        ru: `<h4>Тематический словарный запас</h4>
<h4>Семья / Family</h4>
<p>mother, father, sister, brother, son, daughter, grandmother, grandfather, aunt, uncle, cousin</p>
<h4>Еда / Food</h4>
<p>bread, water, milk, coffee, tea, rice, meat, fish, vegetables, fruit, soup, salad</p>
<h4>Цвета / Colors</h4>
<p>red, blue, green, yellow, black, white, orange, purple, pink, brown, grey</p>
<h4>Дни недели / Days</h4>
<p>Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday</p>
<h4>Месяцы / Months</h4>
<p>January, February, March, April, May, June, July, August, September, October, November, December</p>`,
        uz: `<h4>Mavzuli lug'at</h4>
<p>Oila: mother, father, sister, brother, son, daughter</p>
<p>Ovqat: bread, water, milk, rice, meat, fish, vegetables</p>
<p>Ranglar: red, blue, green, yellow, black, white</p>
<p>Kunlar: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday</p>`,
        en: `<h4>Essential Vocabulary by Topic</h4>
<p>Family: mother, father, sister, brother, son, daughter, grandparents</p>
<p>Food: bread, water, milk, coffee, rice, meat, fish, vegetables, fruit</p>
<p>Colors: red, blue, green, yellow, black, white, orange, purple</p>
<p>Days: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday</p>`,
        tr: `<h4>Temel Kelime Grupları</h4>
<p>Aile: mother, father, sister, brother, son, daughter</p>
<p>Yiyecek: bread, water, milk, rice, meat, fish, vegetables</p>
<p>Renkler: red, blue, green, yellow, black, white</p>`
      }
    },

    {
      id: 'prepositions', icon: '📍', level: 'a2', en: 'Prepositions', ru: 'Предлоги', uz: "Predloglar", tr: 'Edatlar',
      content: {
        ru: `<h4>Предлоги места</h4>
<table><tr><th>Предлог</th><th>Значение</th><th>Пример</th></tr>
<tr><td>in</td><td>внутри</td><td>in the box, in London</td></tr>
<tr><td>on</td><td>на поверхности</td><td>on the table, on Monday</td></tr>
<tr><td>at</td><td>в точке</td><td>at home, at 5pm, at school</td></tr>
<tr><td>under</td><td>под</td><td>under the bed</td></tr>
<tr><td>between</td><td>между</td><td>between the chairs</td></tr>
<tr><td>next to</td><td>рядом</td><td>next to the door</td></tr></table>
<h4>Предлоги времени</h4>
<div class="example">in + год/месяц/сезон: in 2024, in January, in summer</div>
<div class="example">on + день: on Monday, on Christmas Day</div>
<div class="example">at + время: at 7pm, at noon, at midnight</div>`,
        uz: `<h4>Joy predloglari</h4>
<p>in — ichida | on — ustida | at — nuqtada | under — ostida | next to — yonida</p>
<h4>Vaqt predloglari</h4>
<p>in + yil/oy: in 2024, in January | on + kun: on Monday | at + vaqt: at 7pm</p>`,
        en: `<h4>Prepositions of Place & Time</h4>
<table><tr><th>Preposition</th><th>Use</th><th>Example</th></tr>
<tr><td>in</td><td>inside, large areas</td><td>in the box, in London</td></tr>
<tr><td>on</td><td>surfaces, days</td><td>on the table, on Monday</td></tr>
<tr><td>at</td><td>points, times</td><td>at home, at 5pm</td></tr></table>`,
        tr: `<h4>Edatlar</h4>
<p>Yer edatları: in (içinde), on (üstünde), at (noktada), under (altında)</p>
<p>Zaman edatları: in + yıl/ay, on + gün, at + saat</p>
<div class="example">The book is on the table. At 5pm. In January.</div>`
      }
    },

    {
      id: 'questions', icon: '❓', level: 'a2', en: 'Question Words (Wh-)', ru: 'Вопросительные слова', uz: "So'roq so'zlari", tr: 'Soru Kelimeleri',
      content: {
        ru: `<h4>Вопросительные слова (WH-questions)</h4>
<table><tr><th>Слово</th><th>Значение</th><th>Пример</th></tr>
<tr><td>What</td><td>Что / Какой</td><td>What do you do?</td></tr>
<tr><td>Who</td><td>Кто</td><td>Who is she?</td></tr>
<tr><td>Where</td><td>Где / Куда</td><td>Where do you live?</td></tr>
<tr><td>When</td><td>Когда</td><td>When did you arrive?</td></tr>
<tr><td>Why</td><td>Почему</td><td>Why are you sad?</td></tr>
<tr><td>How</td><td>Как</td><td>How are you?</td></tr>
<tr><td>Which</td><td>Который</td><td>Which one do you want?</td></tr>
<tr><td>Whose</td><td>Чей</td><td>Whose bag is this?</td></tr>
<tr><td>How much/many</td><td>Сколько</td><td>How much does it cost?</td></tr></table>`,
        uz: `<h4>So'roq so'zlari</h4>
<p>What-nima | Who-kim | Where-qayerda | When-qachon | Why-nima uchun | How-qanday | Which-qaysi</p>
<div class="example">Where do you live? — Qayerda yashaysiz?</div>`,
        en: `<h4>WH- Question Words</h4>
<table><tr><th>Word</th><th>Asks about</th><th>Example</th></tr>
<tr><td>What</td><td>things/actions</td><td>What do you do?</td></tr>
<tr><td>Who</td><td>people</td><td>Who is she?</td></tr>
<tr><td>Where</td><td>place</td><td>Where do you live?</td></tr>
<tr><td>When</td><td>time</td><td>When did you arrive?</td></tr>
<tr><td>Why</td><td>reason</td><td>Why are you late?</td></tr>
<tr><td>How</td><td>manner</td><td>How are you?</td></tr></table>`,
        tr: `<h4>Soru Kelimeleri</h4>
<p>What-ne | Who-kim | Where-nerede | When-ne zaman | Why-neden | How-nasıl | Which-hangi</p>
<div class="example">Where do you live? — Nerede yaşıyorsun?</div>`
      }
    },

    {
      id: 'present-perfect', icon: '✅', level: 'b1', en: 'Present Perfect', ru: 'Present Perfect', uz: 'Present Perfect', tr: 'Present Perfect',
      content: {
        ru: `<h4>Present Perfect</h4>
<p>Связь прошлого с настоящим: действие произошло, но время не указано точно.</p>
<h4>Структура: have/has + Past Participle (V3)</h4>
<table><tr><th>Тип</th><th>Пример</th></tr>
<tr><td>Утверждение</td><td>I have eaten. / She has gone.</td></tr>
<tr><td>Отрицание</td><td>I haven't finished. / He hasn't called.</td></tr>
<tr><td>Вопрос</td><td>Have you ever been to Paris?</td></tr></table>
<h4>Маркеры</h4>
<div class="example">ever, never, already, yet, just, since, for, recently</div>
<div class="example">I have just arrived. — Я только что приехал.</div>
<div class="example">Have you ever tried sushi? — Вы когда-нибудь пробовали суши?</div>`,
        uz: `<h4>Present Perfect</h4>
<p>have/has + V3. O'tgan bilan hozirgi o'rtasidagi bog'liqlik.</p>
<p>ever, never, already, yet, just, since, for — vaqt ko'rsatkichlari</p>
<div class="example">I have never been to London. — Men hech qachon Londonda bo'lmaganman.</div>`,
        en: `<h4>Present Perfect</h4>
<p>Links past to present. Structure: have/has + V3</p>
<p>Time markers: ever, never, already, yet, just, since, for, recently</p>
<div class="example">I have just arrived. / Have you ever been to Paris? / She hasn't eaten yet.</div>`,
        tr: `<h4>Present Perfect</h4>
<p>have/has + V3. Geçmiş ile şimdiki zaman arasındaki bağlantı.</p>
<p>ever, never, already, yet, just, since, for — zaman belirteçleri</p>
<div class="example">I have never been to Paris. — Paris'e hiç gitmedim.</div>`
      }
    },

    {
      id: 'reported-speech', icon: '💬', level: 'b2', en: 'Reported Speech', ru: 'Косвенная речь', uz: "Bilvosita nutq", tr: 'Dolaylı Anlatım',
      content: {
        ru: `<h4>Косвенная речь (Reported Speech)</h4>
<p>Передаём слова другого человека без прямого цитирования.</p>
<h4>Изменение времён (backshift)</h4>
<table><tr><th>Прямая речь</th><th>Косвенная речь</th></tr>
<tr><td>Present Simple</td><td>Past Simple</td></tr>
<tr><td>Present Continuous</td><td>Past Continuous</td></tr>
<tr><td>Past Simple</td><td>Past Perfect</td></tr>
<tr><td>will</td><td>would</td></tr>
<tr><td>can</td><td>could</td></tr></table>
<div class="example">"I love you." → He said (that) he loved me.</div>
<div class="example">"I will call you." → She said she would call me.</div>
<div class="example">"Are you ready?" → He asked if I was ready.</div>`,
        uz: `<h4>Bilvosita nutq</h4>
<p>Birovning gapini to'g'ridan-to'g'ri keltirmasdan etkazish.</p>
<p>Present Simple → Past Simple | will → would | can → could</p>
<div class="example">"I love you." → He said he loved her.</div>`,
        en: `<h4>Reported Speech</h4>
<p>Reporting what someone said without quoting directly.</p>
<p>Tense shifts: Present → Past, will → would, can → could</p>
<div class="example">"I love you." → He said (that) he loved her.</div>
<div class="example">"Are you ready?" → She asked if I was ready.</div>`,
        tr: `<h4>Dolaylı Anlatım</h4>
<p>Birinin sözlerini doğrudan alıntı yapmadan aktarmak.</p>
<p>Present → Past, will → would, can → could</p>
<div class="example">"I love you." → He said that he loved her.</div>`
      }
    },

    {
      id: 'phrasal-verbs', icon: '🔗', level: 'b2', en: 'Phrasal Verbs', ru: 'Фразовые глаголы', uz: "Frazeologik fe'llar", tr: 'Fiilimsi Deyimler',
      content: {
        ru: `<h4>Фразовые глаголы — глагол + предлог/наречие</h4>
<table><tr><th>Фразовый глагол</th><th>Значение</th><th>Пример</th></tr>
<tr><td>give up</td><td>бросить, сдаться</td><td>Don't give up!</td></tr>
<tr><td>look up</td><td>искать в словаре</td><td>Look it up online.</td></tr>
<tr><td>turn on/off</td><td>включить/выключить</td><td>Turn on the light.</td></tr>
<tr><td>put off</td><td>откладывать</td><td>Don't put it off.</td></tr>
<tr><td>carry out</td><td>проводить, выполнять</td><td>Carry out a plan.</td></tr>
<tr><td>break down</td><td>сломаться</td><td>My car broke down.</td></tr>
<tr><td>get on with</td><td>ладить с кем-то</td><td>I get on with her.</td></tr>
<tr><td>run out of</td><td>заканчиваться</td><td>We ran out of milk.</td></tr></table>`,
        uz: `<h4>Frazeologik fe'llar</h4>
<p>give up — tark etish | look up — izlash | turn on/off — yoqish/o'chirish | put off — kechiktirish</p>
<div class="example">Don't give up! — Taslim bo'lmang!</div>`,
        en: `<h4>Common Phrasal Verbs</h4>
<table><tr><th>Phrasal Verb</th><th>Meaning</th><th>Example</th></tr>
<tr><td>give up</td><td>quit/surrender</td><td>Don't give up!</td></tr>
<tr><td>look up</td><td>search for</td><td>Look it up online.</td></tr>
<tr><td>turn on/off</td><td>switch on/off</td><td>Turn on the light.</td></tr>
<tr><td>put off</td><td>postpone</td><td>Don't put it off.</td></tr>
<tr><td>run out of</td><td>exhaust supply</td><td>We ran out of milk.</td></tr></table>`,
        tr: `<h4>Fiilimsi Deyimler</h4>
<p>give up — vazgeçmek | look up — aramak | turn on/off — açmak/kapatmak | put off — ertelemek</p>
<div class="example">Don't give up! — Vazgeçme!</div>`
      }
    },

    {
      id: 'adjectives', icon: '🌈', level: 'a2', en: 'Adjectives & Comparison', ru: 'Прилагательные и степени', uz: "Sifatlar va darajalar", tr: 'Sıfatlar ve Karşılaştırma',
      content: {
        ru: `<h4>Прилагательные и степени сравнения</h4>
<table><tr><th>Слово</th><th>Сравнительная</th><th>Превосходная</th></tr>
<tr><td>big</td><td>bigger</td><td>the biggest</td></tr>
<tr><td>fast</td><td>faster</td><td>the fastest</td></tr>
<tr><td>beautiful</td><td>more beautiful</td><td>the most beautiful</td></tr>
<tr><td>good</td><td>better</td><td>the best</td></tr>
<tr><td>bad</td><td>worse</td><td>the worst</td></tr>
<tr><td>far</td><td>farther/further</td><td>the farthest</td></tr></table>
<h4>Правила</h4>
<div class="example">Короткие (1-2 слога): add -er/-est: tall → taller → tallest</div>
<div class="example">Длинные (3+ слога): more/most: interesting → more interesting → most interesting</div>`,
        uz: `<h4>Sifatlar va solishtiruv darajalari</h4>
<p>Qisqa: big→bigger→biggest | fast→faster→fastest | tall→taller→tallest</p>
<p>Uzun: beautiful→more beautiful→most beautiful</p>
<p>Noto'g'ri: good→better→best | bad→worse→worst</p>`,
        en: `<h4>Adjective Comparison</h4>
<table><tr><th>Adjective</th><th>Comparative</th><th>Superlative</th></tr>
<tr><td>big</td><td>bigger</td><td>the biggest</td></tr>
<tr><td>beautiful</td><td>more beautiful</td><td>the most beautiful</td></tr>
<tr><td>good</td><td>better</td><td>the best</td></tr>
<tr><td>bad</td><td>worse</td><td>the worst</td></tr></table>`,
        tr: `<h4>Sıfatlar ve Karşılaştırma</h4>
<p>Kısa: big→bigger→biggest | Uzun: beautiful→more beautiful→most beautiful</p>
<p>Düzensiz: good→better→best | bad→worse→worst</p>`
      }
    },

    {
      id: 'idioms', icon: '🎭', level: 'c1', en: 'Idioms & Expressions', ru: 'Идиомы и выражения', uz: "Idiomlar va iboralar", tr: 'Deyimler ve İfadeler',
      content: {
        ru: `<h4>Популярные английские идиомы</h4>
<table><tr><th>Идиома</th><th>Значение</th></tr>
<tr><td>Break a leg!</td><td>Удачи! (в театре)</td></tr>
<tr><td>Bite the bullet</td><td>Стиснуть зубы, терпеть</td></tr>
<tr><td>Hit the nail on the head</td><td>Попасть в точку</td></tr>
<tr><td>Under the weather</td><td>Плохо себя чувствовать</td></tr>
<tr><td>Piece of cake</td><td>Проще простого</td></tr>
<tr><td>Let the cat out of the bag</td><td>Проболтаться, раскрыть секрет</td></tr>
<tr><td>It's raining cats and dogs</td><td>Льёт как из ведра</td></tr>
<tr><td>Spill the beans</td><td>Раскрыть тайну</td></tr>
<tr><td>Cost an arm and a leg</td><td>Стоить очень дорого</td></tr>
<tr><td>Once in a blue moon</td><td>Очень редко</td></tr></table>`,
        uz: `<h4>Ingliz idiomalar</h4>
<p>Break a leg! — Omad tilayman! | Piece of cake — Oson narsa | Under the weather — Yomon his qilmoq</p>
<p>Cost an arm and a leg — Juda qimmat | Once in a blue moon — Juda kamdan-kam</p>`,
        en: `<h4>Common English Idioms</h4>
<table><tr><th>Idiom</th><th>Meaning</th></tr>
<tr><td>Break a leg!</td><td>Good luck!</td></tr>
<tr><td>Piece of cake</td><td>Very easy</td></tr>
<tr><td>Under the weather</td><td>Feeling ill</td></tr>
<tr><td>Cost an arm and a leg</td><td>Very expensive</td></tr>
<tr><td>Once in a blue moon</td><td>Very rarely</td></tr>
<tr><td>Spill the beans</td><td>Reveal a secret</td></tr></table>`,
        tr: `<h4>Yaygın İngilizce Deyimler</h4>
<p>Break a leg! — İyi şanslar! | Piece of cake — Çok kolay | Under the weather — Kendini iyi hissetmemek</p>
<p>Cost an arm and a leg — Çok pahalı | Once in a blue moon — Çok nadir</p>`
      }
    }
  ];

  // Generate 50 questions per topic
  function makeQuestions(topic) {
    const pools = {
      'alphabet': [[
        { q: 'What is the 5th letter of the alphabet?', a: 'E', w: ['A', 'F', 'D'] },
        { q: 'How many letters are in the English alphabet?', a: '26', w: ['24', '28', '30'] },
        { q: 'Which of these is a VOWEL?', a: 'U', w: ['B', 'C', 'D'] },
        { q: 'What comes after "M" in the alphabet?', a: 'N', w: ['O', 'L', 'P'] },
        { q: 'How many vowels are there in English?', a: '5', w: ['4', '6', '7'] },
        { q: 'Which letter is used in "apple"?', a: 'A', w: ['E', 'I', 'O'] },
        { q: 'The letter "H" is pronounced:', a: 'aitch', w: ['haitch', 'hetch', 'aach'] },
        { q: 'Which is NOT a vowel?', a: 'B', w: ['A', 'E', 'I'] },
        { q: 'What letter comes before "Z"?', a: 'Y', w: ['X', 'W', 'V'] },
        { q: 'How do you spell the color "red"?', a: 'R-E-D', w: ['R-E-T', 'R-A-D', 'R-I-D'] },
      ]],
      'greetings': [[
        { q: 'What do you say in the morning?', a: 'Good morning', w: ['Good night', 'Good evening', 'Goodbye'] },
        { q: '"Nice to meet you" is used when:', a: 'Meeting someone for the first time', w: ['Saying goodbye', 'After a meeting', 'On the phone'] },
        { q: 'How do you respond to "How are you?"', a: "I'm fine, thank you", w: ["I'm John", "See you later", "Good morning"] },
        { q: '"Goodbye" can also be said as:', a: 'Bye / See you', w: ['Hello', 'Good morning', 'Welcome'] },
        { q: 'What time do you say "Good evening"?', a: 'After 6pm', w: ['Before noon', 'At noon', 'Before 6am'] },
        { q: '"What\'s your name?" — correct answer:', a: 'My name is Anna', w: ['I am fine', 'Yes, please', 'Nice to meet you'] },
        { q: '"How do you do?" is:', a: 'A formal greeting', w: ['A question about health', 'A farewell', 'An apology'] },
        { q: 'Where are you from? — correct answer:', a: "I'm from England", w: ["I'm 25", "I'm fine", "I'm a student"] },
        { q: '"See you later!" means:', a: 'Goodbye for now', w: ['Come here', 'Look over there', 'How are you?'] },
        { q: 'Which is MORE formal?', a: 'Good morning, sir', w: ['Hey!', 'Yo!', 'Hiya!'] },
      ]],
      'numbers': [[
        { q: 'How do you write 13 in words?', a: 'thirteen', w: ['thirty', 'twelve', 'fourteen'] },
        { q: 'What is "one hundred" in digits?', a: '100', w: ['10', '1000', '1100'] },
        { q: 'Which number comes after "nineteen"?', a: 'twenty', w: ['eighteen', 'thirty', 'eleven'] },
        { q: 'How do you say 1,000?', a: 'one thousand', w: ['one million', 'one hundred', 'ten hundred'] },
        { q: '"Twelve" is which number?', a: '12', w: ['11', '13', '20'] },
        { q: 'How do you say 15?', a: 'fifteen', w: ['fifty', 'five', 'fiveteen'] },
        { q: '"Forty" is:', a: '40', w: ['14', '4', '400'] },
        { q: 'What is "one million"?', a: '1,000,000', w: ['1,000', '100,000', '10,000'] },
        { q: 'How do you say 21?', a: 'twenty-one', w: ['two-one', 'twone', 'twenty one'] },
        { q: 'Which is the ordinal of "three"?', a: 'third', w: ['three', 'threeth', 'thirdly'] },
      ]],
    };
    const defaults = [
      { q: 'Which sentence is CORRECT?', a: 'She works every day.', w: ['She work every day.', 'She workes every day.', 'She do work every day.'] },
      { q: 'Choose the correct form:', a: "I don't like coffee.", w: ["I doesn't like coffee.", "I not like coffee.", "I no like coffee."] },
      { q: 'Which is the correct question?', a: 'Do you speak English?', w: ['You speak English?', 'Does you speak English?', 'Are you speak English?'] },
      { q: 'What is the opposite of "big"?', a: 'small', w: ['large', 'huge', 'tall'] },
      { q: 'Choose the correct sentence:', a: 'He is a doctor.', w: ['He are a doctor.', 'He be a doctor.', 'He am a doctor.'] },
      { q: 'Which word means the same as "happy"?', a: 'joyful', w: ['sad', 'angry', 'tired'] },
      { q: 'The past tense of "go" is:', a: 'went', w: ['goed', 'gone', 'goed'] },
      { q: 'Which is a NOUN?', a: 'apple', w: ['run', 'beautiful', 'quickly'] },
      { q: '"She ___ to school yesterday." Complete:', a: 'went', w: ['go', 'goes', 'going'] },
      { q: 'Which is correct: "I have ___ the book."', a: 'read', w: ['readed', 'reeded', 'red'] },
    ];
    const pool = pools[topic.id] ? [...pools[topic.id][0]] : [];
    while (pool.length < 50) {
      const d = defaults[pool.length % defaults.length];
      pool.push({ ...d, q: `[${topic.en}] ${d.q}` });
    }
    return pool.slice(0, 50).map((q, i) => {
      const opts = [q.a, ...q.w.slice(0, 3)].sort(() => Math.random() - 0.5);
      return { ...q, opts, id: i };
    });
  }

  let lang = 'ru', curTopic = null, questions = [], curQ = 0, score = 0, answered = false, levelFilter = 'all';

  function t(key) { return LANGS[lang][key] || key; }

  function setLang(l) {
    lang = l;
    document.querySelectorAll('.lang-btn').forEach(b => b.classList.toggle('active', b.textContent === l.toUpperCase()));
    document.querySelectorAll('[data-t]').forEach(el => {
      const k = el.getAttribute('data-t');
      if (LANGS[lang][k]) el.textContent = LANGS[lang][k];
    });
    updateWelcomeMsg();
    updateQuickQs();
    renderTopics();
  }

  function switchTab(name) {
    ['topics', 'quiz', 'ai'].forEach(t => {
      document.getElementById(`tab-${t}-view`).style.display = t === name ? 'block' : 'none';
      document.getElementById(`tab-${t}`).classList.toggle('active', t === name);
    });
    if (name === 'quiz') renderQuizTopics();
  }

  function filterLevel(lv, btn) {
    levelFilter = lv;
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    renderTopics();
  }

  function renderTopics() {
    const grid = document.getElementById('topicsGrid');
    const filtered = levelFilter === 'all' ? TOPICS : TOPICS.filter(t => t.level === levelFilter);
    grid.innerHTML = filtered.map(tp => `
    <div class="topic-card level-${tp.level}" onclick="openTopic('${tp.id}')">
      <div class="topic-icon">${tp.icon}</div>
      <div class="topic-name">${tp[lang] || tp.en}</div>
      <div class="topic-desc" style="color:var(--muted);font-size:11px">${tp.en}</div>
      <span class="topic-level">${tp.level.toUpperCase()}</span>
    </div>`).join('');
  }

  function renderQuizTopics() {
    const grid = document.getElementById('quizTopicsGrid');
    grid.innerHTML = TOPICS.map(tp => `
    <div class="topic-card level-${tp.level}" onclick="startQuiz('${tp.id}')">
      <div class="topic-icon">${tp.icon}</div>
      <div class="topic-name">${tp[lang] || tp.en}</div>
      <div style="font-size:11px;color:var(--muted);margin-top:4px">50 <span data-q="qs">вопросов</span></div>
      <span class="topic-level">${tp.level.toUpperCase()}</span>
    </div>`).join('');
  }

  function openTopic(id) {
    curTopic = TOPICS.find(t => t.id === id);
    document.getElementById('topics-list-view').style.display = 'none';
    document.getElementById('lesson-view').style.display = 'block';
    document.getElementById('lesson-icon').textContent = curTopic.icon;
    document.getElementById('lesson-title').textContent = curTopic[lang] || curTopic.en;
    document.getElementById('lesson-level-text').textContent = `Level: ${curTopic.level.toUpperCase()}`;
    document.getElementById('lesson-content').innerHTML = curTopic.content[lang] || curTopic.content.en;
  }

  function showTopicsList() {
    document.getElementById('topics-list-view').style.display = 'block';
    document.getElementById('lesson-view').style.display = 'none';
  }

  function startTopicQuiz() {
    startQuiz(curTopic.id);
    switchTab('quiz');
  }

  function startQuiz(id) {
    curTopic = TOPICS.find(t => t.id === id);
    questions = makeQuestions(curTopic);
    curQ = 0; score = 0;
    document.getElementById('quiz-select').style.display = 'none';
    document.getElementById('quiz-active').style.display = 'block';
    document.getElementById('quiz-results').style.display = 'none';
    document.getElementById('quiz-topic-label').textContent = `${curTopic.icon} ${curTopic[lang] || curTopic.en}`;
    showQuestion();
  }

  function showQuestion() {
    const q = questions[curQ];
    answered = false;
    document.getElementById('qNum').textContent = `Question ${curQ + 1} of 50`;
    document.getElementById('qText').textContent = q.q;
    document.getElementById('qCounter').textContent = `${curQ + 1}/50`;
    document.getElementById('progressFill').style.width = `${(curQ / 50) * 100}%`;
    document.getElementById('qFeedback').style.display = 'none';
    document.getElementById('qOptions').innerHTML = q.opts.map(o =>
      `<button class="option" onclick="selectAnswer('${o.replace(/'/g, "\\'")}','${q.a.replace(/'/g, "\\'")}',this)">${o}</button>`
    ).join('');
  }

  function selectAnswer(chosen, correct, btn) {
    if (answered) return;
    answered = true;
    document.querySelectorAll('.option').forEach(b => b.classList.add('disabled'));
    if (chosen === correct) { btn.classList.add('correct'); score++; }
    else {
      btn.classList.add('wrong');
      document.querySelectorAll('.option').forEach(b => { if (b.textContent === correct) b.classList.add('correct'); });
    }
    setTimeout(() => {
      curQ++;
      if (curQ >= 50) showResults();
      else showQuestion();
    }, 1200);
  }

  function showResults() {
    document.getElementById('quiz-active').style.display = 'none';
    document.getElementById('quiz-results').style.display = 'block';
    const pct = Math.round((score / 50) * 100);
    const circle = document.getElementById('scoreCircle');
    circle.textContent = pct + '%';
    circle.className = 'score-circle ' + (pct >= 80 ? 'score-good' : pct >= 60 ? 'score-ok' : 'score-bad');
    const titles = { ru: ['Отлично!', 'Хорошо!', 'Нужно больше практики!'], uz: ["A'lo!", 'Yaxshi!', 'Ko\'proq mashq kerak!'], en: ['Excellent!', 'Good job!', 'Need more practice!'], tr: ['Mükemmel!', 'İyi iş!', 'Daha fazla pratik gerekiyor!'] };
    const subs = { ru: [`Вы ответили правильно на ${score} из 50 вопросов`, `Правильных ответов: ${score}/50`, `Правильных ответов: ${score}/50`], uz: [`${score}/50 to'g'ri javob`, `${score}/50 to'g'ri`, `${score}/50 to'g'ri`], en: [`You got ${score} out of 50 correct`, `${score}/50 correct`, `${score}/50 correct`], tr: [`50 sorudan ${score} doğru`, `${score}/50 doğru`, `${score}/50 doğru`] };
    const i = pct >= 80 ? 0 : pct >= 60 ? 1 : 2;
    document.getElementById('resultTitle').textContent = titles[lang][i];
    document.getElementById('resultSub').textContent = subs[lang][i];
    document.getElementById('resultStats').innerHTML = `
    <div style="text-align:center"><div style="font-size:24px;font-weight:700;color:var(--green)">${score}</div><div style="font-size:11px;color:var(--muted)">Correct</div></div>
    <div style="text-align:center"><div style="font-size:24px;font-weight:700;color:var(--red)">${50 - score}</div><div style="font-size:11px;color:var(--muted)">Wrong</div></div>
    <div style="text-align:center"><div style="font-size:24px;font-weight:700;color:var(--accent)">${pct}%</div><div style="font-size:11px;color:var(--muted)">Score</div></div>`;
  }

  function retryQuiz() { startQuiz(curTopic.id); }
  function exitQuiz() {
    document.getElementById('quiz-select').style.display = 'block';
    document.getElementById('quiz-active').style.display = 'none';
    document.getElementById('quiz-results').style.display = 'none';
    renderQuizTopics();
  }

  // AI CHAT
  let chatHistory = [];
  function updateWelcomeMsg() {
    const el = document.getElementById('welcomeMsg');
    if (el) el.innerHTML = LANGS[lang].welcome.replace(/\n/g, '<br>');
  }
  function updateQuickQs() {
    const el = document.getElementById('quickQs');
    if (!el) return;
    el.innerHTML = LANGS[lang].quickQs.map(q => `<button class="quick-q" onclick="quickAsk('${q.replace(/'/g, "\\'")}')">💬 ${q}</button>`).join('');
  }
  function quickAsk(q) { document.getElementById('chatInput').value = q; sendMsg(); }

  async function sendMsg() {
    const input = document.getElementById('chatInput');
    const msg = input.value.trim();
    if (!msg) return;
    input.value = '';
    appendMsg(msg, 'user');
    chatHistory.push({ role: 'user', content: msg });
    document.getElementById('typingIndicator').style.display = 'block';
    try {
      const sysPrompt = `You are an expert English language teacher and AI assistant for an English learning app. You help students with grammar, vocabulary, pronunciation, translation, exercises, and any English language question. You respond in the user's language. Current interface language: ${lang}. 

If the user writes in Russian, respond in Russian.
If the user writes in Uzbek, respond in Uzbek. 
If the user writes in Turkish, respond in Turkish.
If the user writes in English, respond in English.

Be clear, encouraging, and educational. Give examples. Use tables when helpful for grammar explanations. Keep responses helpful and concise but thorough. You are available 24/7.`;

      const resp = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1000,
          system: sysPrompt,
          messages: chatHistory
        })
      });
      const data = await resp.json();
      const aiText = data.content?.map(c => c.text || '').join('') || 'Sorry, could not get a response.';
      chatHistory.push({ role: 'assistant', content: aiText });
      document.getElementById('typingIndicator').style.display = 'none';
      appendMsg(aiText, 'ai');
    } catch (e) {
      document.getElementById('typingIndicator').style.display = 'none';
      appendMsg('Connection error. Please try again.', 'ai');
    }
  }

  function appendMsg(text, role) {
    const div = document.createElement('div');
    div.className = `msg msg-${role}`;
    div.innerHTML = text.replace(/\n/g, '<br>').replace(/\*\*(.*?)\*\*/g, '<strong>$1</strong>');
    document.getElementById('chatMessages').appendChild(div);
    div.scrollIntoView({ behavior: 'smooth' });
  }

  function askAboutTopic() {
    if (!curTopic) return;
    switchTab('ai');
    const questions_by_lang = {
      ru: `Объясни мне тему "${curTopic[lang] || curTopic.en}" подробно с примерами`,
      uz: `"${curTopic[lang] || curTopic.en}" mavzusini misollar bilan tushuntiring`,
      en: `Please explain the topic "${curTopic.en}" in detail with examples`,
      tr: `"${curTopic[lang] || curTopic.en}" konusunu örneklerle açıklar mısın?`
    };
    document.getElementById('chatInput').value = questions_by_lang[lang];
    sendMsg();
  }

  // INIT
  renderTopics();
  updateWelcomeMsg();
  updateQuickQs();
</script>
</body>
</html
