<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>マイ・ウイスキー評価帳</title>
  <script src="https://unpkg.com"></script>
  <style>
    body { font-family: sans-serif; max-width: 600px; margin: 0 auto; padding: 15px; background: #f8f6f2; color: #333; }
    h1 { font-size: 1.4rem; color: #5c3a21; text-align: center; }
    .card { background: #fff; padding: 15px; border-radius: 10px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); margin-bottom: 15px; }
    input, select, textarea, button { width: 100%; padding: 10px; margin: 6px 0; box-sizing: border-box; border-radius: 6px; border: 1px solid #ccc; font-size: 1rem; }
    button { background: #8b5a2b; color: white; border: none; font-weight: bold; cursor: pointer; }
    button.sub { background: #555; }
    button.update-btn { background: #2b6cb0; }
    .rating-row { display: flex; gap: 10px; }
    .rating-row > div { flex: 1; }
    .rating-row label { font-size: 0.85rem; font-weight: bold; color: #5c3a21; }
    .controls { display: flex; gap: 10px; align-items: center; background: #f3efe9; padding: 10px; border-radius: 8px; margin-bottom: 10px; }
    .controls label { display: flex; align-items: center; gap: 5px; font-size: 0.9rem; font-weight: bold; white-space: nowrap; cursor: pointer; }
    .controls input[type="checkbox"] { width: auto; margin: 0; transform: scale(1.2); }
    .controls select { margin: 0; padding: 6px; font-size: 0.9rem; }
    .item { display: flex; gap: 12px; border-bottom: 1px solid #eee; padding: 12px 0; }
    .item img { width: 70px; height: 95px; object-fit: contain; background: #fafafa; border-radius: 4px; flex-shrink: 0; }
    .item-body { flex: 1; min-width: 0; }
    .badge { display: inline-block; padding: 2px 8px; border-radius: 12px; font-size: 0.75rem; background: #eee; margin-bottom: 4px; }
    .repeat-yes { background: #d4edda; color: #155724; font-weight: bold; }
    .stars { color: #d48806; font-size: 0.9rem; font-weight: bold; }
    .item-actions { display: flex; gap: 8px; margin-top: 8px; }
    .item-actions button { width: auto; padding: 5px 12px; font-size: 0.8rem; margin: 0; }
    .btn-edit { background: #4a5568; }
    .btn-del { background: #c53030; }
    .edit-banner { background: #ebf8ff; border: 1px solid #90cdf4; color: #2b6cb0; padding: 8px 12px; border-radius: 6px; font-size: 0.9rem; font-weight: bold; margin-bottom: 8px; display: none; justify-content: space-between; align-items: center; }
  </style>
</head>
<body>
  <h1>🥃 マイ・ウイスキー評価帳</h1>

  <!-- 接続設定 -->
  <div class="card">
    <details id="config-details">
      <summary>⚙️ 接続設定（初回・機種変更時に入力）</summary>
      <input type="text" id="gasUrl" placeholder="GASのウェブアプリURL">
      <input type="password" id="pass" placeholder="設定した合言葉（SECRET_PASS）">
      <button class="sub" onclick="saveConfig()">設定を保存して読み込み</button>
    </details>
  </div>

  <!-- バーコード読み取り＆登録・編集フォーム -->
  <div class="card" id="form-card">
    <div id="edit-banner" class="edit-banner">
      <span>✏️ 記録を編集中です</span>
      <button type="button" class="sub" style="width:auto; padding:4px 10px; font-size:0.8rem; margin:0;" onclick="cancelEdit()">キャンセル</button>
    </div>

    <button onclick="startScan()">📷 バーコードをスキャン</button>
    <div id="reader" style="width: 100%;"></div>

    <div style="display: flex; gap: 5px;">
      <input type="text" id="jan" placeholder="JANコード（手入力も可）">
      <button style="width: 40%;" onclick="lookupWhisky()">情報取得</button>
    </div>

    <div id="loading" style="display:none; color:#8b5a2b; font-weight:bold;">ネットから情報取得中...</div>

    <input type="text" id="name" placeholder="銘柄名">
    <input type="text" id="image" placeholder="画像URL">
    <input type="text" id="region" placeholder="地域（例：アイラ）">
    <input type="text" id="type" placeholder="タイプ（例：シングルモルト）">
    <input type="text" id="taste" placeholder="味わいの特徴">

    <!-- 味とコストの2種類の星評価 -->
    <div class="rating-row">
      <div>
        <label>👅 味の評価</label>
        <select id="tasteRating">
          <option value="5">★★★★★ (5)</option>
          <option value="4">★★★★☆ (4)</option>
          <option value="3" selected>★★★☆☆ (3)</option>
          <option value="2">★★☆☆☆ (2)</option>
          <option value="1">★☆☆☆☆ (1)</option>
        </select>
      </div>
      <div>
        <label>💰 コスト評価</label>
        <select id="costRating">
          <option value="5">★★★★★ (5)</option>
          <option value="4">★★★★☆ (4)</option>
          <option value="3" selected>★★★☆☆ (3)</option>
          <option value="2">★★☆☆☆ (2)</option>
          <option value="1">★☆☆☆☆ (1)</option>
        </select>
      </div>
    </div>

    <select id="repeat">
      <option value="リピあり">⭕ リピあり</option>
      <option value="様子見">🔺 様子見</option>
      <option value="リピなし">❌ リピなし</option>
    </select>

    <textarea id="memo" rows="2" placeholder="自分の感想・おすすめの飲み方"></textarea>
    <button id="save-btn" onclick="saveWhisky()">💾 評価を保存する</button>
  </div>

  <!-- 一覧表示・検索・フィルター・ソート -->
  <div class="card">
    <h3 style="margin-top:0;">記録一覧 <small id="count" style="font-weight:normal; color:#666;"></small></h3>

    <!-- キーワード検索バー -->
    <input type="search" id="searchQuery" placeholder="🔍 銘柄名・地域・タイプ・メモで検索..." oninput="renderList()">

    <div class="controls">
      <label>
        <input type="checkbox" id="filterRepeat" onchange="renderList()">
        ⭕ リピありのみ
      </label>
      <select id="sortOrder" onchange="renderList()">
        <option value="newest">新着順</option>
        <option value="taste">味が高い順</option>
        <option value="cost">コストが高い順</option>
        <option value="total">味＋コスト合計順</option>
      </select>
    </div>

    <div id="list">接続設定を入力してください</div>
  </div>

  <script>
    let html5QrCode;
    let allWhiskies = [];
    let editingId = null;

    window.onload = () => {
      const savedUrl = localStorage.getItem('gasUrl') || '';
      const savedPass = localStorage.getItem('pass') || '';
      document.getElementById('gasUrl').value = savedUrl;
      document.getElementById('pass').value = savedPass;
      if (savedUrl) {
        loadList();
      } else {
        document.getElementById('config-details').open = true;
      }
    };

    function saveConfig() {
      localStorage.setItem('gasUrl', document.getElementById('gasUrl').value.trim());
      localStorage.setItem('pass', document.getElementById('pass').value.trim());
      alert('設定を保存しました');
      document.getElementById('config-details').open = false;
      loadList();
    }

    function startScan() {
      html5QrCode = new Html5Qrcode("reader");
      html5QrCode.start(
        { facingMode: "environment" },
        { fps: 10, qrbox: { width: 250, height: 120 } },
        (decodedText) => {
          document.getElementById('jan').value = decodedText;
          html5QrCode.stop();
          lookupWhisky();
        }
      ).catch(err => alert("カメラ起動エラー: " + err));
    }

    async function lookupWhisky() {
      const jan = document.getElementById('jan').value.trim();
      if (!jan) return alert('JANコードを入力してください');
      document.getElementById('loading').style.display = 'block';

      const res = await postGas({ action: 'lookup', jan });
      document.getElementById('loading').style.display = 'none';
      if (res.status === 'ok') {
        document.getElementById('name').value = res.name;
        document.getElementById('image').value = res.image;
        document.getElementById('region').value = res.region;
        document.getElementById('type').value = res.type;
        document.getElementById('taste').value = res.taste;
      } else {
        alert('取得に失敗しました: ' + (res.error || ''));
      }
    }

    function startEdit(id) {
      const target = allWhiskies.find(w => w.id === id);
      if (!target) return;

      editingId = id;
      document.getElementById('jan').value = target.jan || '';
      document.getElementById('name').value = target.name || '';
      document.getElementById('image').value = target.image || '';
      document.getElementById('region').value = target.region || '';
      document.getElementById('type').value = target.type || '';
      document.getElementById('taste').value = target.taste || '';
      document.getElementById('tasteRating').value = target.tasteRating || 3;
      document.getElementById('costRating').value = target.costRating || 3;
      document.getElementById('repeat').value = target.repeat || 'リピあり';
      document.getElementById('memo').value = target.memo || '';

      document.getElementById('edit-banner').style.display = 'flex';
      const saveBtn = document.getElementById('save-btn');
      saveBtn.innerText = '🔄 変更を上書き保存する';
      saveBtn.classList.add('update-btn');

      document.getElementById('form-card').scrollIntoView({ behavior: 'smooth' });
    }

    function cancelEdit() {
      editingId = null;
      ['jan', 'name', 'image', 'region', 'type', 'taste', 'memo'].forEach(id => document.getElementById(id).value = '');
      document.getElementById('tasteRating').value = 3;
      document.getElementById('costRating').value = 3;
      document.getElementById('repeat').value = 'リピあり';

      document.getElementById('edit-banner').style.display = 'none';
      const saveBtn = document.getElementById('save-btn');
      saveBtn.innerText = '💾 評価を保存する';
      saveBtn.classList.remove('update-btn');
    }

    async function saveWhisky() {
      const payload = {
        action: editingId ? 'update' : 'save',
        id: editingId,
        jan: document.getElementById('jan').value,
        name: document.getElementById('name').value,
        image: document.getElementById('image').value,
        region: document.getElementById('region').value,
        type: document.getElementById('type').value,
        taste: document.getElementById('taste').value,
        tasteRating: document.getElementById('tasteRating').value,
        costRating: document.getElementById('costRating').value,
