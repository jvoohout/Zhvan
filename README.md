<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>زیرەکیا دەستکرد ب بادینی</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: #131b31;
      --user-msg: #4f46e5;
      --ai-msg: #1e293b;
      --border: #2a3655;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      display: flex;
      flex-direction: column;
      height: 100vh;
    }

    header {
      background: var(--panel);
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand h1 {
      margin: 0;
      font-size: 1.1rem;
    }

    .badge {
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.35);
      padding: 3px 8px;
      border-radius: 999px;
      font-size: 0.75rem;
    }

    .key-box {
      display: flex;
      gap: 6px;
      align-items: center;
    }

    .key-box input {
      background: #0b0f19;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 7px 10px;
      border-radius: 8px;
      font-size: 0.85rem;
      width: 210px;
      outline: none;
    }

    .btn {
      background: var(--user-msg);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 8px 14px;
      font-weight: 600;
      cursor: pointer;
      font-size: 0.85rem;
    }

    .btn:hover { opacity: 0.92; }

    .btn-clear {
      background: #1e293b;
      border: 1px solid var(--border);
    }

    #chatContainer {
      flex: 1;
      overflow-y: auto;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      max-width: 900px;
      width: 100%;
      margin: 0 auto;
    }

    .msg {
      max-width: 82%;
      padding: 12px 15px;
      border-radius: 14px;
      line-height: 1.65;
      white-space: pre-wrap;
      font-size: 0.96rem;
    }

    .msg.user {
      align-self: flex-start;
      background: var(--user-msg);
      border-bottom-right-radius: 4px;
    }

    .msg.ai {
      align-self: flex-end;
      background: var(--ai-msg);
      border: 1px solid var(--border);
      border-bottom-left-radius: 4px;
    }

    .input-area {
      background: var(--panel);
      border-top: 1px solid var(--border);
      padding: 12px 16px;
    }

    .input-wrap {
      max-width: 900px;
      margin: 0 auto;
      display: flex;
      gap: 8px;
    }

    #promptInput {
      flex: 1;
      background: #0b0f19;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 12px 14px;
      border-radius: 10px;
      font-size: 0.98rem;
      outline: none;
    }

    #promptInput:focus {
      border-color: var(--accent);
    }

    @media (max-width: 640px) {
      .key-box { width: 100%; }
      .key-box input { flex: 1; width: auto; }
      .msg { max-width: 92%; }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <h1>ژیریا دەستکرد (AI)</h1>
      <span class="badge">بادینی</span>
    </div>
    <div class="key-box">
      <input type="password" id="apiKeyInput" placeholder="Gemini API Key یێ خۆ بنڤیسە">
      <button class="btn" id="saveKeyBtn" type="button">پاراستن</button>
      <button class="btn btn-clear" id="clearChatBtn" type="button">پاقژکرن</button>
    </div>
  </header>

  <main id="chatContainer"></main>

  <form class="input-area" id="chatForm">
    <div class="input-wrap">
      <input type="text" id="promptInput" placeholder="پرسیارا خۆ ب بادینی ل ڤێرە بنڤیسە..." autocomplete="off">
      <button class="btn" id="sendBtn" type="submit">هنارتن</button>
    </div>
  </form>

  <script>
    const chatContainer = document.getElementById('chatContainer');
    const chatForm = document.getElementById('chatForm');
    const promptInput = document.getElementById('promptInput');
    const apiKeyInput = document.getElementById('apiKeyInput');
    const saveKeyBtn = document.getElementById('saveKeyBtn');
    const clearChatBtn = document.getElementById('clearChatBtn');
    const sendBtn = document.getElementById('sendBtn');

    const SYSTEM_PROMPT = `
تۆ هاریکارەکێ زیرەکێ دەستکردی و ب تنێ ب زمانێ کوردی یێ شێوەزارێ بادینی (دەڤەرا بادینان: دهۆک، زاخۆ، ئامێدی، ئاکرێ) بەرسڤان ددەی.
ب شێوازەکێ سادە، رێکوپێک و راستەوخۆ باخڤە. هەکە بکارهێنەر ب چ زمانێ دی ژی پرسیار کر، تو ب بادینی بەرسڤا وی بدە (ژبلی ئەگەر داخواز بکەت ب زمانەکێ دی بنڤیسی).
`;

    let history = [];

    const savedKey = localStorage.getItem('gemini_api_key');
    if (savedKey) {
      apiKeyInput.value = savedKey;
    }

    function addMessage(text, sender) {
      const div = document.createElement('div');
      div.className = `msg ${sender}`;
      div.textContent = text;
      chatContainer.appendChild(div);
      chatContainer.scrollTop = chatContainer.scrollHeight;
      return div;
    }

    addMessage('سلاڤ! ئەز زیرەکیا دەستکردم و دکارم ب بادینی هاریکارییا تە بکەم. چ پرسیارەک ل دەف تە هەیە؟', 'ai');

    saveKeyBtn.addEventListener('click', () => {
      const key = apiKeyInput.value.trim();
      if (!key) {
        alert('هیڤییە بەری پاراستنێ API Key یێ خۆ بنڤیسە.');
        return;
      }
      localStorage.setItem('gemini_api_key', key);
      alert('API Key ب سەرکەفتی هاتە پاراستن!');
    });

    clearChatBtn.addEventListener('click', () => {
      history = [];
      chatContainer.innerHTML = '';
      addMessage('ئاخفتن هاتە پاقژکرن. فەرموو پرسیارا خۆ یا نوی بنڤیسە!', 'ai');
    });

    async function askGemini(userText) {
      const apiKey = apiKeyInput.value.trim() || localStorage.getItem('gemini_api_key');
      if (!apiKey) {
        addMessage('تکایە ل سەرێ مالپەری Gemini API Key یێ خۆ بنڤیسە و کلیک ل سەر "پاراستن" بکە دا بشێم بەرسڤا تە بدەم.', 'ai');
        return;
      }

      history.push({ role: 'user', parts: [{ text: userText }] });
      const loadingMsg = addMessage('یێ ل بەرسڤێ دگەڕم...', 'ai');
      sendBtn.disabled = true;

      try {
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`;
        const res = await fetch(url, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            system_instruction: { parts: [{ text: SYSTEM_PROMPT }] },
            contents: history
          })
        });

        const data = await res.json();
        if (!res.ok) {
          throw new Error(data.error?.message || 'ئاریشەک د پەیوەندییێ دا چێبوو');
        }

        const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || 'ببورە، من نەشیا بەرسڤێ دروست بکەم.';
        loadingMsg.textContent = reply;
        history.push({ role: 'model', parts: [{ text: reply }] });
      } catch (err) {
        loadingMsg.textContent = 'خەلەتی: ' + err.message;
        history.pop();
      } finally {
        sendBtn.disabled = false;
      }
    }

    chatForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const text = promptInput.value.trim();
      if (!text) return;
      promptInput.value = '';
      addMessage(text, 'user');
      askGemini(text);
    });
  </script>
</body>
</html>
