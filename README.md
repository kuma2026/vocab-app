# vocab-app
<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>語彙学習（英語→意味→答え表示）</title>
  <style>
    :root { --bg:#0b1220; --card:#101a33; --text:#e8eefc; --muted:#a9b6d6; --accent:#6aa6ff; --ok:#41d17a; --ng:#ff6a6a; }
    body { margin:0; font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Noto Sans JP", sans-serif; background:linear-gradient(180deg,#060a14, #0b1220); color:var(--text); }
    .wrap { max-width: 980px; margin: 0 auto; padding: 18px 14px 42px; }
    header { display:flex; gap:12px; flex-wrap:wrap; align-items:center; justify-content:space-between; margin-bottom:14px; }
    h1 { font-size: 18px; margin: 0; color: var(--text); }
    .sub { font-size: 12px; color: var(--muted); }
    .row { display:flex; gap:10px; flex-wrap:wrap; align-items:center; }
    select, button, input {
      background:#0c1630; color:var(--text); border:1px solid #2a3a63; border-radius:10px;
      padding:10px 12px; font-size:14px;
    }
    button { cursor:pointer; }
    button.primary { background: linear-gradient(180deg, #2e6bff, #1d4ed8); border-color:#3a6cff; }
    button.ghost { background: transparent; }
    button.ok { border-color: rgba(65,209,122,.5); }
    button.ng { border-color: rgba(255,106,106,.5); }
    .grid { display:grid; grid-template-columns: 1.4fr .6fr; gap:12px; }
    @media (max-width: 880px){ .grid { grid-template-columns: 1fr; } }
    .card {
      background: radial-gradient(1200px 300px at 10% 0%, rgba(106,166,255,.15), transparent 55%), var(--card);
      border: 1px solid rgba(106,166,255,.18);
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 10px 24px rgba(0,0,0,.35);
      min-height: 240px;
    }
    .badge { display:inline-flex; align-items:center; gap:8px; padding:6px 10px; border-radius:999px;
      background: rgba(106,166,255,.14); border: 1px solid rgba(106,166,255,.25); color: var(--text); font-size: 12px; }
    .term { font-size: 30px; letter-spacing:.2px; margin: 10px 0 4px; }
    .hint { color: var(--muted); font-size: 13px; margin-bottom: 12px; line-height: 1.55; }
    .hr { height:1px; background: rgba(255,255,255,.08); margin: 14px 0; }
    .answer .jp { font-size: 22px; margin: 6px 0 8px; }
    .answer .note { color: var(--muted); font-size: 13px; line-height: 1.6; }
    .statusline { display:flex; gap:10px; flex-wrap:wrap; color: var(--muted); font-size: 12px; }
    .kpi { display:flex; gap:10px; flex-wrap:wrap; }
    .pill { background: rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.10); border-radius:999px; padding:6px 10px; font-size:12px; color: var(--text); }
    .small { font-size: 12px; color: var(--muted); }
    .list { max-height: 240px; overflow:auto; padding-right:6px; }
    .list .item { display:flex; justify-content:space-between; gap:10px; padding:8px 10px; border-radius:12px; border:1px solid rgba(255,255,255,.08); background: rgba(0,0,0,.12); margin-bottom:8px; }
    .item .left { display:flex; flex-direction:column; gap:2px; }
    .item .e { font-weight: 600; }
    .item .c { font-size: 11px; color: var(--muted); }
    .item .r { font-size: 11px; color: var(--muted); text-align:right; min-width: 90px; }
    .footer { margin-top: 12px; display:flex; gap:10px; flex-wrap:wrap; align-items:center; justify-content:space-between; }
    .toggle { display:flex; gap:8px; align-items:center; }
    .toggle input { width: 18px; height: 18px; }
    a { color: var(--accent); }
  </style>
</head>
<body>
<div class="wrap">
  <header>
    <div>
      <h1>語彙学習アプリ（英語→意味を想起→クリックで答え表示）</h1>
      <div class="sub">区分付き出題／シャッフル／正誤記録（localStorage保存）／進捗表示</div>
    </div>
    <div class="row">
      <label class="small">区分</label>
      <select id="category"></select>
      <button class="ghost" id="shuffle">シャッフル</button>
      <button class="ghost" id="reset">学習履歴リセット</button>
    </div>
  </header>

  <div class="grid">
    <section class="card" id="card">
      <div class="row" style="justify-content:space-between;">
        <span class="badge" id="catBadge">—</span>
        <span class="small" id="indexInfo">—</span>
      </div>

      <div id="questionView">
        <div class="term" id="term">—</div>
        <div class="hint">この英語の意味（日本語）を考えてください。<br>準備ができたら「答えを見る」を押してください。</div>
        <div class="row">
          <button class="primary" id="showAnswer">答えを見る</button>
          <button class="ghost" id="prev">前へ</button>
          <button class="ghost" id="next">次へ</button>
        </div>
        <div class="hr"></div>
        <div class="statusline">
          <span id="lastResult">直近結果：—</span>
          <span>※「正解/不正解」を押すと記録され、同一端末で保持されます。</span>
        </div>
      </div>

      <div id="answerView" style="display:none;">
        <div class="answer">
          <div class="small">【答え】</div>
          <div class="jp" id="jp">—</div>
          <div class="small">【補足】</div>
          <div class="note" id="note">—</div>
        </div>
        <div class="hr"></div>
        <div class="row">
          <button class="ok" id="markOk">正解</button>
          <button class="ng" id="markNg">不正解</button>
          <button class="ghost" id="backToQ">戻る</button>
          <button class="ghost" id="next2">次へ</button>
        </div>
      </div>
    </section>

    <aside class="card">
      <div class="row" style="justify-content:space-between;">
        <div style="font-weight:700;">進捗</div>
        <div class="toggle">
          <input type="checkbox" id="onlyWeak" />
          <label for="onlyWeak" class="small">不正解のみ出題</label>
        </div>
      </div>
      <div class="kpi" style="margin-top:10px;">
        <div class="pill" id="kpiTotal">総数：—</div>
        <div class="pill" id="kpiSeen">学習：—</div>
        <div class="pill" id="kpiAcc">正解率：—</div>
      </div>

      <div class="hr"></div>
      <div class="small" style="margin-bottom:8px;">最近の記録（上位10件）</div>
      <div class="list" id="recent"></div>

      <div class="footer">
        <div class="small">ヒント：区分を絞ってからシャッフルすると、会議テーマ別に暗記できます。</div>
      </div>
    </aside>
  </div>

  <div class="small" style="margin-top:12px; opacity:.9;">
    ※ 本HTMLはローカルで動作します。社内ネットワークに接続不要です。<br>
    ※ データ追加は、下部の <code>VOCAB</code> 配列に行を足してください。
  </div>
</div>

<script>
/** ========= データ（ご提示の①〜⑦） ========= */
const VOCAB = [
  // ① 進捗・会議運営（Steering & Progress）
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"actionable item", jp:"実行項目", note:"作業化ステップ"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"activity log", jp:"活動記録", note:"追跡ドキュメント"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"aligned schedule", jp:"調整済スケジュール", note:"部門横断で承認"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"alignment", jp:"認識合わせ", note:"ステークホルダー調整"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"clarification", jp:"認識合わせ", note:"誤解解消時"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"completion", jp:"完了", note:"ステータス報告語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"current phase", jp:"現フェーズ", note:"状態確認"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"current status", jp:"現状", note:"開始時点の報告語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"delayed / delay", jp:"遅延", note:"遅れの状態"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"deliverable", jp:"成果物", note:"UAT完了物など"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"delivery", jp:"デリバリー", note:"成果物提出"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"delivery timing", jp:"提供タイミング", note:"スケジュール論点"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"dependency", jp:"依存関係", note:"遅延伝播要因"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"dependency mapping", jp:"依存関係整理", note:"遅延管理に使用"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"dependency risk", jp:"依存リスク", note:"他要因遅延の懸念"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"detailed breakdown", jp:"詳細分解", note:"スケジュール明細"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"escalation path", jp:"エスカレーション", note:"課題高止まり防止"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"execution gap", jp:"実行差異", note:"計画との差"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"execution plan", jp:"実行計画", note:"実施内容具体化"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"execution status", jp:"実行状況", note:"進捗を示す語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"expectation setting", jp:"期待値調整", note:"go-live判断材料"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"expected completion", jp:"想定完了時期", note:"deadlineではない"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"expected timeline", jp:"想定スケジュール", note:"見込みの時期"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"final decision", jp:"最終決定", note:"sponsor判断"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"follow-up point", jp:"宿題", note:"次回対応内容"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"go/no-go", jp:"可否判断", note:"ローンチ前の結論"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"go-live date", jp:"本番開始日", note:"ローンチ日と同義"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"implementation stage", jp:"導入段階", note:"進捗説明語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"kick-off", jp:"キックオフ", note:"開始合図"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"major update", jp:"主要更新", note:"会議説明で使用"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"meeting slot", jp:"会議枠", note:"次回日程調整"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"milestone", jp:"マイルストーン", note:"重要中間点"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"monthly steering", jp:"月次ステアリング", note:"月次方針会議"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"next session", jp:"次回会議", note:"1/7予定"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"next step", jp:"次ステップ", note:"アクション提示"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"on track", jp:"計画通り", note:"問題なしの意味"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"open point", jp:"未決項目", note:"翌回議題化"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"open question", jp:"質問受付", note:"floor opened"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"operational go-live", jp:"運用上のGoライブ", note:"受付開始日"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"operational status", jp:"稼働状況", note:"本番後フェーズ"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"overall status", jp:"全体状況", note:"全体説明で使用"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"partially done", jp:"一部完了", note:"次回持越し含む"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"pending task", jp:"未完了タスク", note:"次回アクション候補"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"phase", jp:"フェーズ", note:"工程区分"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"phase breakdown", jp:"フェーズ分割", note:"詳細化資料内"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"phase completion", jp:"フェーズ完了", note:"完了報告語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"phase transition", jp:"フェーズ移行", note:"要件→開発など"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"planning cycle", jp:"計画サイクル", note:"年次更新含む"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"progress", jp:"進捗", note:"状況説明の中心語"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"progress alignment", jp:"進捗整合", note:"認識一致"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"progress check", jp:"進捗確認", note:"定例の冒頭"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"project summary", jp:"全体概要", note:"スライド冒頭"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"question / comment", jp:"質問・コメント", note:"会議締めで使用"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"readiness", jp:"準備状況", note:"go-live判断要素"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"reconfirm", jp:"再確認", note:"sign-off条件"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"reschedule", jp:"再調整", note:"日程修正時"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"roll-forward", jp:"ロールフォワード", note:"予定移動"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"schedule review", jp:"スケジュール見直し", note:"遅延時に必須"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"scheduling constraint", jp:"スケジュール制約", note:"年末年始休暇"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"scope", jp:"スコープ", note:"範囲定義"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"scope change", jp:"スコープ変更", note:"要件追加・削除"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"scope clarification", jp:"範囲明確化", note:"誤解解消"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"side discussion", jp:"付帯論点", note:"BAU振分等"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"sign-off email", jp:"承認メール", note:"公式エビデンス"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"sponsor", jp:"スポンサー", note:"最終意思決定者"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"status update", jp:"進捗共有", note:"会議冒頭で使用"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"steering committee (SteerCo)", jp:"ステアリングコミッティ", note:"方針会議"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"summary", jp:"まとめ", note:"wrap-up前"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"target date", jp:"目標日", note:"期限管理"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"technical go-live", jp:"技術的Goライブ", note:"稼働可能状態"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"time constraint", jp:"時間制約", note:"遅延の背景"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"time schedule", jp:"スケジュール", note:"フェーズ全体"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"timeline shift", jp:"タイムライン移動", note:"遅延・前倒し含む"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"tracking", jp:"追跡", note:"KPI進捗監視"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"validation", jp:"検証", note:"UAT/本番両方"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"workstream", jp:"作業単位", note:"lotと同義"},
  {cat:"① 進捗・会議運営（Steering & Progress）", en:"wrap-up", jp:"締め", note:"会議終了前"},

  // ② 予算・契約・人材（Budget / Contract / Resource）
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"access right", jp:"権限", note:"admin権限検討"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"admin assignment", jp:"権限付与", note:"投資財務側中心"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"aftercare support", jp:"移行後支援期間", note:"約1か月"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"allocation", jp:"配分", note:"費用・工数"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"approval rule", jp:"承認ルール", note:"expense type操作含む"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"audit translation", jp:"監査ルール翻訳", note:"反映依頼済"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"BAU responsibility", jp:"BAU責任分担", note:"説明会予定"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"bid", jp:"見積入札", note:"調達プロセス"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"budget tracking", jp:"予算追跡", note:"実績＋計画確認"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"budget variance", jp:"予算差異", note:"単年・複数年に使用"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"carry-over", jp:"繰越", note:"次年度持越し"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"change request", jp:"変更要求", note:"go-live後対応"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"committed cost", jp:"コミット済費用", note:"契約確定分"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"configuration ownership", jp:"設定責任", note:"local admin決定事項"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"contract amendment", jp:"契約修正", note:"条件変更"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"contract signature", jp:"契約締結", note:"Panasonic契約"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"cost baseline", jp:"費用基準", note:"初期承認値"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"delivery schedule", jp:"納期", note:"設定反映タイミング"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"dependency", jp:"依存関係", note:"UAT→移行"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"extension request", jp:"契約延長要請", note:"ベンダー調整時"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"external resource", jp:"外部リソース", note:"ベンダー他"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"financial allocation", jp:"予算配分", note:"ロット別"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"forecast", jp:"見通し", note:"実績＋予定"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"handover", jp:"引継ぎ", note:"aftercare期間含む"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"headcount", jp:"人数", note:"人員計画"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"hiring freeze", jp:"採用凍結", note:"コスト削減時"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"internal resource", jp:"内部リソース", note:"自社側"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"localized translation", jp:"ローカライズ翻訳", note:"audit rule変更時"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"multi-year budget", jp:"複数年度予算", note:"MF遅延に影響"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"NDA (non-disclosure agreement)", jp:"秘密保持契約", note:"契約前提"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"negotiation", jp:"交渉", note:"値段・条項等"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"OPEX", jp:"運用費用", note:"Web21ライセンス区分先"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"overspending", jp:"過剰支出", note:"想定超過"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"overtime", jp:"残業", note:"工数逼迫時"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"ownership", jp:"所有・責任区分", note:"local adminで議論"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"ownership decision", jp:"所有者決定", note:"2階層 local admin"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"procurement team", jp:"調達チーム", note:"交渉担当"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"proposal", jp:"提案書", note:"ベンダー提出"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"ramp-up", jp:"増員立上げ", note:"dev投入"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"resource", jp:"リソース", note:"人員・能力"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"resource planning", jp:"リソース計画", note:"BAUに影響"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"scope separation", jp:"スコープ分離", note:"CRとgo-live切分け"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"service window", jp:"サービス期間", note:"aftercare定義"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"single-year budget", jp:"単年度予算", note:"差異管理"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"software license", jp:"ソフトウェアライセンス", note:"CS OPEX側へ計上"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"support expiration", jp:"直接支援終了", note:"aftercare後"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"system vendor", jp:"システムベンダー", note:"コスト区分"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"ticket assignment", jp:"チケット割当", note:"ServiceNowにて"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"underspending", jp:"支出不足", note:"計画より使わない"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"utilization", jp:"稼働率", note:"人材効率指標"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"vendor", jp:"ベンダー", note:"Panasonic等"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"workforce planning", jp:"人員計画", note:"リソース管理"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"workload", jp:"作業量", note:"キャパ調整"},
  {cat:"② 予算・契約・人材（Budget / Contract / Resource）", en:"workload split", jp:"作業分担", note:"BAU vs Concur"},

  // ③ Concur・会計連携（Concur Integration）
  {cat:"③ Concur・会計連携（Concur Integration）", en:"accounting file", jp:"会計連携ファイル", note:"会計転送用"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"automated report", jp:"自動レポート", note:"Concur送信"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"Concur", jp:"コンカー", note:"経費SaaS"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"contingency plan", jp:"予備計画", note:"fallbackと対"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"cost center", jp:"コストセンター", note:"UAT連携済"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"cutover plan", jp:"移行計画", note:"連携停止→本番開始"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"dependency mapping", jp:"依存関係一覧", note:"Concur→INFOSなど"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"duplicate payment", jp:"重複支払", note:"回避前提"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"exchange rate variance", jp:"為替差分", note:"5%超の扱い"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"execution window", jp:"実行期間", note:"本番反映時間帯"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"expense tool", jp:"経費連携ツール", note:"FBデータ作成"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"expense type", jp:"経費区分", note:"変更依頼対象"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"export report", jp:"レポート出力", note:"Excel形式"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"FB data", jp:"FBデータ", note:"計上元データ"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"field change", jp:"項目変更", note:"local admin権限"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"field mapping", jp:"項目マッピング", note:"accounting mapping同義"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"functional validation", jp:"機能検証", note:"UAT範囲"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"GL account", jp:"総勘定元帳科目", note:"会計連携必須項目"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"go-live", jp:"本番稼働", note:"補助語"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"incident log", jp:"インシデント記録", note:"稼働後対応用"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"informative alert", jp:"情報アラート", note:"ブロックしない警告"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"integration", jp:"連携", note:"Concur↔会計"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"manual change", jp:"手動変更", note:"為替変更等"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"mapping", jp:"マッピング", note:"GL/科目等"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"operation handover", jp:"運用引継ぎ", note:"BAU移行"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"penny test", jp:"ペニーテスト", note:"1円送金で疎通確認"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"policy change", jp:"ポリシー変更", note:"local admin領域"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"production deployment", jp:"本番反映", note:"UAT後実施"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"production readiness", jp:"本番準備", note:"go-live前の指標"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"production test", jp:"本番テスト", note:"稼働前確認"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"production validation", jp:"本番確認", note:"制約により一部不可"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"productive usage", jp:"本番使用", note:"UAT後フェーズ"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"reconciliation", jp:"照合", note:"FB生成後確認"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"reimbursement", jp:"精算処理", note:"欠損防止が重要"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"reporting extraction", jp:"レポート抽出", note:"managerとprocessor差"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"SAP Concur", jp:"SAPコンカー", note:"経費管理SaaS"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"service in", jp:"サービスイン", note:"Concur開始"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"sign-off", jp:"承認", note:"UAT終了宣言"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"support model", jp:"サポート体系", note:"引継ぎ範囲"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"test cycle", jp:"テストサイクル", note:"UAT期間の単位"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"test evidence", jp:"テスト証跡", note:"UATで必須"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"UAT", jp:"受入テスト", note:"Sign-off条件"},
  {cat:"③ Concur・会計連携（Concur Integration）", en:"UAT environment", jp:"UAT環境", note:"本番差異あり"},

  // ④ MFクラウド導入（MajorFlow Cloud）
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"add-on development", jp:"追加開発", note:"標準外対応"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"code freeze", jp:"コード凍結", note:"変更禁止点"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"compatibility issue", jp:"互換性問題", note:"移行時に発生"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"configuration", jp:"設定", note:"Science/INFOS設定"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"cutover", jp:"移行切替", note:"MF→Concur"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"fallback", jp:"逆戻り", note:"rollback条件"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"feature gap", jp:"機能差分", note:"add-on判断材料"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"implementation", jp:"導入", note:"契約締結後開始"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"legacy system", jp:"レガシー", note:"MFオンプレ"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"maintenance window", jp:"メンテナンス時間", note:"SaaSの夜間更新"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"MajorFlow cloud", jp:"MFクラウド", note:"本体"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"maturity handover", jp:"運用移行", note:"aftercare後"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"migration", jp:"移行", note:"MF→Concur"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"operation guideline", jp:"運用ガイドライン", note:"BAU運用原則"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"performance degradation", jp:"性能劣化", note:"cloud懸念"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"performance impact", jp:"性能影響", note:"MF→Concur差"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"production stability", jp:"本番安定性", note:"連携が鍵"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"provisioning rule", jp:"権限付与ルール", note:"運用設計要"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"requirement add-on", jp:"追加要件", note:"拡張対応"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"rollback trigger", jp:"ロールバック条件", note:"本番停止時判断"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"service degradation", jp:"サービス劣化", note:"障害判断語"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"tenant configuration", jp:"テナント設定", note:"SaaS特有語"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"training material", jp:"研修資料", note:"Panasonic提供"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"UAT scope", jp:"UAT範囲", note:"MF連携差分影響"},
  {cat:"④ MFクラウド導入（MajorFlow Cloud）", en:"usage policy", jp:"利用ポリシー", note:"cloud必須文書"},

  // ⑤ 個人情報管理・支払（SLIT & Personal Data）
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"anonymization", jp:"匿名化", note:"audit対応"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"anonymized data", jp:"匿名化データ", note:"代替処理時の手段"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"data access", jp:"データ閲覧権限", note:"manager限定"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"data handling", jp:"データ取扱い", note:"実務に直結"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"data leakage", jp:"情報漏洩", note:"cloud移行懸念"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"data masking", jp:"データマスキング", note:"値を隠して保持"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"data verification", jp:"データ検証", note:"重複支払防止"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"disposal procedure", jp:"廃棄手順", note:"個人情報削除"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"disposal rule", jp:"廃棄ルール", note:"BAU説明範囲"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"individual bank account", jp:"個人口座情報", note:"SLIT利用理由"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"manual creation", jp:"手動作成", note:"SLIT作業方式"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"manual entry", jp:"手入力", note:"自動化ではない"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"masking", jp:"マスキング", note:"表示制御"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"maturity payment", jp:"満期保険金支払", note:"SLIT対象"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"operator assignment", jp:"操作担当割当", note:"SLIT実務"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"personal data", jp:"個人データ", note:"GDPR相当概念"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"personal data", jp:"個人情報", note:"GDPR同等"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"retention policy", jp:"保存方針", note:"監査要求と一致"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"sensitive data", jp:"機微情報", note:"口座・保険含む"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"sensitive information", jp:"機微情報", note:"銀行口座・保険情報"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"separated storage", jp:"分離保管", note:"個人情報と業務データを分離"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"SLIT tool", jp:"SLITツール", note:"個人情報避けの代替"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"verification list", jp:"検証対象一覧", note:"BAU作業領域"},
  {cat:"⑤ 個人情報管理・支払（SLIT & Personal Data）", en:"verification log", jp:"検証ログ", note:"FB作成確認証跡"},

  // ⑥ 監査・セキュリティ（Audit / Security / Assessment）
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"access control", jp:"アクセス制御", note:"個人情報扱い必須"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"access control", jp:"アクセス制御", note:"local admin定義"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"approval trail", jp:"承認履歴", note:"証跡保持"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"assessment", jp:"評価", note:"セキュリティ含む"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"audit", jp:"監査", note:"コメント待ち"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"audit evidence", jp:"監査証跡", note:"sign-offメール必須"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"audit rule", jp:"監査ルール", note:"日本語訳反映予定"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"audit trail", jp:"監査証跡", note:"ログ保持"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"availability", jp:"可用性", note:"CIA三要素"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"compliance check", jp:"コンプライアンス確認", note:"policy遵守"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"confidentiality", jp:"機密性", note:"CIA三要素"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"configuration audit", jp:"設定監査", note:"policy差異確認"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"integration risk", jp:"連携リスク", note:"reimbursement欠損"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"integrity", jp:"完全性", note:"CIA三要素"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"observation item", jp:"指摘事項", note:"audit commentと同義"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"penetration test", jp:"侵入テスト", note:"セキュリティ検証"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"privilege control", jp:"権限制御", note:"admin制限"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"remedial action", jp:"是正対応", note:"observation対応"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"risk exposure", jp:"リスク顕在化", note:"影響評価"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"risk exposure", jp:"リスク顕在化", note:"duplicate支払等"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"risk mitigation", jp:"リスク軽減策", note:"incident対策"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"security guideline", jp:"セキュリティ指針", note:"運用前提"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"security operation", jp:"セキュリティ運用", note:"SLIT前提"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"vulnerability", jp:"脆弱性", note:"Cloud前提議題"},
  {cat:"⑥ 監査・セキュリティ（Audit / Security / Assessment）", en:"vulnerability scan", jp:"脆弱性スキャン", note:"CLS前に必要"},

  // ⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"adjourn", jp:"閉会", note:"締めの表現"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"alignment call", jp:"認識合わせ会議", note:"進捗調整"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"articulation", jp:"明確化", note:"explanationより精密"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"availability", jp:"参加可能時間", note:"日程調整"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"clarification", jp:"明確化", note:"誤解解消時"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"closing remark", jp:"締め言葉", note:"最後の挨拶"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"deep dive session", jp:"詳細検討会", note:"ステアリング後に実施"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"direct support", jp:"直接支援", note:"aftercare期間のみ"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"double-check", jp:"二重確認", note:"GL/expense項目"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"escalation", jp:"エスカレーション", note:"課題上申"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"expectation alignment", jp:"期待値調整", note:"go-live判断"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"floor opened", jp:"発言受付します", note:"質問タイミングで使用"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"follow-up", jp:"フォローアップ", note:"宿題確認"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"immediate follow-up", jp:"直後対応", note:"会議直後のメール"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"informative only", jp:"情報のみ", note:"alert動作ルール"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"interpreter", jp:"通訳者", note:"Webex翻訳文脈"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"interpreter", jp:"通訳", note:"日本語要約含む"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"no blocking", jp:"ブロックしない", note:"expense提出可能条件"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"open floor", jp:"質問どうぞ", note:"floor opened"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"partially", jp:"部分的に", note:"通訳理解確認"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"partially confirmed", jp:"一部確認済", note:"本番環境で制約あり"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"pending action", jp:"保留作業", note:"翻訳反映・報告等"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"reconfirm by email", jp:"メール再確認依頼", note:"pen test sign-off等"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"reiterate", jp:"再度述べる", note:"誤解解消時"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"service-in date", jp:"サービスイン日", note:"1/16予定"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"simultaneous translation", jp:"同時通訳", note:"会議支援"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"slot", jp:"会議枠", note:"次回予定"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"translation", jp:"翻訳", note:"Webex文脈"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"translation resend", jp:"翻訳再送", note:"「送ったが届かない」対応"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"wrap-up", jp:"まとめ", note:"会議締め"},
  {cat:"⑦ 会議用語・調整・社内コミュニケーション（Meeting & Coordination）", en:"year-end break", jp:"年末年始休暇", note:"UAT進捗影響"},
];

