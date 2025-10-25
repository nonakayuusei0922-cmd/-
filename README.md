<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>BOT大量起動CPU負荷デモ（自己責任）</title>
<style>
  body{font-family:system-ui,-apple-system,"Hiragino Kaku Gothic ProN",Meiryo,sans-serif;background:#0b1020;color:#e6eef8;padding:18px}
  .card{background:rgba(255,255,255,0.03);border-radius:10px;padding:16px;margin-bottom:12px;box-shadow:0 6px 20px rgba(0,0,0,0.5)}
  label{display:block;margin:6px 0 4px;font-size:14px;color:#cbd5e1}
  input, select{padding:8px;border-radius:6px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:#fff;width:100%}
  button{padding:10px 14px;border-radius:8px;border:none;cursor:pointer;margin-right:8px}
  .btn-start{background:#ef4444;color:#fff}
  .btn-stop{background:#10b981;color:#042703;color:#fff}
  .btn-kill{background:#f59e0b;color:#000}
  .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:8px}
  .stats{display:flex;gap:12px;flex-wrap:wrap;margin-top:8px}
  .stat{background:rgba(255,255,255,0.02);padding:8px;border-radius:8px;min-width:120px;text-align:center}
  pre{white-space:pre-wrap;word-break:break-word;color:#cbd5e1}
  .warn{color:#fecaca;margin-top:8px}
  .small{font-size:13px;color:#94a3b8}
</style>
</head>
<body>
  <h1>BOT大量起動CPU負荷デモ（自己責任）</h1>
  <div class="card">
    <label>BOT数（1〜1000）</label>
    <input id="numBots" type="number" min="1" max="1000" value="200" />
    <label>同時アクティブBOT（並列実行数） — 安全のためここで制限</label>
    <input id="concurrency" type="number" min="1" max="1000" value="20" />
    <label>BOTあたりの「計算バッチサイズ（反復回数）」 — 大きいほど重くなる</label>
    <input id="batchSize" type="number" min="1000" max="20000000" value="2000000" />
    <label>BOTの待機（ミリ秒） — 各バッチ後に待つ時間（ブラウザの応答性確保用）</label>
    <input id="sleepMs" type="number" min="0" max="2000" value="50" />
    <div class="controls">
      <button id="startBtn" class="btn-start">開始</button>
      <button id="stopBtn" class="btn-stop" disabled>停止（各BOTに停止命令）</button>
      <button id="killBtn" class="btn-kill" disabled>強制破棄（terminate）</button>
    </div>
    <div class="warn small">
      ⚠ 実行はローカルでのみ行ってください。長時間の実行はCPU負荷・発熱・バッテリー消耗の原因になります。
    </div>
  </div>

  <div class="card">
    <div class="stats">
      <div class="stat"><div class="small">生成済み</div><div id="created">0</div></div>
      <div class="stat"><div class="small">アクティブ</div><div id="active">0</div></div>
      <div class="stat"><div class="small">停止済 / 破棄済</div><div id="stopped">0</div></div>
      <div class="stat"><div class="small">総ハートビート</div><div id="beats">0</div></div>
    </div>
    <div style="margin-top:12px">
      <label>ログ（Workerメッセージの簡易表示）</label>
      <pre id="log" style="height:140px;overflow:auto;background:rgba(0,0,0,0.4);padding:10px;border-radius:8px"></pre>
    </div>
  </div>

<script>
/*
  シンプルなWorkerスクリプト（Blobで生成）
  - 'start' を受けるとループ開始
  - 各バッチで重い計算（Math.sqrt等）を行い、完了後に短くsleepしてyieldする
  - 'stop' を受けるとループを終える（安全停止）
*/
const workerSrc = `
self.onmessage = function(e) {
  const msg = e.data;
  if (msg && msg.cmd === 'start') {
    const batchSize = msg.batchSize || 2000000;
    const sleepMs = Math.max(0, msg.sleepMs || 50);
    let running = true;
    let beats = 0;
    // 非同期ループ
    (async function loop() {
      while (running) {
        // 重めの計算バッチ
        let x = 0.0;
        for (let i = 0; i < batchSize; i++) {
          // ランダムな計算（簡単に負荷）
          x += Math.sqrt((i + 1) * Math.random());
        }
        beats++;
        // 定期的にメインスレッドにハートビートを送る
        if (beats % 1 === 0) {
          self.postMessage({ type: 'beat', beats: beats });
        }
        // 待機（yield）してブラウザの応答性を残す
        await new Promise(r => setTimeout(r, sleepMs));
      }
      self.postMessage({ type: 'stopped' });
    })();
    // メッセージ受け取りで停止を切替可能
    self.onmessage = function(ev) {
      if (ev.data && ev.data.cmd === 'stop') {
        running = false;
      }
    };
  }
};
`;

// Blob URL 作成
const blob = new Blob([workerSrc], { type: 'application/javascript' });
const workerURL = URL.createObjectURL(blob);

let workers = []; // { worker, id, state }
let created = 0, active = 0, stopped = 0, beats = 0;
let stopping = false;
let killing = false;

const el = {
  startBtn: document.getElementById('startBtn'),
  stopBtn: document.getElementById('stopBtn'),
  killBtn: document.getElementById('killBtn'),
  numBots: document.getElementById('numBots'),
  concurrency: document.getElementById('concurrency'),
  batchSize: document.getElementById('batchSize'),
  sleepMs: document.getElementById('sleepMs'),
  created: document.getElementById('created'),
  active: document.getElementById('active'),
  stopped: document.getElementById('stopped'),
  beats: document.getElementById('beats'),
  log: document.getElementById('log')
};

function log(msg){
  const time = new Date().toLocaleTimeString();
  el.log.textContent = '[' + time + '] ' + msg + '\n' + el.log.textContent;
  if (el.log.textContent.length > 20000) el.log.textContent = el.log.textContent.slice(0,20000);
}

function updateStats(){
  el.created.textContent = created;
  el.active.textContent = active;
  el.stopped.textContent = stopped;
  el.beats.textContent = beats;
}

function createWorker(id){
  const w = new Worker(workerURL);
  const rec = { worker: w, id, state: 'idle' };
  w.onmessage = (ev) => {
    const d = ev.data;
    if (d && d.type === 'beat') {
      beats++;
      updateStats();
      // 非常に頻繁な更新を抑えるためログはほどほどに
      if (beats % 50 === 0) log(`worker#${id} beat ${d.beats}`);
    } else if (d && d.type === 'stopped') {
      rec.state = 'stopped';
      active = Math.max(0, active - 1);
      stopped++;
      updateStats();
      log(`worker#${id} stopped gracefully`);
    }
  };
  return rec;
}

// ワーカーを段階的に起動して同時アクティブ数を制御する
async function startBots(){
  stopping = false;
  killing = false;
  workers = [];
  created = active = stopped = beats = 0;
  updateStats();
  el.log.textContent = '';
  const total = Math.min(1000, Math.max(1, parseInt(el.numBots.value || '1')));
  const concurrency = Math.max(1, Math.min(1000, parseInt(el.concurrency.value || '10')));
  const batchSize = Math.max(1000, parseInt(el.batchSize.value || '2000000'));
  const sleepMs = Math.max(0, parseInt(el.sleepMs.value || '50'));

  el.startBtn.disabled = true;
  el.stopBtn.disabled = false;
  el.killBtn.disabled = false;

  log(`開始: total=${total}, concurrency=${concurrency}, batchSize=${batchSize}, sleepMs=${sleepMs}`);

  // 全ワーカーオブジェクトを作るが、start命令は同時concurrencyに合わせて行う
  for (let i=0;i<total;i++){
    workers.push(createWorker(i+1));
    created++;
    updateStats();
  }

  // 階段式にアクティブなワーカーを起動する
  let nextIndex = 0;
  const startWindow = async () => {
    while(nextIndex < workers.length && !stopping && !killing){
      // count active
      active = workers.filter(w=> w.state === 'running').length;
      const canStart = concurrency - active;
      if (canStart <= 0){
        // 少し待ってから再評価
        await new Promise(r => setTimeout(r, 100));
        continue;
      }
      // start up to canStart workers
      for (let k=0;k<canStart && nextIndex < workers.length;k++){
        const rec = workers[nextIndex++];
        rec.state = 'running';
        active++;
        // 指定パラメータで開始命令を送る
        rec.worker.postMessage({ cmd: 'start', batchSize, sleepMs });
        // workerのonmessage will update beats/stopped
      }
      updateStats();
      // 緩やかな起動（急激に全部立ち上げない）
      await new Promise(r => setTimeout(r, 200));
    }
  };

  startWindow();
}

// 停止（各ワーカーに停止命令を送る — ワーカーはループを抜けて 'stopped' を送る）
function stopBots(){
  if (!workers || workers.length === 0) return;
  stopping = true;
  workers.forEach(rec => {
    try {
      if (rec && rec.worker && rec.state === 'running') {
        rec.worker.postMessage({ cmd: 'stop' });
        rec.state = 'stopping';
      }
    } catch (e) { /* ignore */ }
  });
  el.startBtn.disabled = false;
  el.stopBtn.disabled = true;
  log('停止命令を送信しました（ワーカーは順次停止します）');
}

// 強制破棄（terminate） — 即座にワーカーを切断する
function killBots(){
  if (!workers || workers.length === 0) return;
  killing = true;
  workers.forEach(rec => {
    try {
      if (rec && rec.worker) {
        rec.worker.terminate();
        rec.state = 'terminated';
        stopped++;
      }
    } catch (e) {}
  });
  // 解放
  workers = [];
  created = 0;
  active = 0;
  updateStats();
  el.startBtn.disabled = false;
  el.stopBtn.disabled = true;
  el.killBtn.disabled = true;
  log('全ワーカーを強制破棄（terminate）しました');
}

el.startBtn.addEventListener('click', () => {
  startBots().catch(e => log('start error: '+e));
});
el.stopBtn.addEventListener('click', () => stopBots());
el.killBtn.addEventListener('click', () => {
  if (confirm('強制的に全ワーカーを破棄します。本当に実行しますか？')) killBots();
});

// タブを離れたら自動停止（安全策）
window.addEventListener('blur', () => {
  if (workers && workers.length > 0) {
    log('ウィンドウがフォーカスを失いました。安全のため自動停止します。');
    stopBots();
  }
});

// ページを離れるときはWorkerを破棄
window.addEventListener('beforeunload', () => {
  if (workers && workers.length > 0) {
    workers.forEach(r => { try { r.worker.terminate(); } catch(e){} });
    workers = [];
  }
});
</script>
</body>
</html>
