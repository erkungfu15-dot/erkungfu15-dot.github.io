<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>できたことログ</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      margin: 0;
      padding: 16px;
      background: #f5f5f5;
    }
    h1 {
      font-size: 20px;
      margin-bottom: 8px;
    }
    .date-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-bottom: 12px;
    }
    .card {
      background: #fff;
      border-radius: 8px;
      padding: 12px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.08);
      margin-bottom: 12px;
    }
    label {
      font-size: 12px;
      color: #666;
      display: block;
      margin-bottom: 4px;
    }
    input[type="text"], textarea, select, input[type="date"] {
      width: 100%;
      box-sizing: border-box;
      font-size: 14px;
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid #ccc;
      background: #fff;
    }
    textarea {
      min-height: 60px;
      resize: vertical;
    }
    button {
      border: none;
      border-radius: 999px;
      padding: 8px 14px;
      font-size: 14px;
      cursor: pointer;
    }
    .btn-main {
      background: #4a90e2;
      color: #fff;
    }
    .btn-sub {
      background: #eee;
      color: #444;
    }
    .entry-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      font-size: 12px;
      color: #666;
    }
    .tag {
      padding: 2px 8px;
      border-radius: 999px;
      background: #e0f2ff;
      font-size: 11px;
    }
    .entry-text {
      font-size: 14px;
      white-space: pre-wrap;
    }
    .entry-footer {
      margin-top: 6px;
      text-align: right;
    }
    .empty {
      font-size: 13px;
      color: #999;
      text-align: center;
      margin-top: 16px;
    }
  </style>
</head>
<body>
  <h1>できたことログ</h1>

  <div class="date-row">
    <label for="dateFilter">表示日付：</label>
    <input type="date" id="dateFilter">
    <button class="btn-sub" id="todayBtn">今日</button>
  </div>

  <div class="card">
    <div style="margin-bottom: 8px;">
      <label for="category">カテゴリ（任意）</label>
      <select id="category">
        <option value="">未設定</option>
        <option value="仕事">仕事</option>
        <option value="創作">創作</option>
        <option value="勉強">勉強</option>
        <option value="家事">家事</option>
        <option value="休息">休息</option>
        <option value="その他">その他</option>
      </select>
    </div>
    <div style="margin-bottom: 8px;">
      <label for="text">できたこと</label>
      <textarea id="text" placeholder="例：頭痛あったけどバイト行った／ラフ1ページ描いた"></textarea>
    </div>
    <button class="btn-main" id="addBtn">追加する</button>
  </div>

  <div id="listContainer"></div>

  <script>
    const STORAGE_KEY = 'doneLogData_v1';
    let entries = [];

    function loadEntries() {
      const raw = localStorage.getItem(STORAGE_KEY);
      if (!raw) {
        entries = [];
      } else {
        try {
          entries = JSON.parse(raw);
        } catch (e) {
          console.error('データの読み込みに失敗しました', e);
          entries = [];
        }
      }
    }

    function saveEntries() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(entries));
    }

    function formatTime(iso) {
      const d = new Date(iso);
      const h = String(d.getHours()).padStart(2, '0');
      const m = String(d.getMinutes()).padStart(2, '0');
      return `${h}:${m}`;
    }

    function getDateKey(date) {
      return date.toISOString().slice(0, 10);
    }

    function renderList(dateKey) {
      const container = document.getElementById('listContainer');
      const filtered = entries
        .filter(e => e.dateKey === dateKey)
        .sort((a, b) => b.createdAt.localeCompare(a.createdAt)); // 新しい順

      if (filtered.length === 0) {
        container.innerHTML = `<p class="empty">この日はまだ記録がありません。</p>`;
        return;
      }

      container.innerHTML = '';
      filtered.forEach(entry => {
        const card = document.createElement('div');
        card.className = 'card';

        card.innerHTML = `
          <div class="entry-header">
            <span>${formatTime(entry.createdAt)}</span>
            <span>${entry.category ? `<span class="tag">${entry.category}</span>` : ''}</span>
          </div>
          <div class="entry-text">${entry.text.replace(/\n/g, '<br>')}</div>
          <div class="entry-footer">
            <button class="btn-sub" data-id="${entry.id}">削除</button>
          </div>
        `;

        card.querySelector('button').addEventListener('click', () => {
          deleteEntry(entry.id);
        });

        container.appendChild(card);
      });
    }

    function addEntry() {
      const textEl = document.getElementById('text');
      const categoryEl = document.getElementById('category');
      const text = textEl.value.trim();
      const category = categoryEl.value;

      if (!text) return;

      const now = new Date();
      const entry = {
        id: Date.now().toString(),
        text,
        category,
        createdAt: now.toISOString(),
        dateKey: getDateKey(now)
      };

      entries.push(entry);
      saveEntries();

      // 入力クリア
      textEl.value = '';

      const currentDate = document.getElementById('dateFilter').value || getDateKey(now);
      if (currentDate === entry.dateKey) {
        renderList(currentDate);
      } else {
        // もし別の日を表示中なら何もしない
      }
    }

    function deleteEntry(id) {
      if (!confirm('この記録を削除しますか？')) return;
      entries = entries.filter(e => e.id !== id);
      saveEntries();
      const currentDate = document.getElementById('dateFilter').value || getDateKey(new Date());
      renderList(currentDate);
    }

    function setToday() {
      const todayKey = getDateKey(new Date());
      document.getElementById('dateFilter').value = todayKey;
      renderList(todayKey);
    }

    // 初期化
    window.addEventListener('DOMContentLoaded', () => {
      loadEntries();
      setToday();
      document.getElementById('addBtn').addEventListener('click', addEntry);
      document.getElementById('todayBtn').addEventListener('click', setToday);
      document.getElementById('dateFilter').addEventListener('change', (e) => {
        const dateKey = e.target.value;
        if (dateKey) renderList(dateKey);
      });
    });
  </script>
</body>
</html>