/** ========= ロジック ========= */
const LS_KEY = "vocab_app_v1";
const state = loadState();

const elCat = document.getElementById("category");
const elShuffle = document.getElementById("shuffle");
const elReset = document.getElementById("reset");
const elOnlyWeak = document.getElementById("onlyWeak");

const elCatBadge = document.getElementById("catBadge");
const elIndexInfo = document.getElementById("indexInfo");
const elTerm = document.getElementById("term");

const elQ = document.getElementById("questionView");
const elA = document.getElementById("answerView");
const elShow = document.getElementById("showAnswer");
const elBack = document.getElementById("backToQ");
const elPrev = document.getElementById("prev");
const elNext = document.getElementById("next");
const elNext2 = document.getElementById("next2");
const elJP = document.getElementById("jp");
const elNote = document.getElementById("note");
const elOk = document.getElementById("markOk");
const elNg = document.getElementById("markNg");
const elLast = document.getElementById("lastResult");

const elKpiTotal = document.getElementById("kpiTotal");
const elKpiSeen = document.getElementById("kpiSeen");
const elKpiAcc = document.getElementById("kpiAcc");
const elRecent = document.getElementById("recent");

const categories = ["すべて", ...Array.from(new Set(VOCAB.map(v => v.cat)))];
for (const c of categories) {
  const opt = document.createElement("option");
  opt.value = c; opt.textContent = c;
  elCat.appendChild(opt);
}

