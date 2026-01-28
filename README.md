# search-for-company
we can save the information of company you have a interest in
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>search for company!</title>
    <style>
        :root {
            --brand-color: #1a73e8;
            --bg-color: #f8f9fa;
            --sidebar-bg: #ffffff;
            --border-color: #dadce0;
            --text-main: #202124;
            --text-sub: #5f6368;
            --hover-color: #f1f3f4;
            --active-blue: #e8f0fe;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            display: flex;
            height: 100vh;
        }

        /* サイドバー */
        #sidebar {
            width: 300px;
            background: var(--sidebar-bg);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            padding: 20px;
        }

        .brand-logo {
            font-size: 1.4rem;
            font-weight: bold;
            color: var(--brand-color);
            margin-bottom: 24px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .add-btn {
            background: var(--brand-color);
            color: white;
            border: none;
            padding: 14px;
            border-radius: 28px;
            cursor: pointer;
            font-weight: 500;
            box-shadow: 0 1px 3px rgba(60,64,67,0.3);
            margin-bottom: 25px;
            transition: all 0.2s;
            text-align: center;
        }
        .add-btn:hover { 
            box-shadow: 0 4px 10px rgba(60,64,67,0.3);
            background-color: #185abc;
        }

        #companyList {
            list-style: none;
            padding: 0;
            margin: 0;
            overflow-y: auto;
            flex-grow: 1;
        }

        .company-item {
            padding: 12px 20px;
            border-radius: 0 24px 24px 0;
            margin-right: -20px;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--text-sub);
            margin-bottom: 2px;
            transition: 0.2s;
        }
        .company-item:hover { background-color: var(--hover-color); }
        .company-item.active { background-color: var(--active-blue); color: var(--brand-color); font-weight: bold; }

        .delete-icon { font-size: 18px; opacity: 0.4; transition: 0.2s; }
        .delete-icon:hover { opacity: 1; color: #d93025; }

        /* 共有コントロール */
        .share-controls {
            margin-top: 10px;
            display: flex;
            gap: 5px;
        }
        .btn-outline {
            flex: 1;
            background: transparent;
            border: 1px solid var(--border-color);
            color: var(--text-sub);
            padding: 8px;
            border-radius: 4px;
            font-size: 11px;
            cursor: pointer;
            transition: 0.2s;
        }
        .btn-outline:hover { background: var(--hover-color); border-color: var(--text-sub); }
        #importFile { display: none; }

        /* メインコンテンツ */
        #main {
            flex-grow: 1;
            padding: 40px 60px;
            overflow-y: auto;
            display: none;
        }

        .header-section {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            margin-bottom: 30px;
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 15px;
        }

        .comp-title { font-size: 2rem; margin: 0; font-weight: 400; }
        .hp-link-btn {
            background: #ffffff;
            border: 1px solid var(--border-color);
            color: var(--brand-color);
            padding: 8px 20px;
            border-radius: 6px;
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
        }
        .hp-link-btn:hover { background: var(--active-blue); }

        .card {
            background: white;
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: 0 1px 2px rgba(60,64,67,0.3);
        }

        .field-group { margin-bottom: 25px; }
        label { display: block; font-size: 0.8rem; color: var(--text-sub); text-transform: uppercase; letter-spacing: 0.5px; margin-bottom: 8px; font-weight: 600; }
        input, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid var(--border-color);
            border-radius: 8px;
            font-size: 1rem;
            box-sizing: border-box;
            background: #fafafa;
        }
        input:focus, textarea:focus { outline: none; border-color: var(--brand-color); background: #fff; box-shadow: 0 0 0 2px rgba(26,115,232,0.2); }
        textarea { height: 100px; line-height: 1.5; resize: vertical; }

        .swot-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        .swot-box { padding: 20px; border-radius: 8px; border: 1px solid var(--border-color); background: #fff; }
        .swot-box.s { border-top: 4px solid #34a853; }
        .swot-box.w { border-top: 4px solid #ea4335; }
        .swot-box.o { border-top: 4px solid #4285f4; }
        .swot-box.t { border-top: 4px solid #fbbc05; }

        .tab-menu { display: flex; gap: 40px; margin-bottom: 25px; border-bottom: 1px solid var(--border-color); }
        .tab-item { cursor: pointer; color: var(--text-sub); padding-bottom: 10px; font-weight: 500; border-bottom: 3px solid transparent; transition: 0.3s; }
        .tab-item.active { color: var(--brand-color); border-bottom-color: var(--brand-color); }
        .tab-pane { display: none; }
        .tab-pane.active { display: block; }

        .save-btn-container { position: sticky; bottom: 0; background: rgba(248, 249, 250, 0.9); padding: 20px 0; text-align: right; }
        .btn-primary { background: var(--brand-color); color: white; border: none; padding: 12px 35px; border-radius: 6px; cursor: pointer; font-weight: 500; font-size: 1rem; transition: 0.2s; }
        .btn-primary:hover { background-color: #185abc; }

        .footer-note { font-size: 11px; color: var(--text-sub); margin-top: auto; padding-top: 20px; border-top: 1px solid #eee; text-align: center; line-height: 1.4; }
    </style>
</head>
<body>

<div id="sidebar">
    <div class="brand-logo">🔍 search for company!</div>
    <button class="add-btn" onclick="addNew()">＋ 企業をリストに追加</button>
    
    <ul id="companyList"></ul>
    
    <div style="padding: 15px 0; border-top: 1px solid #eee;">
        <label style="font-size: 11px; color: var(--text-sub); margin-bottom: 8px; display: block;">データのバックアップ・共有</label>
        <div class="share-controls">
            <button class="btn-outline" onclick="exportData()">📤 書き出し</button>
            <button class="btn-outline" onclick="document.getElementById('importFile').click()">📥 読み込み</button>
        </div>
        <input type="file" id="importFile" onchange="importData(event)" accept=".json">
    </div>

    <div class="footer-note">
        個人専用・ローカル保存モード<br>
        データは各自のブラウザに保存されます
    </div>
</div>

<div id="main">
    <div class="header-section">
        <h1 id="displayTitle" class="comp-title">企業名</h1>
        <a id="hpLink" href="#" target="_blank" class="hp-link-btn" style="display:none;">公式サイトを開く ↗</a>
    </div>

    <div class="card">
        <div class="field-group">
            <label>公式サイト URL</label>
            <input type="text" id="compUrl" placeholder="https://www.example.co.jp" onchange="updateHp()">
        </div>

        <div class="tab-menu">
            <div class="tab-item active" onclick="switchTab(event, 'tab1')">企業概要</div>
            <div class="tab-item" onclick="switchTab(event, 'tab2')">3C分析</div>
            <div class="tab-item" onclick="switchTab(event, 'tab3')">SWOT分析</div>
            <div class="tab-item" onclick="switchTab(event, 'tab4')">自分との接点</div>
        </div>

        <div id="tab1" class="tab-pane active">
            <div class="field-group"><label>理念・ビジョン</label><textarea id="vision" placeholder="企業の掲げる目標や社会的な役割"></textarea></div>
            <div class="field-group"><label>事業内容・強み</label><textarea id="business" placeholder="主要なサービス、収益モデルなど"></textarea></div>
        </div>

        <div id="tab2" class="tab-pane">
            <div class="field-group"><label>Customer (顧客・市場)</label><textarea id="customer" placeholder="ターゲットは誰か、市場の動向は？"></textarea></div>
            <div class="field-group"><label>Competitor (競合他社)</label><textarea id="competitor" placeholder="ライバル企業との違いは？"></textarea></div>
            <div class="field-group"><label>Company (自社の武器)</label><textarea id="company_strength" placeholder="他社が真似できない独自の強み"></textarea></div>
        </div>

        <div id="tab3" class="tab-pane">
            <div class="swot-grid">
                <div class="swot-box s"><label>Strength (強み)</label><textarea id="s"></textarea></div>
                <div class="swot-box w"><label>Weakness (弱み)</label><textarea id="w"></textarea></div>
                <div class="swot-box o"><label>Opportunity (機会)</label><textarea id="o"></textarea></div>
                <div class="swot-box t"><label>Threat (脅威)</label><textarea id="t"></textarea></div>
            </div>
        </div>

        <div id="tab4" class="tab-pane">
            <div class="field-group"><label>志望理由（ワクワクする点）</label><textarea id="why" placeholder="なぜこの企業に入りたいと思ったか"></textarea></div>
            <div class="field-group"><label>どう貢献するか（自己PRとの接続）</label><textarea id="how" placeholder="自分の経験やスキルをどう活かせるか"></textarea></div>
        </div>

        <div class="save-btn-container">
            <button class="btn-primary" onclick="doSave()">データを保存</button>
        </div>
    </div>
</div>

<script>
    const storageKey = 'search_for_company_v1';
    let dataStore = JSON.parse(localStorage.getItem(storageKey) || '{}');
    let activeId = null;

    function refreshSidebar() {
        const list = document.getElementById('companyList');
        list.innerHTML = '';
        Object.keys(dataStore).sort().forEach(id => {
            const li = document.createElement('li');
            li.className = `company-item ${id === activeId ? 'active' : ''}`;
            li.innerHTML = `<span>🏢 ${id}</span> <span class="delete-icon" onclick="doDelete('${id}')">×</span>`;
            li.onclick = (e) => { if(!e.target.classList.contains('delete-icon')) loadComp(id); };
            list.appendChild(li);
        });
    }

    function addNew() {
        const name = prompt("分析したい企業名を入力してください");
        if (name && !dataStore[name]) {
            dataStore[name] = { url: '', vision: '', business: '', customer: '', competitor: '', company_strength: '', s: '', w: '', o: '', t: '', why: '', how: '' };
            loadComp(name);
        } else if (dataStore[name]) {
            alert('その企業は既に追加されています');
        }
    }

    function loadComp(id) {
        activeId = id;
        document.getElementById('main').style.display = 'block';
        document.getElementById('displayTitle').innerText = id;
        const d = dataStore[id];
        const flds = ['compUrl', 'vision', 'business', 'customer', 'competitor', 'company_strength', 's', 'w', 'o', 't', 'why', 'how'];
        flds.forEach(f => document.getElementById(f).value = d[f === 'compUrl' ? 'url' : f] || '');
        updateHp();
        refreshSidebar();
    }

    function updateHp() {
        const val = document.getElementById('compUrl').value;
        const btn = document.getElementById('hpLink');
        if (val) {
            btn.href = val.startsWith('http') ? val : 'https://' + val;
            btn.style.display = 'inline-block';
        } else { btn.style.display = 'none'; }
    }

    function doSave() {
        if (!activeId) return;
        const flds = ['vision', 'business', 'customer', 'competitor', 'company_strength', 's', 'w', 'o', 't', 'why', 'how'];
        flds.forEach(f => dataStore[activeId][f] = document.getElementById(f).value);
        dataStore[activeId].url = document.getElementById('compUrl').value;
        localStorage.setItem(storageKey, JSON.stringify(dataStore));
        alert('「' + activeId + '」のデータを保存しました');
    }

    function doDelete(id) {
        event.stopPropagation();
        if (confirm(id + ' をリストから削除しますか？')) {
            delete dataStore[id];
            localStorage.setItem(storageKey, JSON.stringify(dataStore));
            if (activeId === id) document.getElementById('main').style.display = 'none';
            refreshSidebar();
        }
    }

    function switchTab(e, tabId) {
        document.querySelectorAll('.tab-pane').forEach(p => p.classList.remove('active'));
        document.querySelectorAll('.tab-item').forEach(i => i.classList.remove('active'));
        document.getElementById(tabId).classList.add('active');
        e.target.classList.add('active');
    }

    // --- エクスポート・インポート機能 ---
    function exportData() {
        if (Object.keys(dataStore).length === 0) {
            alert('保存されているデータがありません');
            return;
        }
        const dataStr = JSON.stringify(dataStore, null, 2);
        const blob = new Blob([dataStr], {type: "application/json"});
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `search-for-company-${new Date().toISOString().slice(0,10)}.json`;
        a.click();
    }

    function importData(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = function(e) {
            try {
                const imported = JSON.parse(e.target.result);
                if (confirm('現在のデータを上書きして読み込みますか？')) {
                    dataStore = imported;
                    localStorage.setItem(storageKey, JSON.stringify(dataStore));
                    refreshSidebar();
                    document.getElementById('main').style.display = 'none';
                    alert('データの読み込みが完了しました');
                }
            } catch (err) {
                alert('エラー：正しいファイル形式（JSON）ではありません');
            }
        };
        reader.readAsText(file);
        event.target.value = ''; // 連続読み込みを可能にする
    }

    refreshSidebar();
</script>
</body>
</html>
