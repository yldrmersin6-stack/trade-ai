<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0b0f19" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <title>6-Ajan BIST/VİOP Karar Paneli</title>
  <style>
    :root {
      --bg: #0b0f19;
      --card: #131a2a;
      --card-2: #1a2338;
      --border: #26324d;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --long: #10b981;
      --long-bg: rgba(16, 185, 129, 0.14);
      --short: #ef4444;
      --short-bg: rgba(239, 68, 68, 0.14);
      --accent: #3b82f6;
      --warn: #f59e0b;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body {
      background: var(--bg);
      color: var(--text);
      height: 100dvh;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      max-width: 480px;
      margin: 0 auto;
    }

    /* Üst Bar */
    header {
      padding: 12px 14px;
      background: var(--card);
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-shrink: 0;
    }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; font-size: 15px; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--long); box-shadow: 0 0 8px var(--long); }
    .header-actions { display: flex; gap: 6px; }
    .icon-btn {
      background: var(--card-2);
      border: 1px solid var(--border);
      color: var(--text);
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }
    .icon-btn:active { opacity: 0.7; }

    /* Hisse Seçici Şerit */
    .ticker-bar {
      display: flex;
      gap: 6px;
      padding: 8px 14px;
      overflow-x: auto;
      background: #0e1422;
      border-bottom: 1px solid var(--border);
      flex-shrink: 0;
      scrollbar-width: none;
    }
    .ticker-bar::-webkit-scrollbar { display: none; }
    .ticker-chip {
      padding: 6px 12px;
      border-radius: 20px;
      font-size: 12px;
      font-weight: 700;
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--muted);
      white-space: nowrap;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 5px;
    }
    .ticker-chip.active { background: var(--accent); color: #fff; border-color: var(--accent); }
    .badge-mini { font-size: 10px; padding: 1px 5px; border-radius: 4px; }
    .b-short { background: var(--short-bg); color: var(--short); }
    .b-long { background: var(--long-bg); color: var(--long); }

    /* Ana Kompakt Alan */
    main {
      flex: 1;
      padding: 12px 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
      overflow-y: auto;
    }

    /* Karar Özeti Kartı */
    .decision-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px;
    }
    .dec-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
    .symbol-title { font-size: 20px; font-weight: 800; letter-spacing: 0.5px; }
    .symbol-sub { font-size: 11px; color: var(--muted); }
    .dir-pill {
      padding: 6px 14px;
      border-radius: 8px;
      font-weight: 800;
      font-size: 13px;
      letter-spacing: 0.5px;
    }
    .dir-short { background: var(--short-bg); color: var(--short); border: 1px solid var(--short); }
    .dir-long { background: var(--long-bg); color: var(--long); border: 1px solid var(--long); }

    /* Fiyat Grid (Giriş - Stop - Hedef) */
    .levels-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
      margin-top: 8px;
    }
    .lvl-box {
    background: var(--card-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px;
      text-align: center;
    }
    .lvl-label { font-size: 10px; color: var(--muted); text-transform: uppercase; margin-bottom: 3px; }
    .lvl-val { font-size: 14px; font-weight: 800; }
    .c-entry { color: #fff; }
    .c-stop { color: var(--short); }
    .c-tp { color: var(--long); }

    .meta-row {
      display: flex;
      justify-content: space-between;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px solid var(--border);
      font-size: 11px;
      color: var(--muted);
    }
    .meta-row strong { color: var(--text); }

    /* 6 Ajan Kompakt Izgara */
    .agents-section-title { font-size: 11px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; }
    .agents-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 7px;
    }
    .agent-item {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      cursor: pointer;
    }
    .agent-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 3px; }
    .agent-name { font-size: 11px; font-weight: 700; color: var(--text); }
    .agent-status { font-size: 10px; font-weight: 700; }
    .st-ok { color: var(--long); }
    .st-sell { color: var(--short); }
    .agent-desc { font-size: 11px; color: var(--muted); line-height: 1.3; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }

    /* Alt Aksiyon Butonları */
    .action-bar {
      padding: 10px 14px 16px;
      background: var(--card);
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 8px;
      flex-shrink: 0;
    }
    .btn {
      border: none;
      border-radius: 10px;
      padding: 12px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
    }
    .btn-copy { background: var(--card-2); color: var(--text); border: 1px solid var(--border); }
    .btn-exec-short { background: var(--short); color: #fff; }
    .btn-exec-long { background: var(--long); color: #052e16; }

    /* Modal (Ayarlar / API Webhook) */
    .modal {
      position: fixed; inset: 0; background: rgba(0,0,0,0.75);
      display: none; align-items: center; justify-content: center; padding: 16px; z-index: 50;
    }
    .modal.open { display: flex; }
    .modal-box {
      background: var(--card); border: 1px solid var(--border); border-radius: 14px;
      padding: 16px; width: 100%; max-width: 400px;
    }
    .modal-box h3 { font-size: 15px; margin-bottom: 10px; }
    .modal-box input {
      width: 100%; padding: 10px; border-radius: 8px; border: 1px solid var(--border);
      background: var(--bg); color: var(--text); font-size: 12px; margin-bottom: 10px;
    }
    .toast {
    position: fixed; top: 60px; left: 50%; transform: translateX(-50%);
      background: #1e293b; color: #fff; border: 1px solid var(--accent);
      padding: 8px 14px; border-radius: 20px; font-size: 12px; font-weight: 600;
      opacity: 0; pointer-events: none; transition: opacity 0.25s; z-index: 60;
    }
    .toast.show { opacity: 1; }
  </style>
</head>
<body>

  <header>
    <div class="brand"><span class="dot"></span> 6-AJAN ALGO PANEL</div>
    <div class="header-actions">
      <button class="icon-btn" onclick="refreshData()">↻ Yenile</button>
      <button class="icon-btn" onclick="toggleModal(true)">⚙ API</button>
    </div>
  </header>

  <div class="ticker-bar" id="tickerBar"></div>

  <main>
    <!-- Ana Karar Kartı -->
    <section class="decision-card">
      <div class="dec-top">
        <div>
          <div class="symbol-title" id="symName">THYAO</div>
          <div class="symbol-sub" id="symMarket">VİOP Pay Vadeli • Güven: %89</div>
        </div>
        <div class="dir-pill dir-short" id="dirPill">SHORT (SAT)</div>
      </div>

      <div class="levels-grid">
        <div class="lvl-box">
          <div class="lvl-label">Giriş Bölgesi</div>
          <div class="lvl-val c-entry" id="valEntry">312,40</div>
        </div>
        <div class="lvl-box">
          <div class="lvl-label">Stop-Loss</div>
          <div class="lvl-val c-stop" id="valStop">317,80</div>
        </div>
        <div class="lvl-box">
          <div class="lvl-label">Take-Profit</div>
          <div class="lvl-val c-tp" id="valTp">300,50</div>
        </div>
      </div>

      <div class="meta-row">
        <span>Ödül/Risk: <strong id="valRR">1 : 2.2</strong></span>
        <span>Önerilen Lot: <strong id="valLot">12 Kontrat</strong></span>
        <span>Risk: <strong>%1.5</strong></span>
      </div>
    </section>

    <!-- 6 Ajan Çıktıları -->
    <div class="agents-section-title">6 Ajan Konsensüs Raporu</div>
    <section class="agents-grid" id="agentsGrid"></section>
  </main>

  <footer class="action-bar">
    <button class="btn btn-copy" onclick="copyPlan()">📋 Kopyala</button>
    <button class="btn btn-exec-short" id="execBtn" onclick="executeOrder()">⚡ VİOP SHORT EMİR VER</button>
  </footer>

  <!-- Webhook Ayar Modalı -->
  <div class="modal" id="apiModal">
    <div class="modal-box">
      <h3>n8n / Aracı Kurum Webhook Ayarı</h3>
      <p style="font-size:11px; color:var(--muted); margin-bottom:8px;">
        n8n otomasyonundan gelen canlı JSON adresini ve emir tetikleme URL'sini aşağıya girin. Boş bırakılırsa demo verisi çalışır.
      </p>
      <input type="url" id="feedUrlInput" placeholder="Veri Kaynağı JSON URL (n8n GET)" />
      <input type="url" id="orderUrlInput" placeholder="Emir Gönderim Webhook URL (n8n POST)" />
      <div style="display:flex; gap:8px; justify-content:flex-end;">
        <button class="icon-btn" onclick="toggleModal(false)">Kapat</button>
        <button class="icon-btn" style="background:var(--accent); border-color:var(--accent);" onclick="saveSettings()">Kaydet</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast">Bildirim</div>

  <script>
    // Örnek 6 Ajan Analiz Verileri (n8n bağlandığında otomatik güncellenir)
    let signals = [
      {
        symbol: "THYAO",
        market: "VİOP Pay Vadeli",
        direction: "SHORT",
        confidence: 89,
        entry: "312,40",
        stop: "317,80",
        tp: "300,50",
        rr: "1 : 2.2",
        lot: "12 Kontrat",
        agents: [
          { name: "1. Makro Rejim", status: "SHORT UYGUN", type: "sell", desc: "BIST 100 50G ortalama altında, endekste net para çıkışı var." },
          { name: "2. Temel & Haber", status: "ZAYIF (8/10)", type: "sell", desc: "Yakıt maliyet artışı ve yolcu doluluk marjında daralma beklentisi." },
          { name: "3. Teknik Yapı", status: "DİRENÇ REDDİ", type: "sell", desc: "4S grafikte RSI (74) negatif uyumsuzluk + 315 TL direnç reddi." },
          { name: "4. Likidite & AKD", status: "DERİN / SATICI", type: "sell", desc: "VİOP açık pozisyon artıyor, ilk 5 kurumda %66 net satıcı." },
          { name: "5. Sentez Kararı", status: "4/4 ONAYLI", type: "sell", desc: "Tüm katmanlar düşüş yönünde hizalandı. Kısa pozisyon aktif." },
          { name: "6. Risk Motoru", status: "R:R 1:2.2 OK", type: "ok", desc: "ATR bazlı stop 317,80. Kasa riski %1.5 ile sınırlandırıldı." }
        ]
      },
      {
        symbol: "AKBNK",
        market: "VİOP Pay Vadeli",
        direction: "LONG",
        confidence: 84,
        entry: "64,15",
        stop: "62,40",
        tp: "68,20",
        rr: "1 : 2.3",
        lot: "45 Kontrat",
        agents: [
          { name: "1. Makro Rejim", status: "BANKACILIK POZİTİF", type: "ok", desc: "XBANK endeksi ana trend desteğinden güçlü tepki verdi." },
          { name: "2. Temel & Haber", status: "GÜÇLÜ (8/10)", type: "ok", desc: "Net faiz marjında toparlanma ve yabancı rapor tavsiyesi." },
          { name: "3. Teknik Yapı", status: "KIRILIM ONAYI", type: "ok", desc: "63,80 düşen kanal hacimli kırıldı, 20G ortalama üzerinde." },
          { name: "4. Likidite & AKD", status: "ALICI AĞIRLIKLI", type: "ok", desc: "BofA ve kurumsal alıcılar ilk 3 sırada %71 paya sahip." },
          { name: "5. Sentez Kararı", status: "4/4 ONAYLI", type: "ok", desc: "Çelişki yok. Yükseliş yönlü (Long) kurulum onaylandı." },
          { name: "6. Risk Motoru", status: "R:R 1:2.3 OK", type: "ok", desc: "Destek altı 62,40 kesin stop. 45 kontrat ile işleme uygun." }
        ]
      },
      {
        symbol: "EREGL",
        market: "VİOP Pay Vadeli",
        direction: "SHORT",
        confidence: 81,
        entry: "51,80",
        stop: "53,10",
        tp: "48,90",
        rr: "1 : 2.2",
        lot: "50 Kontrat",
        agents: [
          { name: "1. Makro Rejim", status: "EMTİA BASKILI", type: "sell", desc: "Küresel HRC çelik fiyatları zayıf, sanayi endeksi satıcılı." },
          { name: "2. Temel & Haber", status: "ZAYIF (7/10)", type: "sell", desc: "İthalat baskısı ve düşük FAVÖK marjı beklentisi sürüyor." },
          { name: "3. Teknik Yapı", status: "DESTEK KIRILIMI", type: "sell", desc: "52,00 yatay desteği hacimli kırıldı, pullback satış fırsatı." },
          { name: "4. Likidite & AKD", status: "VİOP DERİN", type: "sell", desc: "Yeterli derinlik mevcut, takasta ilk 5 kurum net satıcı." },
          { name: "5. Sentez Kararı", status: "4/4 ONAYLI", type: "sell", desc: "Kırılım sonrası satış baskısı teyit edildi." },
          { name: "6. Risk Motoru", status: "R:R 1:2.2 OK", type: "ok", desc: "53,10 üzeri kapanışta stop. Hedef 48,90 ana destek." }
        ]
      }
    ];

    let activeIndex = 0;

    function renderTickers() {
      const bar = document.getElementById("tickerBar");
      bar.innerHTML = signals.map((s, idx) => `
        <div class="ticker-chip ${idx === activeIndex ? 'active' : ''}" onclick="selectSymbol(${idx})">
          ${s.symbol}
          <span class="badge-mini ${s.direction === 'SHORT' ? 'b-short' : 'b-long'}">${s.direction}</span>
        </div>
      `).join("");
    }

    function renderMain() {
      const s = signals[activeIndex];
      const isShort = s.direction === "SHORT";

      document.getElementById("symName").textContent = s.symbol;
      document.getElementById("symMarket").textContent = `${s.market} • Güven: %${s.confidence}`;

      const pill = document.getElementById("dirPill");
      pill.textContent = isShort ? "SHORT (SAT)" : "LONG (AL)";
      pill.className = `dir-pill ${isShort ? 'dir-short' : 'dir-long'}`;

      document.getElementById("valEntry").textContent = s.entry;
      document.getElementById("valStop").textContent = s.stop;
      document.getElementById("valTp").textContent = s.tp;
      document.getElementById("valRR").textContent = s.rr;
      document.getElementById("valLot").textContent = s.lot;

      const grid = document.getElementById("agentsGrid");
      grid.innerHTML = s.agents.map(a => `
        <div class="agent-item" onclick="showToast('${a.name}: ${a.desc}')">
          <div class="agent-head">
            <span class="agent-name">${a.name}</span>
            <span class="agent-status ${a.type === 'sell' ? 'st-sell' : 'st-ok'}">${a.status}</span>
          </div>
          <div class="agent-desc">${a.desc}</div>
        </div>
      `).join("");

      const execBtn = document.getElementById("execBtn");
      execBtn.textContent = `⚡ VİOP ${s.direction} EMİR VER`;
      execBtn.className = `btn ${isShort ? 'btn-exec-short' : 'btn-exec-long'}`;
    }

    function selectSymbol(idx) {
      activeIndex = idx;
      renderTickers();
      renderMain();
    }

    function copyPlan() {
      const s = signals[activeIndex];
      const text = `${s.symbol} | ${s.direction} | Giriş: ${s.entry} | Stop: ${s.stop} | Hedef: ${s.tp} | Lot: ${s.lot}`;
      navigator.clipboard.writeText(text);
      showToast("İşlem planı panoya kopyalandı!");
    }

    async function executeOrder() {
      const s = signals[activeIndex];
      const orderUrl = localStorage.getItem("algo_order_url");

      if (!orderUrl) {
        showToast(`Simülasyon: ${s.symbol} ${s.direction} emri hazır! (Canlı için ⚙ API bağlayın)`);
        return;
      }

      try {
        showToast("Emir aracı kurum köprüsüne iletiliyor...");
        const res = await fetch(orderUrl, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(s)
        });
        if (res.ok) showToast(`✅ ${s.symbol} ${s.direction} emri iletildi!`);
        else showToast("❌ Emir iletim hatası!");
      } catch (e) {
        showToast("❌ Bağlantı hatası! Webhook adresini kontrol edin.");
      }
    }

    async function refreshData() {
      const feedUrl = localStorage.getItem("algo_feed_url");
      if (!feedUrl) {
        showToast("Ajan verileri güncellendi (Demo Modu)");
        return;
      }
      try {
      const res = await fetch(feedUrl);
        const data = await res.json();
        if (Array.isArray(data) && data.length > 0) {
          signals = data;
          activeIndex = 0;
          renderTickers();
          renderMain();
          showToast("✅ Canlı 6-Ajan analizi yüklendi!");
        }
      } catch (e) {
        showToast("❌ Veri çekilemedi!");
      }
    }

    function toggleModal(open) {
      const m = document.getElementById("apiModal");
      if (open) {
        document.getElementById("feedUrlInput").value = localStorage.getItem("algo_feed_url") || "";
        document.getElementById("orderUrlInput").value = localStorage.getItem("algo_order_url") || "";
        m.classList.add("open");
      } else {
        m.classList.remove("open");
      }
    }

    function saveSettings() {
      localStorage.setItem("algo_feed_url", document.getElementById("feedUrlInput").value.trim());
      localStorage.setItem("algo_order_url", document.getElementById("orderUrlInput").value.trim());
      toggleModal(false);
      showToast("API adresleri kaydedildi!");
      refreshData();
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      t.textContent = msg;
      t.classList.add("show");
      setTimeout(() => t.classList.remove("show"), 2600);
    }

    // Başlat
    renderTickers();
    renderMain();
  </script>
</body>
</html>