if (state.category && categories.includes(state.category)) elCat.value = state.category;
elOnlyWeak.checked = !!state.onlyWeak;

let pool = buildPool();
let idx = Math.min(state.index ?? 0, Math.max(pool.length - 1, 0));

render();

elCat.addEventListener("change", () => {
  state.category = elCat.value;
  idx = 0;
  pool = buildPool();
  saveState();
  render();
});

elOnlyWeak.addEventListener("change", () => {
  state.onlyWeak = elOnlyWeak.checked;
  idx = 0;
  pool = buildPool();
  saveState();
  render();
});

elShuffle.addEventListener("click", () => {
  pool = shuffle([...pool]);
  idx = 0;
  saveState();
  render();
});

elReset.addEventListener("click", () => {
  if (!confirm("学習履歴（正誤・最近の記録）をリセットします。よろしいですか？")) return;
  state.records = {};
  state.recent = [];
  state.index = 0;
  saveState();
  pool = buildPool();
  idx = 0;
  render();
});

elShow.addEventListener("click", () => {
  showAnswer();
});

elBack.addEventListener("click", () => {
  elA.style.display = "none";
  elQ.style.display = "block";
});

elPrev.addEventListener("click", () => move(-1));
elNext.addEventListener("click", () => move(1));
elNext2.addEventListener("click", () => { elA.style.display="none"; elQ.style.display="block"; move(1); });

elOk.addEventListener("click", () => mark(true));
elNg.addEventListener("click", () => mark(false));

document.addEventListener("keydown", (e) => {
  if (e.key === "ArrowLeft") move(-1);
  if (e.key === "ArrowRight") move(1);
  if (e.key === "Enter") {
    if (elQ.style.display !== "none") showAnswer();
    else elA.style.display="none", elQ.style.display="block";
  }
});

function buildPool(){
  const cat = elCat.value || "すべて";
  let items = VOCAB.map((v,i)=>({ ...v, id:i }));
  if (cat !== "すべて") items = items.filter(x => x.cat === cat);

  if (state.onlyWeak){
    items = items.filter(x => (state.records?.[x.id]?.ng ?? 0) > 0);
    // 0件になった場合は全件にフォールバック
    if (items.length === 0) items = (cat==="すべて") ? VOCAB.map((v,i)=>({ ...v, id:i })) : VOCAB.map((v,i)=>({ ...v, id:i })).filter(x=>x.cat===cat);
  }
  return items;
}

function render(){
  if (pool.length === 0){
    elCatBadge.textContent = "—";
    elTerm.textContent = "出題対象がありません";
    elIndexInfo.textContent = "—";
    return;
  }
  idx = clamp(idx, 0, pool.length-1);
  state.index = idx;
  saveState();

  const item = pool[idx];
  elCatBadge.textContent = item.cat;
  elTerm.textContent = item.en;
  elIndexInfo.textContent = `${idx+1} / ${pool.length}`;

  // KPI
  const total = VOCAB.length;
  const seen = Object.keys(state.records || {}).length;
  const ok = Object.values(state.records || {}).reduce((a,r)=>a+(r.ok||0),0);
  const ng = Object.values(state.records || {}).reduce((a,r)=>a+(r.ng||0),0);
  const acc = (ok+ng) ? Math.round((ok/(ok+ng))*100) : 0;

  elKpiTotal.textContent = `総数：${total}`;
  elKpiSeen.textContent = `学習：${seen}`;
  elKpiAcc.textContent = `正解率：${acc}%`;

  // Recent
  elRecent.innerHTML = "";
  const recent = (state.recent || []).slice(0,10);
  if (recent.length === 0){
    elRecent.innerHTML = `<div class="small">まだ記録がありません。「正解/不正解」で記録されます。</div>`;
  } else {
    for (const r of recent){
      const div = document.createElement("div");
      div.className = "item";
      const left = document.createElement("div");
      left.className = "left";
      const e = document.createElement("div"); e.className = "e"; e.textContent = r.en;
      const c = document.createElement("div"); c.className = "c"; c.textContent = r.cat;
      left.appendChild(e); left.appendChild(c);

      const right = document.createElement("div");
      right.className = "r";
      right.innerHTML = `${r.result==="OK" ? "<span style='color:var(--ok)'>OK</span>" : "<span style='color:var(--ng)'>NG</span>"}<br><span class="small">${r.at}</span>`;
      div.appendChild(left); div.appendChild(right);

      div.addEventListener("click", ()=>{
        // VOCABのidへジャンプ（ただしフィルタで存在しない場合は、フィルタ解除してから移動）
        const targetId = r.id;
        const inPoolIdx = pool.findIndex(x=>x.id===targetId);
        if (inPoolIdx >= 0){
          idx = inPoolIdx;
          elA.style.display="none"; elQ.style.display="block";
          render();
        } else {
          elOnlyWeak.checked = false; state.onlyWeak = false;
          elCat.value = "すべて"; state.category = "すべて";
          pool = buildPool();
          idx = pool.findIndex(x=>x.id===targetId);
          if (idx<0) idx=0;
          saveState();
          elA.style.display="none"; elQ.style.display="block";
          render();
        }
      });

      elRecent.appendChild(div);
    }
  }

  // view reset
  elA.style.display = "none";
  elQ.style.display = "block";

  // last result
  const rec = state.records?.[item.id];
  if (!rec) elLast.textContent = "直近結果：—";
  else elLast.textContent = `直近結果：OK ${rec.ok||0} / NG ${rec.ng||0}`;
}

function showAnswer(){
  const item = pool[idx];
  elJP.textContent = item.jp;
  elNote.textContent = item.note || "（補足なし）";
  elQ.style.display = "none";
  elA.style.display = "block";
}

function move(delta){
  if (pool.length === 0) return;
  idx = clamp(idx + delta, 0, pool.length-1);
  render();
}

function mark(isOk){
  const item = pool[idx];
  state.records = state.records || {};
  state.records[item.id] = state.records[item.id] || { ok:0, ng:0 };
  if (isOk) state.records[item.id].ok++;
  else state.records[item.id].ng++;

  const now = new Date();
  const at = `${now.getFullYear()}-${pad2(now.getMonth()+1)}-${pad2(now.getDate())} ${pad2(now.getHours())}:${pad2(now.getMinutes())}`;
  state.recent = state.recent || [];
  state.recent.unshift({ id:item.id, en:item.en, cat:item.cat, result: isOk ? "OK" : "NG", at });
  state.recent = state.recent.slice(0,50);

  saveState();

  // 次へ
  elA.style.display="none"; elQ.style.display="block";
  if (idx < pool.length-1) idx++;
  render();
}

function loadState(){
  try {
    const raw = localStorage.getItem(LS_KEY);
    if (!raw) return { category:"すべて", onlyWeak:false, index:0, records:{}, recent:[] };
    return JSON.parse(raw);
  } catch {
    return { category:"すべて", onlyWeak:false, index:0, records:{}, recent:[] };
  }
}
function saveState(){ localStorage.setItem(LS_KEY, JSON.stringify(state)); }
function shuffle(a){ for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } return a; }
function clamp(n,min,max){ return Math.max(min, Math.min(max,n)); }
function pad2(n){ return String(n).padStart(2,"0"); }
</script>
</body>
</html>
