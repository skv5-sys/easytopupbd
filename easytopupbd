<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>Easy Top-Up BD</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&family=Noto+Sans+Bengali:wght@400;500;600;700;800&family=Outfit:wght@500;600;700;800;900&family=Playfair+Display:wght@800;900&display=swap" rel="stylesheet" />
<style>
  :root {
    --purple: #6227D2; --purple-light: #7C3AED; --purple-dark: #4C1D95; --purple-soft: #EDE9FE;
    --red: #E53935; --green: #16A34A; --navy: #0F2847;
    --bg: #F3F5FA; --card: #FFFFFF; --border: #E5E7EB;
    --text: #111827; --muted: #6B7280;
    --done-bg: #DCFCE7; --done-fg: #15803D;
    --pend-bg: #FEF3C7; --pend-fg: #B45309;
    --canc-bg: #FEE2E2; --canc-fg: #B91C1C;
    --co-bg: #F1F6FC; --co-blue: #1565C0; --co-soft-blue: #E7F0FD;
  }
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  button, input, textarea, select { font-family: 'Hind Siliguri', 'Noto Sans Bengali', 'Outfit', system-ui, sans-serif; }
  html, body {
    margin: 0; padding: 0; background: var(--bg); color: var(--text);
    font-family: 'Hind Siliguri', 'Noto Sans Bengali', 'Outfit', system-ui, -apple-system, sans-serif;
    -webkit-font-smoothing: antialiased; min-height: 100vh;
  }
  body {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='56' height='97' viewBox='0 0 56 97'%3E%3Cpath d='M28 0l28 16v32L28 64 0 48V16L28 0zm0 32l28 16v32L28 96 0 80V48l28-16z' fill='none' stroke='%23E3E7F2' stroke-width='1.1' opacity='0.6'/%3E%3C/svg%3E");
    background-size: 56px 97px;
  }
  .hidden { display: none !important; }
  .app-header {
    position: sticky; top: 0; z-index: 40; height: 60px;
    background: rgba(255,255,255,0.97); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 12px; max-width: 600px; margin: 0 auto;
  }
  .hdr-left { display: flex; align-items: center; gap: 8px; min-width: 0; cursor: pointer; }
  .brand-logo {
    width: 36px; height: 36px; border-radius: 10px; overflow: hidden; flex-shrink: 0;
    background: linear-gradient(135deg, var(--purple-light), var(--purple));
    display: grid; place-items: center;
  }
  .brand-logo img { width: 100%; height: 100%; object-fit: cover; }
  .brand-name { font-size: 18px; font-weight: 800; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .brand-part-a { color: var(--red); } .brand-part-b { color: var(--green); }
  .btn-signin-pill {
    background: var(--purple); color: #fff; border: none; border-radius: 20px;
    padding: 9px 16px; font-weight: 700; font-size: 13px; cursor: pointer; white-space: nowrap;
  }
  .wallet-pill {
    display: flex; align-items: center; gap: 6px; padding: 3px 3px 3px 10px;
    background: var(--purple-soft); border: 1.5px solid rgba(98,39,210,0.45);
    border-radius: 22px; cursor: pointer;
  }
  .wallet-pill-amt { font-weight: 800; font-size: 13.5px; color: #3B1080; white-space: nowrap; }
  .wallet-avatar {
    width: 30px; height: 30px; border-radius: 50%; background: var(--purple);
    color: #fff; font-weight: 800; font-size: 12px; display: grid; place-items: center; overflow: hidden;
  }
  .wallet-avatar img { width: 100%; height: 100%; object-fit: cover; }
  .app-main {
    max-width: 560px; margin: 0 auto; padding: 12px 12px calc(128px + env(safe-area-inset-bottom));
    display: flex; flex-direction: column; gap: 14px;
  }
  .notice-bar {
    background: rgba(255,255,255,0.95); border: 1px solid rgba(98,39,210,0.18);
    border-radius: 12px; padding: 10px 12px;
    display: flex; align-items: center; gap: 8px; font-size: 13px; font-weight: 600;
  }
  .notice-bar svg { flex-shrink: 0; color: var(--purple); }
  .notice-bar-text { color: var(--text); line-height: 1.55; }
  .banner-wrap {
    position: relative; border-radius: 16px; overflow: hidden;
    background: linear-gradient(135deg, #2E1065, #5B21B6, #7C3AED);
    aspect-ratio: 16 / 8.2; box-shadow: 0 6px 18px rgba(76,29,149,0.16);
  }
  .banner-slide { width: 100%; height: 100%; object-fit: cover; display: block; }
  .banner-fallback {
    height: 100%; padding: 18px; color: #fff; display: flex; flex-direction: column;
    justify-content: center; gap: 5px;
  }
  .banner-dots { position: absolute; bottom: 8px; left: 50%; transform: translateX(-50%); display: flex; gap: 6px; }
  .banner-dot { width: 7px; height: 7px; border-radius: 4px; background: rgba(255,255,255,0.5); border: none; padding: 0; cursor: pointer; }
  .banner-dot.active { width: 18px; background: #fff; }
  .section-heading {
    font-family: 'Playfair Display', serif; font-weight: 900; font-size: 21px;
    color: var(--navy); text-align: center; text-transform: uppercase; letter-spacing: 0.6px; margin: 6px 0 2px;
  }
  .special-row { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .special-card {
    background: #fff; border-radius: 16px; padding: 10px 10px 12px; border: 1px solid #EDF0F6;
    box-shadow: 0 3px 12px rgba(15,23,42,0.06); text-align: center; cursor: pointer;
  }
  .special-art {
    width: 100%; aspect-ratio: 1; border-radius: 12px; overflow: hidden;
    background: #F4F2FB; display: grid; place-items: center; margin-bottom: 8px;
  }
  .special-art img { width: 100%; height: 100%; object-fit: cover; }
  .special-title { font-size: 13.5px; font-weight: 800; color: var(--text); }
  .tutorial-card {
    background: #fff; border-radius: 14px; border: 1px solid rgba(220,38,38,0.22);
    box-shadow: 0 2px 8px rgba(15,23,42,0.05); padding: 10px 12px;
    display: flex; align-items: center; gap: 10px; text-decoration: none; color: inherit;
  }
  .yt-badge { width: 40px; height: 28px; border-radius: 8px; background: #DC2626; display: grid; place-items: center; flex-shrink: 0; color: #fff; }
  .tut-pill { background: rgba(220,38,38,0.12); color: #DC2626; font-size: 11.5px; font-weight: 800; padding: 7px 11px; border-radius: 20px; white-space: nowrap; flex-shrink: 0; }
  .cat-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 10px; }
  .cat-card {
    background: #fff; border-radius: 14px; padding: 6px 6px 9px; border: 1px solid #EDF0F6;
    box-shadow: 0 2px 10px rgba(15,23,42,0.06); text-align: center; cursor: pointer;
  }
  .cat-art {
    width: 100%; aspect-ratio: 1; border-radius: 10px; overflow: hidden;
    background: linear-gradient(135deg, #EDE9FE, #D8B4FE); display: grid; place-items: center; margin-bottom: 6px;
  }
  .cat-art img { width: 100%; height: 100%; object-fit: cover; }
  .cat-art-fallback { font-size: 12px; font-weight: 900; color: #fff; text-shadow: 0 1px 4px rgba(0,0,0,0.45); padding: 4px; }
  .cat-title { font-size: 11.5px; font-weight: 800; color: var(--text); line-height: 1.25; }
  .tab-card { background: #fff; border-radius: 16px; border: 1px solid #EDF0F6; box-shadow: 0 2px 10px rgba(15,23,42,0.05); padding: 14px; }
  .orders-panel-header {
    background: linear-gradient(90deg, #4C1D95, #6227D2); color: #fff;
    padding: 11px 14px; border-radius: 12px 12px 0 0; display: flex; align-items: center; justify-content: space-between;
  }
  .live-order-row {
    background: #fff; padding: 10px 12px; border-bottom: 1px solid #F1F5F9;
    display: flex; align-items: center; gap: 10px;
  }
  .live-order-row:last-child { border-bottom: none; border-radius: 0 0 12px 12px; }
  .avatar-dot { width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; color: #fff; font-weight: 800; font-size: 13px; flex-shrink: 0; }
  .badge { padding: 3px 9px; border-radius: 12px; font-size: 10.5px; font-weight: 800; white-space: nowrap; }
  .badge-done { background: var(--done-bg); color: var(--done-fg); }
  .badge-pending { background: var(--pend-bg); color: var(--pend-fg); }
  .badge-cancelled { background: var(--canc-bg); color: var(--canc-fg); }
  .footer-card { background: #fff; border-radius: 16px; border: 1px solid #E9EBF2; padding: 14px; display: flex; flex-direction: column; gap: 12px; }
  .footer-links-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px; }
  .footer-link-card {
    display: flex; align-items: center; gap: 8px; padding: 9px;
    border: 1px solid #E5E7EB; border-radius: 10px; text-decoration: none; color: inherit; background: #FAFBFD;
  }
  .footer-link-logo { width: 30px; height: 30px; border-radius: 8px; overflow: hidden; background: var(--purple-soft); display: grid; place-items: center; flex-shrink: 0; font-weight: 800; font-size: 12px; color: var(--purple); }
  .footer-link-logo img { width: 100%; height: 100%; object-fit: cover; }
  .footer-text-links { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; }
  .footer-text-links a { font-size: 12px; color: var(--purple); text-decoration: none; font-weight: 700; }
  .bottom-nav-wrap { position: fixed; bottom: 0; left: 0; right: 0; z-index: 45; pointer-events: none; }
  .bottom-nav {
    pointer-events: auto; position: relative; max-width: 600px; margin: 0 auto;
    height: 66px; background: #fff; border-top: 1px solid var(--border);
    box-shadow: 0 -4px 18px rgba(15,23,42,0.08);
    display: grid; grid-template-columns: repeat(5, 1fr); align-items: center;
    padding: 0 4px env(safe-area-inset-bottom);
  }
  .nav-btn {
    border: none; background: transparent; cursor: pointer;
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
    color: var(--muted); font-size: 10px; font-weight: 600; padding: 6px 2px; min-height: 48px;
  }
  .nav-btn.active { color: var(--purple); font-weight: 700; }
  .nav-center-slot { display: flex; flex-direction: column; align-items: center; justify-content: flex-end; height: 100%; padding-bottom: 6px; cursor: pointer; }
  .nav-center-label { font-size: 10.5px; font-weight: 700; color: var(--text); white-space: nowrap; line-height: 1.1; }
  .fab-add-money {
    position: absolute; top: -28px; left: 50%; transform: translateX(-50%);
    width: 54px; height: 54px; border-radius: 50%; border: 3px solid #fff;
    background: linear-gradient(135deg, var(--purple-light), var(--purple));
    color: #fff; box-shadow: 0 6px 16px rgba(98,39,210,0.42);
    display: grid; place-items: center; cursor: pointer;
  }
  .support-fab-wrap {
    position: fixed; right: 16px; bottom: 84px; z-index: 46;
    display: flex; flex-direction: column; align-items: flex-end; gap: 10px;
  }
  .support-menu { display: flex; flex-direction: column; align-items: flex-end; gap: 9px; }
  .support-item { display: flex; align-items: center; gap: 8px; text-decoration: none; }
  .support-label {
    background: #fff; padding: 5px 11px; border-radius: 16px;
    box-shadow: 0 3px 10px rgba(15,23,42,0.14); font-size: 12px; font-weight: 800;
  }
  .support-circle {
    width: 46px; height: 46px; border-radius: 50%; color: #fff;
    display: grid; place-items: center; box-shadow: 0 4px 12px rgba(15,23,42,0.22);
  }
  .support-main-btn {
    width: 56px; height: 56px; border-radius: 50%; border: none;
    background: var(--purple); color: #fff; display: grid; place-items: center;
    box-shadow: 0 6px 18px rgba(98,39,210,0.42); cursor: pointer;
  }
  .tx-row { display: flex; align-items: center; gap: 12px; }
  .tx-icon { width: 40px; height: 40px; border-radius: 12px; display: grid; place-items: center; flex-shrink: 0; font-weight: 900; font-size: 17px; }
  .tx-icon.credit { background: var(--done-bg); color: var(--done-fg); }
  .tx-icon.debit { background: var(--canc-bg); color: var(--canc-fg); }
  .tx-amt-credit { color: var(--green); font-weight: 800; font-size: 15.5px; }
  .tx-amt-debit { color: var(--canc-fg); font-weight: 800; font-size: 15.5px; }
  .overlay {
    position: fixed; inset: 0; z-index: 80; background: rgba(15,23,42,0.56);
    display: flex; align-items: flex-end; justify-content: center;
  }
  .overlay.center { align-items: center; padding: 18px; }
  .overlay.checkout-bg { background: var(--co-bg); align-items: center; padding: 12px 14px; }
  .sheet {
    width: 100%; max-width: 560px; max-height: 92vh; overflow-y: auto;
    background: #F3F4F8; border-radius: 24px 24px 0 0;
    padding: 16px 16px calc(26px + env(safe-area-inset-bottom));
    display: flex; flex-direction: column; gap: 14px;
  }
  .sheet > * { flex-shrink: 0; }
  .sheet.white { background: #fff; }
  .popup-card { width: 100%; max-width: 440px; max-height: 90vh; overflow-y: auto; background: #fff; border-radius: 20px; box-shadow: 0 12px 32px rgba(15,23,42,0.14); }
  .popup-notice-img { width: 100%; max-height: 240px; object-fit: cover; display: block; }
  .step-card { background: #fff; border-radius: 18px; border: 1px solid #E9EBF2; padding: 14px; display: flex; flex-direction: column; gap: 11px; }
  .step-head { display: flex; align-items: center; gap: 10px; }
  .step-num { width: 28px; height: 28px; border-radius: 50%; background: var(--purple); color: #fff; font-weight: 800; font-size: 14px; display: grid; place-items: center; flex-shrink: 0; }
  .step-title { font-weight: 800; font-size: 16px; color: var(--text); }
  .pkg-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 9px; }
  .pkg-item {
    border: 1px solid #E5E7EB; background: #fff; border-radius: 10px; padding: 10px;
    display: flex; align-items: center; gap: 8px; cursor: pointer; min-height: 50px; text-align: left;
  }
  .pkg-item.selected { border: 1.8px solid var(--purple); background: var(--purple-soft); }
  .pkg-item.stockout { background: #FFF5F5; border-color: rgba(185,28,28,0.35); opacity: 0.85; }
  .pkg-dot { width: 14px; height: 14px; border-radius: 50%; display: grid; place-items: center; flex-shrink: 0; }
  .pkg-dot::after { content: ''; width: 8px; height: 8px; border-radius: 50%; background: #D1D5DB; }
  .pkg-item.selected .pkg-dot { background: rgba(98,39,210,0.16); }
  .pkg-item.selected .pkg-dot::after { background: var(--purple); }
  .pkg-item.stockout .pkg-dot { background: var(--canc-bg); }
  .pkg-item.stockout .pkg-dot::after { background: rgba(185,28,28,0.55); }
  .stock-badge { display: inline-block; font-size: 9px; font-weight: 800; color: var(--canc-fg); background: var(--canc-bg); padding: 1px 5px; border-radius: 4px; margin-top: 2px; }
  .wallet-pay-card {
    position: relative; border-radius: 14px; border: 1.8px solid var(--purple);
    background: #fff; overflow: hidden; box-shadow: 0 3px 10px rgba(98,39,210,0.12);
  }
  .wallet-corner-ribbon { position: absolute; top: 0; left: 0; width: 38px; height: 38px; background: var(--purple); clip-path: polygon(0 0, 100% 0, 0 100%); }
  .wallet-corner-check { position: absolute; top: 4px; left: 5px; color: #fff; font-size: 12px; font-weight: 900; line-height: 1; }
  .wallet-pay-body { padding: 18px 16px 14px 22px; display: flex; align-items: center; justify-content: center; gap: 12px; }
  .wallet-pay-logo { width: 50px; height: 50px; border-radius: 12px; overflow: hidden; background: linear-gradient(135deg, var(--purple-light), var(--purple)); display: grid; place-items: center; flex-shrink: 0; }
  .wallet-pay-logo img { width: 100%; height: 100%; object-fit: cover; }
  .wallet-pay-strip { background: #F1F5F9; padding: 10px 14px; display: flex; align-items: center; justify-content: space-between; font-size: 13.5px; font-weight: 800; }
  .balance-bar { background: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 12px; padding: 10px 12px; display: flex; align-items: center; justify-content: space-between; }
  .input-wrap { display: flex; align-items: center; border: 1.2px solid #D6DAE4; border-radius: 10px; background: #fff; padding: 2px 6px 2px 12px; }
  .input-wrap:focus-within { border-color: var(--purple); }
  .input-wrap input { flex: 1; border: none; outline: none; background: transparent; padding: 11px 0; font-size: 15px; color: var(--text); min-width: 0; }
  .paste-pill {
    border: none; border-radius: 8px; padding: 7px 11px; font-size: 12.5px; font-weight: 700; cursor: pointer;
    display: inline-flex; align-items: center; gap: 4px; background: var(--purple-soft); color: var(--purple); white-space: nowrap;
  }
  .uid-status { border-radius: 11px; padding: 9px 12px; font-size: 13px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
  .uid-status.checking { background: #EEF2FF; color: #4338CA; border: 1px solid #C7D2FE; }
  .uid-status.ok { background: #DCFCE7; color: #166534; border: 1px solid #86EFAC; }
  .uid-status.err { background: #FEF3C7; color: #92400E; border: 1px solid #FCD34D; }
  .uid-spinner { width: 15px; height: 15px; border: 2.2px solid #C7D2FE; border-top-color: #4338CA; border-radius: 50%; animation: spin 0.7s linear infinite; flex-shrink: 0; }
  @keyframes spin { to { transform: rotate(360deg); } }
  .btn-primary {
    flex-shrink: 0; border: none; border-radius: 14px; min-height: 54px; height: 54px; width: 100%;
    padding: 0 18px; font-size: 16px; font-weight: 800; letter-spacing: 0.1px;
    background: var(--purple); color: #fff; cursor: pointer;
    box-shadow: 0 6px 16px rgba(98,39,210,0.28);
    display: flex; align-items: center; justify-content: center; gap: 8px;
  }
  .btn-primary:active { transform: scale(0.985); }
  .btn-primary:disabled { opacity: 0.55; cursor: not-allowed; box-shadow: none; }
  .btn-blue { background: var(--co-blue); box-shadow: 0 6px 16px rgba(21,101,192,0.26); }
  .btn-soft-blue { background: #E7EFFA; color: var(--co-blue); box-shadow: none; }
  .btn-amber { background: linear-gradient(135deg, #D97706, #B45309); box-shadow: 0 6px 16px rgba(180,83,9,0.28); }
  .quick-chips { display: flex; flex-wrap: wrap; gap: 8px; }
  .chip { border: 1px solid #E2E8F0; background: #F3F4F6; color: var(--text); border-radius: 10px; padding: 7px 13px; font-weight: 700; font-size: 13px; cursor: pointer; }
  .chip.active { background: var(--purple); border-color: var(--purple); color: #fff; }
  .co-shell { width: 100%; max-width: 440px; display: flex; flex-direction: column; align-items: center; }
  .co-card { width: 100%; max-height: 85vh; overflow-y: auto; background: #fff; border-radius: 18px; padding: 16px; box-shadow: 0 6px 20px rgba(15,23,42,0.09); }
  .co-toolbar { display: flex; align-items: center; justify-content: space-between; background: #FAFCFF; border: 1px solid #EBF0F6; border-radius: 14px; padding: 5px 7px; }
  .co-icon-btn { width: 38px; height: 38px; border-radius: 50%; border: none; background: var(--co-soft-blue); color: #1E6BD6; display: grid; place-items: center; cursor: pointer; font-weight: 800; font-size: 16px; }
  .co-banner { background: var(--co-blue); color: #fff; border-radius: 10px; padding: 12px; text-align: center; font-weight: 700; font-size: 15px; display: flex; align-items: center; justify-content: center; gap: 8px; }
  .gw-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
  .gw-tile { border-radius: 12px; border: 1px solid #E5EAF2; background: #fff; overflow: hidden; box-shadow: 0 4px 12px rgba(15,23,42,0.08); cursor: pointer; padding: 0; text-align: center; }
  .gw-tile.odd-last { grid-column: 1 / -1; width: 48%; margin: 0 auto; }
  .gw-accent { height: 3px; width: 100%; }
  .gw-logo-area { padding: 16px 8px; display: flex; align-items: center; justify-content: center; min-height: 70px; }
  .gw-strip { background: #F5F7FB; padding: 9px 6px; font-size: 12.5px; font-weight: 700; color: #1E293B; }
  .inst-card { border-radius: 14px; color: #fff; padding: 6px 14px; }
  .inst-row { display: flex; align-items: center; gap: 10px; padding: 11px 0; border-bottom: 1px solid rgba(255,255,255,0.22); font-size: 13.5px; font-weight: 600; }
  .inst-row:last-child { border-bottom: none; }
  .inst-dot { width: 7px; height: 7px; border-radius: 50%; background: #fff; flex-shrink: 0; }
  .inst-copy-btn { background: #fff; border: none; border-radius: 8px; width: 36px; height: 36px; display: grid; place-items: center; cursor: pointer; flex-shrink: 0; font-weight: 900; font-size: 15px; }
  .icon-close { width: 38px; height: 38px; border-radius: 50%; border: none; background: #F1F5F9; color: var(--text); font-size: 18px; cursor: pointer; display: grid; place-items: center; }
  .toast {
    position: fixed; left: 50%; top: 18px; transform: translateX(-50%); z-index: 200;
    background: #111827; color: #fff; padding: 11px 18px; border-radius: 12px;
    font-size: 13.5px; font-weight: 700; max-width: 92vw; text-align: center;
    box-shadow: 0 8px 24px rgba(0,0,0,0.28); pointer-events: none;
  }
  .warn-box { background: var(--pend-bg); border: 1px solid rgba(180,83,9,0.38); border-radius: 12px; padding: 12px; color: #78350F; font-size: 12.5px; display: flex; flex-direction: column; gap: 8px; }
  .success-pop {
    width: 100%; max-width: 390px; background: #fff; border-radius: 24px;
    padding: 24px 20px 20px; text-align: center; box-shadow: 0 20px 50px rgba(15,23,42,0.25);
    animation: popIn 0.28s cubic-bezier(0.22,1.35,0.36,1) both;
  }
  @keyframes popIn { from { opacity: 0; transform: scale(0.84) translateY(14px); } to { opacity: 1; transform: scale(1) translateY(0); } }
  .success-circle {
    width: 72px; height: 72px; border-radius: 50%; margin: 0 auto 12px;
    background: #DCFCE7; display: grid; place-items: center; border: 4px solid #BBF7D0;
    animation: checkBounce 0.48s cubic-bezier(0.22,1.5,0.36,1) 0.08s both;
  }
  @keyframes checkBounce { from { transform: scale(0.35); opacity: 0; } to { transform: scale(1); opacity: 1; } }
  .success-summary { background: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 14px; padding: 12px 14px; margin: 14px 0 16px; text-align: left; display: flex; flex-direction: column; gap: 8px; }
  .success-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; font-size: 13px; }
  .success-row span { color: var(--muted); font-weight: 600; }
  .success-row strong { color: var(--text); font-weight: 800; text-align: right; word-break: break-word; }
  .btn-outline-soft { width: 100%; height: 46px; border-radius: 12px; border: 1.5px solid var(--border); background: #fff; color: var(--text); font-size: 14.5px; font-weight: 700; cursor: pointer; margin-top: 8px; }
  .empty-box { text-align: center; padding: 28px 18px; color: var(--muted); display: flex; flex-direction: column; align-items: center; }
  .empty-box .btn-primary { margin: 4px auto 0; }
</style>
</head>
<body>
<header class="app-header">
  <div class="hdr-left" onclick="switchTab('HOME')">
    <div class="brand-logo" id="hdrLogo"></div>
    <div class="brand-name" id="hdrName"><span class="brand-part-a">Easy Top-Up </span><span class="brand-part-b">BD</span></div>
  </div>
  <div id="hdrRight"></div>
</header>
<main class="app-main" id="appMain"></main>
<div class="support-fab-wrap hidden" id="supportFabWrap">
  <div class="support-menu hidden" id="supportMenu"></div>
  <button class="support-main-btn" id="supportMainBtn" onclick="toggleSupportMenu()" aria-label="Support"></button>
</div>
<div class="bottom-nav-wrap">
  <nav class="bottom-nav">
    <button class="nav-btn active" id="nav-HOME" onclick="switchTab('HOME')">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor"><path d="M12 3l9 8h-3v9h-5v-6h-2v6H6v-9H3l9-8z"/></svg><span>Home</span>
    </button>
    <button class="nav-btn" id="nav-ORDERS" onclick="switchTab('ORDERS')">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 7h12l1 13H5L6 7z"/><path d="M9 7a3 3 0 016 0"/></svg><span>Order History</span>
    </button>
    <div class="nav-center-slot" onclick="openAddMoney()">
      <div class="fab-add-money"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.8" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg></div>
      <span class="nav-center-label">Add Money</span>
    </div>
    <button class="nav-btn" id="nav-TRANSACTIONS" onclick="switchTab('TRANSACTIONS')">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M5 3h14v18l-2.5-1.8L14 21l-2-1.8L10 21l-2.5-1.8L5 21V3z"/><path d="M9 8h6M9 12h6M9 16h4"/></svg><span>Transactions</span>
    </button>
    <button class="nav-btn" id="nav-CODES" onclick="switchTab('CODES')">
      <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="6" width="18" height="12" rx="2"/><path d="M9 6v12"/></svg><span>Codes</span>
    </button>
  </nav>
</div>
<div id="modalRoot"></div>
<div id="toastRoot"></div>
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import {
  getFirestore, collection, doc, onSnapshot, getDoc, getDocs, setDoc, query, where, runTransaction
} from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyCVK2urz6EDugGfjRER0a8FlFKsGbhicHs",
  authDomain: "diamond-top-eefa3.firebaseapp.com",
  projectId: "diamond-top-eefa3",
  storageBucket: "diamond-top-eefa3.firebasestorage.app",
  messagingSenderId: "544360385481",
  appId: "1:544360385481:android:63f6423838dcba8b4f7618"
};
const db = getFirestore(initializeApp(firebaseConfig));

const state = window.state = {
  tab: "HOME", categories: [], packages: [], gateways: [], orders: [], transactions: [],
  banners: [], footerLinks: [], settings: null, user: null,
  userDocId: localStorage.getItem("etubd_user_doc_id") || "",
  bannerIdx: 0, supportOpen: false,
  startupShown: sessionStorage.getItem("etubd_startup_shown") === "1",
  authMode: "SIGNIN", checkoutCat: null, checkoutPkg: null, checkoutUid: "",
  uidCheckStatus: "idle", uidVerifiedName: "", uidVerifiedMeta: "", uidCheckError: "", uidManualName: "",
  addStep: null, addAmount: "", addGwCode: "", addTrx: "", addLangBn: true, addInfoMsg: ""
};

const esc = (s) => String(s ?? "").replace(/[&<>"']/g, (c) => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c]));
const toEnDigits = (s) => String(s ?? "").replace(/[০-৯]/g, (d) => "০১২৩৪৫৬৭৮৯".indexOf(d));
const safeUrl = (r) => { const t = String(r || "").trim(); if (!t) return ""; return /^(https?:\/\/|tel:)/i.test(t) ? t : "https://" + t; };
const buildWaUrl = (r) => { const t = String(r || "").trim(); if (/^https?:\/\//i.test(t)) return t; if (/^wa\.me\//i.test(t)) return "https://" + t; const d = t.replace(/\D/g, ""); return d ? `https://wa.me/${d.startsWith("0") ? "88" + d : d}` : ""; };
const buildTgUrl = (r) => { const t = String(r || "").trim(); if (/^https?:\/\//i.test(t)) return t; if (/^t\.me\//i.test(t)) return "https://" + t; return t ? `https://t.me/${t.replace(/^@/, "")}` : ""; };
const sanitizeKey = (r) => String(r || "").trim().toLowerCase().replace(/[^a-z0-9]/g, "_");
const fmtMoney = (n) => { const v = Number(n || 0); return v % 1 === 0 ? String(v.toFixed(0)) : v.toFixed(2); };
const fmtBdt2 = (n) => Number(n || 0).toFixed(2);
const fmtDateTime = (ts) => { try { return new Date(Number(ts || Date.now())).toLocaleString("en-GB", { day:"2-digit", month:"short", year:"numeric", hour:"2-digit", minute:"2-digit" }); } catch { return ""; } };
const relTime = (ts) => { const d = Math.max(0, Math.floor((Date.now() - Number(ts || 0)) / 1000)); if (d < 60) return "এইমাত্র"; if (d < 3600) return `${Math.floor(d/60)} মি. আগে`; if (d < 86400) return `${Math.floor(d/3600)} ঘ. আগে`; return `${Math.floor(d/86400)} দিন আগে`; };
const imgSrc = (b64) => {
  const s = String(b64 || "").trim(); if (!s) return "";
  if (/^(data:|https?:\/\/)/i.test(s)) return s;
  const c = s.replace(/\s+/g, "");
  let m = "image/jpeg";
  if (c.startsWith("iVBOR")) m = "image/png"; else if (c.startsWith("UklGR")) m = "image/webp"; else if (c.startsWith("R0lGOD")) m = "image/gif";
  return `data:${m};base64,${c}`;
};
function pkgSortRank(p) {
  const n = toEnDigits(String(p?.name || "").toLowerCase()), pr = Number(p?.priceBdt || 0);
  if (n.includes("level") || n.includes("লেভেল")) {
    if (n.includes("full") || n.includes("ফুল")) return [2, 999999, pr];
    const lm = n.match(/(?:level|lv|lvl|লেভেল)[^0-9]*(\d+)/i) || n.match(/(\d+)/);
    return [1, lm ? Number(lm[1]) : 99999, pr];
  }
  const m = n.match(/(\d+(?:\.\d+)?)/);
  return m ? [0, Number(m[1]), pr] : [1, pr, Number(p?.sortOrder || 0)];
}
const sortPackages = (arr) => [...arr].sort((a, b) => {
  const ra = pkgSortRank(a), rb = pkgSortRank(b);
  for (let i = 0; i < 3; i++) if (ra[i] !== rb[i]) return ra[i] - rb[i];
  return Number(a.sortOrder || 0) - Number(b.sortOrder || 0);
});
const gwColor = (c) => ({ bkash:"#E2136E", nagad:"#F26522", rocket:"#8C3494", upay:"#0072BC" }[String(c||"").toLowerCase()] || "#6227D2");
const gwBnName = (c, fb) => ({ bkash:"বিকাশ", nagad:"নগদ", rocket:"রকেট", upay:"উপায়" }[String(c||"").toLowerCase()] || fb);
const gwActionLabel = (t) => { const s = String(t||"").toLowerCase(); return s.includes("merchant") ? "Make Payment" : s.includes("agent") ? "Cash Out" : "Send Money"; };
const gwLogoMarkup = (code, name) => {
  const c = String(code || "").toLowerCase();
  if (c === "bkash") return `<svg viewBox="0 0 150 48" height="40"><text x="6" y="34" fill="#E2136E" font-family="Outfit,sans-serif" font-weight="800" font-size="28">bKash</text><path d="M100 10l18 8-8 14-10-22z" fill="#E2136E"/><path d="M118 18l16-4-12 18-4-14z" fill="#C2185B"/><path d="M100 10l12 28 8-20-20-8z" fill="#FF4081" opacity=".85"/></svg>`;
  if (c === "nagad") return `<svg viewBox="0 0 140 48" height="40"><circle cx="26" cy="24" r="16" fill="none" stroke="#F26522" stroke-width="6"/><path d="M26 8a16 16 0 0114 24" fill="none" stroke="#D92D20" stroke-width="6"/><text x="50" y="34" fill="#F26522" font-family="Hind Siliguri,sans-serif" font-weight="800" font-size="27">নগদ</text></svg>`;
  if (c === "rocket") return `<svg viewBox="0 0 150 48" height="40"><path d="M14 28L38 10l-6 26-6-8-12 0z" fill="#8C3494"/><text x="44" y="33" fill="#8C3494" font-family="Outfit,sans-serif" font-weight="900" font-size="23">ROCKET</text></svg>`;
  if (c === "upay") return `<svg viewBox="0 0 130 48" height="40"><rect x="6" y="8" width="32" height="32" rx="9" fill="#0072BC"/><text x="15" y="32" fill="#FFD600" font-family="Outfit,sans-serif" font-weight="900" font-size="22">u</text><text x="46" y="33" fill="#0072BC" font-family="Outfit,sans-serif" font-weight="900" font-size="26">upay</text></svg>`;
  return `<span style="color:${gwColor(c)};font-weight:900;font-size:21px;">${esc(name)}</span>`;
};
const diamondSvg = (sz = 22) => `<svg width="${sz}" height="${sz}" viewBox="0 0 24 24" fill="#fff"><path d="M6 3h12l4 6-10 12L2 9l4-6z"/></svg>`;
const appLogoImg = () => {
  const b64 = state.settings?.appLogoBase64 || "";
  return b64 ? `<img src="${imgSrc(b64)}" alt="Logo" onerror="this.outerHTML=diamondSvg(22)"/>` : diamondSvg(22);
};
const appTitle = () => (state.settings?.appName || "").trim() || "Easy Top-Up BD";
async function hashPassword(raw) {
  const buf = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(`EasyTopUpBD_Salt_2026::${raw}`));
  return [...new Uint8Array(buf)].map((b) => b.toString(16).padStart(2, "0")).join("");
}

let toastTimer;
window.showToast = (msg) => {
  const root = document.getElementById("toastRoot");
  root.innerHTML = `<div class="toast">${esc(msg)}</div>`;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { root.innerHTML = ""; }, 2800);
};
function legacyExecCopy(str) {
  const ta = document.createElement("textarea");
  ta.value = str; ta.setAttribute("readonly", "");
  ta.style.cssText = "position:fixed;top:-9999px;left:-9999px;opacity:0;";
  document.body.appendChild(ta); ta.focus(); ta.select(); ta.setSelectionRange(0, str.length);
  let ok = false; try { ok = document.execCommand("copy"); } catch {}
  document.body.removeChild(ta); return ok;
}
window.copyText = async (txt, label = "Text", btnEl = null) => {
  const str = String(txt ?? ""); let copied = false;
  if (window.isSecureContext && navigator.clipboard?.writeText) {
    try { await navigator.clipboard.writeText(str); copied = true; } catch {}
  }
  if (!copied) copied = legacyExecCopy(str);
  if (copied) {
    showToast(`${label} কপি করা হয়েছে: ${str}`);
    if (btnEl) { const p = btnEl.innerHTML; btnEl.innerHTML = "✓"; setTimeout(() => { btnEl.innerHTML = p; }, 1200); }
  } else {
    try { window.prompt(`${label} কপি করুন:`, str); } catch {}
    showToast(`${label}: ${str}`);
  }
};
window.pasteInto = async (id) => {
  const el = document.getElementById(id); if (el) el.focus();
  if (window.isSecureContext && navigator.clipboard?.readText) {
    try {
      const txt = String(await navigator.clipboard.readText()).trim();
      if (txt && el) { el.value = txt; el.dispatchEvent(new Event("input", { bubbles: true })); showToast("পেস্ট করা হয়েছে"); return; }
      return showToast("ক্লিপবোর্ড খালি আছে");
    } catch {}
  }
  if (el) {
    let ok = false; try { ok = document.execCommand("paste"); } catch {}
    if (ok && el.value) { el.dispatchEvent(new Event("input", { bubbles: true })); return showToast("পেস্ট করা হয়েছে"); }
  }
  showToast("বক্সে আঙুল চেপে ধরে Paste চাপুন");
};

function startListeners() {
  onSnapshot(doc(db, "app_settings", "main"), (snap) => {
    if (!snap.exists()) return;
    state.settings = snap.data(); document.title = appTitle();
    renderHeader(); renderSupportFab(); if (state.tab === "HOME") renderMain(); maybeShowStartupNotice();
  });
  onSnapshot(collection(db, "categories"), (snap) => {
    state.categories = snap.docs.map((d) => ({ ...d.data(), id: d.data().id || d.id })).sort((a, b) => (a.sortOrder||0)-(b.sortOrder||0));
    if (state.tab === "HOME") renderMain();
  });
  onSnapshot(collection(db, "packages"), (snap) => {
    state.packages = sortPackages(snap.docs.map((d) => ({ ...d.data(), id: Number(d.data().id ?? d.id) })));
    if (state.checkoutCat) renderCheckoutModal();
  });
  onSnapshot(collection(db, "payment_gateways"), (snap) => {
    state.gateways = snap.docs.map((d) => ({ ...d.data(), code: d.data().code || d.id }));
    if (state.addStep) renderAddMoneyModal();
  });
  onSnapshot(collection(db, "banners"), (snap) => {
    state.banners = snap.docs.map((d) => ({ ...d.data(), id: Number(d.data().id ?? d.id) })).sort((a, b) => (a.sortOrder||0)-(b.sortOrder||0));
    if (state.tab === "HOME") renderMain();
  });
  onSnapshot(collection(db, "footer_links"), (snap) => {
    state.footerLinks = snap.docs.map((d) => ({ ...d.data(), id: Number(d.data().id ?? d.id) })).sort((a, b) => (a.sortOrder||0)-(b.sortOrder||0));
    if (state.tab === "HOME") renderMain();
  });
  onSnapshot(collection(db, "orders"), (snap) => {
    state.orders = snap.docs.map((d) => ({ ...d.data(), id: Number(d.data().id ?? d.id) })).sort((a, b) => Number(b.createdAt||0)-Number(a.createdAt||0));
    if (state.tab === "HOME" || state.tab === "ORDERS") renderMain();
  });
  onSnapshot(collection(db, "transactions"), (snap) => {
    state.transactions = snap.docs.map((d) => ({ ...d.data(), id: Number(d.data().id ?? d.id) })).sort((a, b) => Number(b.createdAt||0)-Number(a.createdAt||0));
    if (state.tab === "TRANSACTIONS") renderMain();
  });
  onSnapshot(collection(db, "users"), (snap) => {
    const all = snap.docs.map((d) => ({ ...d.data(), _docId: d.id }));
    if (!state.userDocId) return;
    const found = all.find((u) => u._docId === state.userDocId);
    if (found && found.role !== "ADMIN" && !found.isBanned) {
      state.user = { ...found, walletBalance: Math.max(0, Number(found.walletBalance || 0) || 0) };
      renderHeader(); if (state.checkoutCat) renderCheckoutModal(); if (state.tab !== "HOME") renderMain();
    } else if (found && found.isBanned) { signOut(false); showToast("Your account has been suspended."); }
  });
}
setInterval(() => { if (state.banners.length > 1 && state.tab === "HOME") { state.bannerIdx = (state.bannerIdx + 1) % state.banners.length; renderMain(); } }, 4500);

function renderHeader() {
  const name = appTitle(), idx = name.lastIndexOf(" ");
  document.getElementById("hdrLogo").innerHTML = appLogoImg();
  document.getElementById("hdrName").innerHTML = idx > 0
    ? `<span class="brand-part-a">${esc(name.slice(0, idx+1))}</span><span class="brand-part-b">${esc(name.slice(idx+1))}</span>`
    : `<span class="brand-part-a">${esc(name)}</span>`;
  const r = document.getElementById("hdrRight");
  if (!state.user) { r.innerHTML = `<button class="btn-signin-pill" onclick="openAuthModal()">Sign In</button>`; return; }
  const av = state.user.avatarBase64 ? `<img src="${imgSrc(state.user.avatarBase64)}" alt=""/>` : esc((state.user.name || "U").slice(0,1).toUpperCase());
  r.innerHTML = `<div class="wallet-pill" onclick="openProfileModal()"><svg width="16" height="16" viewBox="0 0 24 24" fill="#6227D2"><path d="M21 7H5V5h14V3H5a2 2 0 00-2 2v14a2 2 0 002 2h16a2 2 0 002-2V9a2 2 0 00-2-2zm-2 7a1.5 1.5 0 110-3 1.5 1.5 0 010 3z"/></svg><span class="wallet-pill-amt">৳${fmtMoney(state.user.walletBalance)}</span><div class="wallet-avatar">${av}</div></div>`;
}

function enabledSupportChannels() {
  const s = state.settings || {}, out = [];
  if (s.supportTelegramEnabled !== false && s.telegramUsername) out.push({ id:"telegram", label:"Telegram", color:"#229ED9", url:buildTgUrl(s.telegramUsername) });
  if (s.supportWhatsappEnabled !== false && s.whatsappNumber) out.push({ id:"whatsapp", label:"WhatsApp", color:"#25D366", url:buildWaUrl(s.whatsappNumber) });
  if (s.supportFacebookEnabled !== false && s.facebookPage) out.push({ id:"facebook", label:"Facebook", color:"#1877F2", url:safeUrl(s.facebookPage) });
  if (s.supportPhoneEnabled !== false && s.helplinePhone) out.push({ id:"phone", label:"Call", color:"#16A34A", url:`tel:${s.helplinePhone.replace(/[^+\d]/g,"")}` });
  return out;
}
function supportGlyphSvg(id, sz = 22) {
  if (id === "telegram") return `<svg width="${sz}" height="${sz}" viewBox="0 0 24 24" fill="#fff"><path d="M2.5 12L21 4.5 17.4 20.5 10.6 15l7.2-7-9.2 6L2.5 12z"/></svg>`;
  if (id === "whatsapp") return `<svg width="${sz}" height="${sz}" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.1" stroke-linecap="round"><path d="M20.5 11.5a8.5 8.5 0 01-12.5 7.5L3 20.5l1.6-4.7A8.5 8.5 0 1120.5 11.5z"/><path d="M9.5 9.2c.3 1.8 2.3 3.8 4.2 4.3"/></svg>`;
  if (id === "facebook") return `<span style="font-size:${sz}px;font-weight:900;line-height:1;">f</span>`;
  return `<svg width="${sz}" height="${sz}" viewBox="0 0 24 24" fill="#fff"><path d="M6.6 10.8a15.1 15.1 0 006.6 6.6l2.2-2.2a1 1 0 011-.2c1.1.4 2.3.6 3.6.6a1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.2.2 2.5.6 3.6a1 1 0 01-.2 1l-2.3 2.2z"/></svg>`;
}
function renderSupportFab() {
  const wrap = document.getElementById("supportFabWrap"), ch = enabledSupportChannels();
  if (!ch.length) { wrap.classList.add("hidden"); return; }
  wrap.classList.remove("hidden");
  document.getElementById("supportMainBtn").innerHTML = state.supportOpen
    ? `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.8" stroke-linecap="round"><path d="M6 6l12 12M18 6L6 18"/></svg>`
    : `<svg width="26" height="26" viewBox="0 0 24 24" fill="#fff"><path d="M12 2a9 9 0 00-9 9v6a3 3 0 003 3h2v-8H5v-1a7 7 0 0114 0v1h-3v8h2a3 3 0 003-3v-6a9 9 0 00-9-9zm1 18h-2v2h4v-2h-2z"/></svg>`;
  const menu = document.getElementById("supportMenu");
  menu.classList.toggle("hidden", !state.supportOpen);
  menu.innerHTML = ch.map((c) => `<a class="support-item" href="${esc(c.url)}" target="_blank" rel="noopener" onclick="state.supportOpen=false;renderSupportFab()"><span class="support-label" style="color:${c.color}">${esc(c.label)}</span><span class="support-circle" style="background:${c.color}">${supportGlyphSvg(c.id)}</span></a>`).join("");
}
window.toggleSupportMenu = () => { state.supportOpen = !state.supportOpen; renderSupportFab(); };

function maybeShowStartupNotice() {
  const s = state.settings;
  if (state.startupShown || !s || !s.startupNoticeEnabled) return;
  if (!s.startupNoticeImageBase64 && !s.startupNoticeTitle && !s.startupNoticeText) return;
  if (document.getElementById("modalRoot").innerHTML.trim()) return;
  state.startupShown = true; sessionStorage.setItem("etubd_startup_shown", "1");
  const hasBtn = (s.startupNoticeButtonText||"").trim() && (s.startupNoticeButtonUrl||"").trim();
  document.getElementById("modalRoot").innerHTML = `<div class="overlay center" onclick="closeModal()"><div class="popup-card" onclick="event.stopPropagation()">${s.startupNoticeImageBase64?`<img class="popup-notice-img" src="${imgSrc(s.startupNoticeImageBase64)}" alt=""/>`:""}<div style="padding:20px;text-align:center;">${s.startupNoticeTitle?`<div style="font-size:18px;font-weight:800;margin-bottom:10px;">📢 ${esc(s.startupNoticeTitle)}</div>`:""}${s.startupNoticeText?`<div style="font-size:14.5px;line-height:1.55;white-space:pre-line;">${esc(s.startupNoticeText)}</div>`:""}${hasBtn?`<a href="${esc(safeUrl(s.startupNoticeButtonUrl))}" target="_blank" rel="noopener" style="display:inline-flex;margin-top:16px;background:var(--purple);color:#fff;text-decoration:none;font-weight:700;padding:11px 26px;border-radius:10px;">${esc(s.startupNoticeButtonText)}</a>`:""}<button class="btn-primary" style="margin-top:16px;border-radius:50px;" onclick="closeModal()">✕ CLOSE</button></div></div></div>`;
}

window.switchTab = (tab) => {
  state.tab = tab;
  ["HOME","ORDERS","TRANSACTIONS","CODES"].forEach((t) => document.getElementById("nav-"+t)?.classList.toggle("active", t === tab));
  renderMain(); window.scrollTo({ top: 0, behavior: "smooth" });
};
function statusBadgeHtml(s) {
  const k = String(s || "Pending");
  const cls = (k === "Done" || k === "Completed") ? "badge-done" : (k === "Cancelled" || k === "Rejected") ? "badge-cancelled" : "badge-pending";
  return `<span class="badge ${cls}">${esc(k)}</span>`;
}
function renderMain() {
  const main = document.getElementById("appMain"), s = state.settings || {};
  if (state.tab === "HOME") {
    const mystery = state.categories.find((c) => c.id === "mystery_box") || state.categories[0];
    const gridCats = state.categories.filter((c) => !mystery || c.id !== mystery.id);
    const activeBanner = state.banners.length ? state.banners[state.bannerIdx % state.banners.length] : null;
    const tutUrl = safeUrl(s.tutorialVideoUrl || "https://www.youtube.com/results?search_query=free+fire+diamond+top+up+bd");
    const colors = ["#F59E0B","#3B82F6","#8B5CF6","#10B981","#EC4899"];
    const cardLinks = state.footerLinks.filter((l) => (l.linkType||"CARD") === "CARD");
    const textLinks = state.footerLinks.filter((l) => l.linkType === "TEXT");
    main.innerHTML = `
      ${(s.noticeText||"").trim() ? `<div class="notice-bar"><svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M3 10v4a1 1 0 001 1h2l4 4v-14L6 9H4a1 1 0 00-1 1zm11.5 2A3.5 3.5 0 0012 8.7v6.6a3.5 3.5 0 002.5-3.3z"/></svg><span class="notice-bar-text">${esc(s.noticeText)}</span></div>` : ""}
      <div class="banner-wrap">
        ${activeBanner ? `<img class="banner-slide" src="${imgSrc(activeBanner.imageBase64)}" alt=""/>` : `<div class="banner-fallback"><div style="font-size:22px;font-weight:900;">${esc(appTitle())}</div><div style="font-size:13px;opacity:.92;">Fastest Free Fire Diamond Top-Up • 24/7 Live Service</div></div>`}
        ${state.banners.length > 1 ? `<div class="banner-dots">${state.banners.map((_,i)=>`<button class="banner-dot ${i===state.bannerIdx%state.banners.length?'active':''}" onclick="state.bannerIdx=${i};renderMain()"></button>`).join("")}</div>` : ""}
      </div>
      ${(s.specialOfferHeading||"SPECIAL OFFER").trim() ? `<h2 class="section-heading">${esc(s.specialOfferHeading||"SPECIAL OFFER")}</h2>` : ""}
      <div class="special-row">
        <button class="special-card" onclick="openHelplineModal()"><div class="special-art"><svg width="64" height="64" viewBox="0 0 24 24" fill="#1E3A5F"><path d="M12 2a9 9 0 00-9 9v6a3 3 0 003 3h2v-8H5v-1a7 7 0 0114 0v1h-3v8h2a3 3 0 003-3v-6a9 9 0 00-9-9zm1 18h-2v2h4v-2h-2z"/></svg></div><div class="special-title">হেল্পলাইন</div></button>
        ${mystery ? `<button class="special-card" onclick="openCheckout('${esc(mystery.id)}')"><div class="special-art">${mystery.customImageBase64?`<img src="${imgSrc(mystery.customImageBase64)}" alt=""/>`:`<div class="cat-art-fallback" style="color:var(--purple);text-shadow:none;">${esc(mystery.bengaliOverlay||mystery.title)}</div>`}</div><div class="special-title" style="color:var(--purple);">${esc(mystery.title)}</div></button>` : ""}
      </div>
      <a class="tutorial-card" href="${esc(tutUrl)}" target="_blank" rel="noopener"><div class="yt-badge"><svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg></div><div style="flex:1;min-width:0;"><div style="font-size:13px;font-weight:800;">কিভাবে ডায়মন্ড টপ-আপ করবেন?</div><div style="font-size:11px;color:var(--muted);">সহজ নিয়ম জানতে YouTube ভিডিও দেখুন</div></div><span class="tut-pill">ভিডিও দেখুন ↗</span></a>
      ${(s.mainCategoriesHeading||"FREE FIRE").trim() ? `<h2 class="section-heading">${esc(s.mainCategoriesHeading||"FREE FIRE")}</h2>` : ""}
      <div class="cat-grid">${gridCats.map((c) => `<button class="cat-card" onclick="openCheckout('${esc(c.id)}')"><div class="cat-art">${c.customImageBase64?`<img src="${imgSrc(c.customImageBase64)}" alt=""/>`:`<span class="cat-art-fallback">${esc(c.bengaliOverlay||c.title)}</span>`}</div><div class="cat-title">${esc(c.title)}</div></button>`).join("")}</div>
      <div>
        <div class="orders-panel-header"><span style="font-weight:800;font-size:14px;">● Latest Orders</span><span style="font-size:11px;opacity:.9;">Live Feed</span></div>
        ${state.orders.slice(0,8).map((o,i)=>`<div class="live-order-row"><div class="avatar-dot" style="background:${colors[i%colors.length]}">${esc((o.customerName||o.gamerName||"U").slice(0,1).toUpperCase())}</div><div style="flex:1;min-width:0;"><div style="font-size:13px;font-weight:700;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${esc(o.customerName||o.gamerName||"User")}</div><div style="font-size:11px;color:var(--muted);">${esc(o.packageName)} • ${relTime(o.createdAt)}</div></div>${statusBadgeHtml(o.status)}</div>`).join("") || `<div class="live-order-row" style="justify-content:center;color:var(--muted);font-size:12px;">No orders yet</div>`}
      </div>
      <div class="footer-card">
        <div style="display:flex;align-items:center;gap:10px;"><div class="brand-logo" style="width:32px;height:32px;">${appLogoImg()}</div><div><div style="font-weight:800;font-size:14px;">${esc(s.footerTitle||appTitle())}</div>${s.footerText?`<div style="font-size:11.5px;color:var(--muted);">${esc(s.footerText)}</div>`:""}</div></div>
        ${cardLinks.length?`<div style="font-size:13px;font-weight:800;color:var(--navy);">${esc(s.footerContactHeading||"Contact Us")}</div><div class="footer-links-grid">${cardLinks.map((l)=>`<a class="footer-link-card" href="${esc(safeUrl(l.url))}" target="_blank" rel="noopener"><div class="footer-link-logo">${l.logoBase64?`<img src="${imgSrc(l.logoBase64)}" alt=""/>`:esc((l.title||"L").slice(0,1))}</div><div style="flex:1;min-width:0;"><div style="font-size:12px;font-weight:800;">${esc(l.title)}</div></div></a>`).join("")}</div>`:""}
        ${textLinks.length?`<div class="footer-text-links">${textLinks.map((l)=>`<a href="${esc(safeUrl(l.url))}" target="_blank" rel="noopener">${esc(l.title)}</a>`).join("")}</div>`:""}
        <div style="font-size:11.5px;color:var(--muted);text-align:center;">${esc(s.footerCopyrightText||"All Rights Reserved | Developed By")} ${s.footerDeveloperName?`<a href="${esc(safeUrl(s.footerDeveloperUrl||"#"))}" target="_blank" rel="noopener" style="color:var(--purple);font-weight:700;text-decoration:none;">${esc(s.footerDeveloperName)}</a>`:esc(appTitle())}</div>
      </div>`;
    return;
  }
  if (!state.user) {
    main.innerHTML = `<div class="tab-card empty-box"><div style="font-size:18px;font-weight:800;color:var(--text);margin-bottom:6px;">Sign In Required</div><div style="font-size:13px;margin-bottom:14px;">আপনার অর্ডার, ওয়ালেট ট্রানজেকশন ও রিডিম কোড দেখতে সাইন ইন করুন।</div><button class="btn-primary" style="max-width:230px;margin:0 auto;" onclick="openAuthModal()">Sign In / Register</button></div>`;
    return;
  }
  if (state.tab === "ORDERS") {
    const mine = state.orders.filter((o) => Number(o.userId) === Number(state.user.id));
    main.innerHTML = `<div style="font-weight:800;font-size:18px;">Order History (${mine.length})</div>` + (mine.map((o) => `<div class="tab-card" style="display:flex;flex-direction:column;gap:6px;"><div style="display:flex;justify-content:space-between;align-items:center;"><strong style="font-size:15px;">${esc(o.packageName)}</strong>${statusBadgeHtml(o.status)}</div>${o.playerUid?`<div style="font-size:12.5px;font-weight:600;">UID: ${esc(o.playerUid)} ${o.gamerName?`(${esc(o.gamerName)})`:""}</div>`:""}<div style="display:flex;justify-content:space-between;font-size:12px;color:var(--muted);"><span>৳${fmtMoney(o.priceBdt)} • ${esc(o.paymentMethod||"Wallet")}</span><span>${fmtDateTime(o.createdAt)}</span></div>${o.redeemCode?`<div style="background:var(--purple-soft);padding:8px 10px;border-radius:10px;display:flex;justify-content:space-between;align-items:center;gap:8px;"><span style="font-weight:800;font-size:12.5px;color:var(--purple);">Code: ${esc(o.redeemCode)}</span><button class="paste-pill" onclick="copyText('${esc(o.redeemCode)}','Code',this)">Copy</button></div>`:""}</div>`).join("") || `<div class="tab-card empty-box">কোনো অর্ডার পাওয়া যায়নি।</div>`);
    return;
  }
  if (state.tab === "TRANSACTIONS") {
    const mine = state.transactions.filter((t) => Number(t.userId) === Number(state.user.id));
    main.innerHTML = `<div class="tab-card" style="background:linear-gradient(120deg,#4C1D95,#7C3AED);color:#fff;display:flex;justify-content:space-between;align-items:center;"><div><div style="font-size:12px;opacity:.9;">Wallet Balance</div><div style="font-size:26px;font-weight:900;">৳${fmtBdt2(state.user.walletBalance)}</div></div><button class="paste-pill" style="background:#fff;color:var(--purple);padding:10px 16px;" onclick="openAddMoney()">+ Add Money</button></div><div style="font-weight:800;font-size:18px;">Recent Transactions (${mine.length})</div>` + (mine.map((tx) => {
      const isDebit = Number(tx.amountBdt||0)<0 || tx.type==="TOPUP_PURCHASE" || tx.type==="ADMIN_DEBIT" || (tx.type==="ADMIN_CREDIT" && String(tx.note||"").toLowerCase().includes("deduct"));
      const amt = fmtMoney(Math.abs(Number(tx.amountBdt||0)));
      return `<div class="tab-card tx-row"><div class="tx-icon ${isDebit?'debit':'credit'}">${isDebit?'↑':'↓'}</div><div style="flex:1;min-width:0;"><div style="font-weight:800;font-size:13.5px;">${esc(tx.gateway)} • ${esc(String(tx.type||"").replace(/_/g," "))}</div>${tx.note?`<div style="font-size:11.5px;color:var(--muted);">${esc(tx.note)}</div>`:""}${tx.trxId?`<div style="font-size:11px;color:var(--purple);font-weight:700;">TrxID: ${esc(tx.trxId)}</div>`:""}<div style="font-size:10px;color:var(--muted);">${fmtDateTime(tx.createdAt)}</div></div><div style="text-align:right;"><div class="${isDebit?'tx-amt-debit':'tx-amt-credit'}">${isDebit?'-':'+'}৳${amt}</div>${statusBadgeHtml(tx.status)}</div></div>`;
    }).join("") || `<div class="tab-card empty-box">কোনো ট্রানজেকশন নেই।</div>`);
    return;
  }
  if (state.tab === "CODES") {
    main.innerHTML = `<div class="tab-card" style="display:flex;flex-direction:column;gap:10px;"><div style="font-weight:800;font-size:17px;">Redeem Promo Code</div><div class="input-wrap"><input id="redeemInput" placeholder="Enter Redeem Code"/><button class="paste-pill" type="button" onclick="pasteInto('redeemInput')">Paste</button></div><button class="btn-primary" id="redeemBtn" onclick="claimRedeem()">Claim Reward</button></div>`;
  }
}

window.closeModal = () => { state.checkoutCat = null; state.addStep = null; document.getElementById("modalRoot").innerHTML = ""; };
window.openHelplineModal = () => {
  const ch = enabledSupportChannels();
  document.getElementById("modalRoot").innerHTML = `<div class="overlay center" onclick="closeModal()"><div class="popup-card" style="padding:18px;" onclick="event.stopPropagation()"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;"><strong style="font-size:17px;">হেল্পলাইন সাপোর্ট</strong><button class="icon-close" onclick="closeModal()">✕</button></div><div style="display:flex;flex-direction:column;gap:10px;">${ch.map((c)=>`<a href="${esc(c.url)}" target="_blank" rel="noopener" style="display:flex;align-items:center;gap:12px;padding:12px;border-radius:12px;background:#F8FAFC;border:1px solid #E2E8F0;text-decoration:none;color:var(--text);font-weight:700;"><span class="support-circle" style="width:38px;height:38px;background:${c.color};box-shadow:none;">${supportGlyphSvg(c.id,18)}</span><span>${esc(c.label)}</span></a>`).join("")||`<div style="color:var(--muted);text-align:center;">এই মুহূর্তে কোনো সাপোর্ট চ্যানেল চালু নেই।</div>`}</div></div></div>`;
};

window.openSuccessPopup = (opts) => {
  const rows = (opts.rows || []).map((r) => `<div class="success-row"><span>${esc(r.label)}</span><strong style="${r.color?`color:${r.color};`:""}">${esc(r.value)}</strong></div>`).join("");
  document.getElementById("modalRoot").innerHTML = `<div class="overlay center" onclick="closeModal()"><div class="success-pop" onclick="event.stopPropagation()"><div class="success-circle"><svg width="38" height="38" viewBox="0 0 24 24" fill="none" stroke="#16A34A" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6L9 17l-5-5"/></svg></div><div style="font-size:20px;font-weight:900;">${esc(opts.title||"সফল হয়েছে!")}</div><div style="font-size:13px;color:var(--muted);margin-top:4px;font-weight:600;">${esc(opts.subtitle||"")}</div><div class="success-summary">${rows}</div><button type="button" class="btn-primary" onclick="closeModal();switchTab('${esc(opts.tab||"HOME")}')">${esc(opts.primaryText||"বিস্তারিত দেখুন")}</button><button type="button" class="btn-outline-soft" onclick="closeModal()">ঠিক আছে (Done)</button></div></div>`;
};

window.openCheckout = (catId) => {
  const cat = state.categories.find((c) => c.id === catId); if (!cat) return;
  const pkgs = sortPackages(state.packages.filter((p) => p.categoryId === cat.id));
  state.checkoutCat = cat; state.checkoutPkg = pkgs.find((p) => p.isActive !== false) || null;
  state.checkoutUid = ""; state.uidCheckStatus = "idle"; state.uidVerifiedName = ""; state.uidVerifiedMeta = ""; state.uidCheckError = ""; state.uidManualName = "";
  renderCheckoutModal();
};
window.selectPkg = (id) => {
  const p = state.packages.find((x) => Number(x.id) === Number(id)); if (!p) return;
  if (p.isActive === false) return showToast(`${p.name} বর্তমানে Stock Out আছে।`);
  state.checkoutPkg = p; renderCheckoutModal();
};
let uidAutoTimer = null, uidCheckSeq = 0;
function extractNick(o) {
  if (!o || typeof o !== "object") return "";
  for (const c of [o.nickname,o.player_name,o.playerName,o.name,o.AccountName,o.ign,o.basicInfo?.nickname,o.accountInfo?.nickname,o.data?.nickname,o.data?.player_name,o.data?.playerName,o.data?.name,o.data?.basicInfo?.nickname,o.player?.nickname,o.result?.nickname]) {
    const s = String(c??"").trim(); if (s.length >= 2 && s.length <= 36 && !/^(null|undefined|error|not found|unknown|failed|n\/a)$/i.test(s)) return s;
  }
  return "";
}
function updateUidStatusUi() {
  const box = document.getElementById("uidStatusArea"), mb = document.getElementById("uidManualNameWrap");
  if (!box) return;
  if (state.uidCheckStatus === "checking") { box.innerHTML = `<div class="uid-status checking"><span class="uid-spinner"></span><span>প্লেয়ারের নাম যাচাই করা হচ্ছে...</span></div>`; if (mb) mb.style.display = "none"; }
  else if (state.uidCheckStatus === "verified") { box.innerHTML = `<div class="uid-status ok"><span style="font-size:17px;">✓</span><div style="flex:1;"><div style="font-size:11px;opacity:.85;">Player Name</div><div style="font-size:15px;font-weight:800;">${esc(state.uidVerifiedName)}</div></div>${state.uidVerifiedMeta?`<span style="font-size:11px;background:#fff;padding:3px 8px;border-radius:10px;">${esc(state.uidVerifiedMeta)}</span>`:""}</div>`; if (mb) mb.style.display = "none"; }
  else if (state.uidCheckStatus === "error") { box.innerHTML = `<div class="uid-status err"><span>⚠️</span><span>${esc(state.uidCheckError)}</span></div>`; if (mb) mb.style.display = "flex"; }
  else { box.innerHTML = ""; if (mb) mb.style.display = "none"; }
}
window.onUidInputChange = (raw) => {
  const clean = toEnDigits(raw).replace(/\D/g, "").slice(0, 14); state.checkoutUid = clean;
  const el = document.getElementById("coUidInput"); if (el && el.value !== clean) el.value = clean;
  state.uidCheckStatus = "idle"; state.uidVerifiedName = ""; state.uidVerifiedMeta = ""; state.uidCheckError = ""; updateUidStatusUi();
  clearTimeout(uidAutoTimer); if (clean.length >= 6) uidAutoTimer = setTimeout(() => window.checkFreeFireUid(clean), 650);
};
window.checkFreeFireUid = async (arg) => {
  const uid = toEnDigits(arg ?? state.checkoutUid ?? "").replace(/\D/g, "");
  if (uid.length < 5) { state.uidCheckStatus = "error"; state.uidCheckError = "সঠিক Free Fire Player UID দিন।"; return updateUidStatusUi(); }
  state.checkoutUid = uid; const seq = ++uidCheckSeq;
  state.uidCheckStatus = "checking"; updateUidStatusUi();
  const urls = [`https://glob-info2.vercel.app/info?uid=${uid}`,`https://wzapiinfo.vercel.app/info?uid=${uid}`,`https://free-ff-api-src-5plp.onrender.com/api/v1/account?region=BD&uid=${uid}`,`https://free-ff-api-src-5plp.onrender.com/api/v1/account?region=IND&uid=${uid}`,`https://auraffxserverinfocheckerapi.onrender.com/api/player?uid=${uid}`,`https://redxgame.com/api/tools/free-fire-id-checker?uid=${uid}&region=BD`];
  try {
    const found = await Promise.any(urls.map(async (u) => {
      const c = new AbortController(), t = setTimeout(() => c.abort(), 7500);
      try { const r = await fetch(u, { signal: c.signal }); if (!r.ok) throw 0; const d = await r.json(); const nick = extractNick(d); if (!nick) throw 0; const lv = d?.basicInfo?.level??d?.data?.basicInfo?.level??""; const rg = d?.basicInfo?.region??d?.data?.basicInfo?.region??""; return { nick, meta: [rg, lv?`Lv.${lv}`:""].filter(Boolean).join(" • ") }; } finally { clearTimeout(t); }
    }));
    if (seq !== uidCheckSeq) return;
    state.uidCheckStatus = "verified"; state.uidVerifiedName = found.nick; state.uidVerifiedMeta = found.meta; updateUidStatusUi();
  } catch {
    if (seq !== uidCheckSeq) return;
    state.uidCheckStatus = "error"; state.uidCheckError = "সার্ভার থেকে নাম লোড হয়নি — আবার Check চাপুন অথবা নিচে নাম লিখুন।"; updateUidStatusUi();
  }
};
window.pasteUidAndCheck = async () => {
  await window.pasteInto("coUidInput");
  if (state.checkoutUid.length >= 5) { clearTimeout(uidAutoTimer); window.checkFreeFireUid(state.checkoutUid); }
};
function renderCheckoutModal() {
  const cat = state.checkoutCat; if (!cat) return;
  const pkgs = sortPackages(state.packages.filter((p) => p.categoryId === cat.id)), pkg = state.checkoutPkg;
  const bal = Number(state.user?.walletBalance || 0), balText = `৳${fmtMoney(bal)}`;
  const hasEnough = !!state.user && !!pkg && bal + 1e-6 >= Number(pkg.priceBdt || 0);
  const payStep = cat.requiresUid === false ? "2" : "3";
  document.getElementById("modalRoot").innerHTML = `<div class="overlay" onclick="closeModal()"><div class="sheet" onclick="event.stopPropagation()">
    <div style="display:flex;align-items:center;gap:12px;"><div style="width:56px;height:56px;border-radius:12px;overflow:hidden;background:var(--purple-soft);display:grid;place-items:center;flex-shrink:0;">${cat.customImageBase64?`<img src="${imgSrc(cat.customImageBase64)}" style="width:100%;height:100%;object-fit:cover;"/>`:diamondSvg(26)}</div><div style="flex:1;min-width:0;"><div style="font-weight:800;font-size:17px;">${esc(cat.title)}</div><div style="font-size:12px;color:var(--purple);font-weight:700;">${esc(cat.serverLabel||"")}</div></div><button class="icon-close" onclick="closeModal()">✕</button></div>
    <div class="step-card"><div class="step-head"><span class="step-num">1</span><span class="step-title">Select Recharge</span></div><div class="pkg-grid">${pkgs.map((p)=>{const out=p.isActive===false,sel=!out&&pkg&&Number(pkg.id)===Number(p.id);return `<button class="pkg-item ${out?'stockout':(sel?'selected':'')}" onclick="selectPkg(${p.id})"><span class="pkg-dot"></span><span style="flex:1;min-width:0;"><span style="display:block;font-size:12px;font-weight:${sel?800:600};line-height:1.25;">${esc(p.name)}</span>${out?`<span class="stock-badge">Stock Out</span>`:(p.badge?`<span style="display:block;font-size:9px;font-weight:800;color:#B45309;margin-top:2px;">${esc(p.badge)}</span>`:"")}</span><strong style="font-size:12.5px;color:${out?'var(--muted)':'var(--purple)'};white-space:nowrap;">৳${fmtMoney(p.priceBdt)}</strong></button>`;}).join("")}</div></div>
    ${cat.requiresUid!==false?`<div class="step-card"><div class="step-head"><span class="step-num">2</span><span class="step-title">Account Info</span></div><label style="font-weight:700;font-size:13px;">Player Id</label><div style="display:flex;gap:8px;align-items:center;"><div class="input-wrap" style="flex:1;min-width:0;"><input id="coUidInput" inputmode="numeric" placeholder="Player ID (UID)" value="${esc(state.checkoutUid)}" oninput="onUidInputChange(this.value)"/><button class="paste-pill" type="button" onclick="pasteUidAndCheck()">Paste</button></div><button type="button" class="paste-pill" style="height:46px;padding:0 14px;background:var(--purple);color:#fff;font-size:13.5px;border-radius:10px;flex-shrink:0;" onclick="checkFreeFireUid()">Check</button></div><div id="uidStatusArea"></div><div id="uidManualNameWrap" class="input-wrap" style="display:none;"><input id="coManualNameInput" placeholder="প্লেয়ারের নাম লিখুন (Optional)" value="${esc(state.uidManualName)}" oninput="state.uidManualName=this.value"/></div></div>`:""}
    <div class="step-card"><div class="step-head"><span class="step-num">${payStep}</span><span class="step-title">Payment Methods</span></div>
      <div class="wallet-pay-card"><div class="wallet-corner-ribbon"></div><div class="wallet-corner-check">✓</div><div class="wallet-pay-body"><div class="wallet-pay-logo">${appLogoImg()}</div><div><div style="font-weight:800;font-size:14px;color:var(--purple);">${esc(appTitle())}</div><div style="font-weight:900;font-size:23px;line-height:1.1;color:#1E293B;">ওয়ালেট</div></div></div><div class="wallet-pay-strip"><span>${state.user?`Wallet Pay (${balText})`:"Wallet Pay (Sign in first)"}</span>${state.user?`<span style="font-size:11.5px;color:${hasEnough?'var(--green)':'var(--pend-fg)'};">${hasEnough?"Ready":"Low Balance"}</span>`:""}</div></div>
      <div class="balance-bar"><span style="font-size:13px;font-weight:600;color:var(--muted);">Balance</span><strong style="font-size:16px;color:${state.user&&!hasEnough?'var(--pend-fg)':'var(--text)'};">${balText}</strong></div>
    </div>
    ${state.user&&pkg&&!hasEnough?`<div class="warn-box"><strong>ওয়ালেটে পর্যাপ্ত টাকা নেই!</strong><span>ডায়মন্ড কিনতে আগে Add Money করে কমপক্ষে ৳${Math.ceil(Number(pkg.priceBdt)-bal)} যোগ করুন।</span><button class="paste-pill" style="justify-content:center;padding:10px;background:#fff;border:1px solid var(--purple);" onclick="openAddMoney()">+ Add Money Now</button></div>`:""}
    <button type="button" id="coSubmitBtn" class="btn-primary ${state.user&&pkg&&!hasEnough?'btn-amber':''}" ${!pkg||pkg.isActive===false?'disabled':''} onclick="submitCheckout()">${!pkg&&pkgs.length?"Stock Out (স্টক শেষ)":!state.user?"Sign In to Complete Top-Up":!hasEnough?`Add Money First (৳${fmtMoney(pkg.priceBdt)} Required)`:`Buy Now • ৳${fmtMoney(pkg.priceBdt)}`}</button>
  </div></div>`;
  if (cat.requiresUid !== false) updateUidStatusUi();
}

let orderSubmitting = false, lastOrderSig = "", lastOrderAt = 0;
window.submitCheckout = async () => {
  if (orderSubmitting) return;
  if (!state.user) return openAuthModal();
  const cat = state.checkoutCat, pkg = state.checkoutPkg;
  if (!cat || !pkg || pkg.isActive === false) return showToast("প্যাকেজটি বর্তমানে স্টক আউট আছে।");
  const uidEl = document.getElementById("coUidInput");
  if (uidEl) state.checkoutUid = toEnDigits(uidEl.value).replace(/\D/g, "");
  if (cat.requiresUid !== false && state.checkoutUid.length < 5) return showToast("সঠিক Free Fire Player UID দিন।");
  const clientPrice = Math.round(Number(pkg.priceBdt || 0) * 100) / 100;
  const clientBal = Math.round(Number(state.user.walletBalance || 0) * 100) / 100;
  if (!Number.isFinite(clientPrice) || clientPrice <= 0) return showToast("প্যাকেজের মূল্য সঠিক নয়।");
  if (clientBal + 1e-6 < clientPrice) { showToast(`ওয়ালেটে পর্যাপ্ত টাকা নেই! প্রয়োজন ৳${fmtMoney(clientPrice)}, আছে ৳${fmtMoney(clientBal)}।`); return openAddMoney(); }
  if (state.settings?.maintenanceMode) return showToast("সার্ভিসটি সাময়িক মেইনটেনেন্সে আছে।");
  const sig = `${state.user.id}|${cat.id}|${pkg.id}|${state.checkoutUid}`;
  if (sig === lastOrderSig && Date.now() - lastOrderAt < 5000) return showToast("অর্ডারটি প্রসেস হচ্ছে, অপেক্ষা করুন।");
  const userDocId = state.userDocId || state.user._docId;
  if (!userDocId) return showToast("দয়া করে আবার Sign In করুন।");
  const btn = document.getElementById("coSubmitBtn"), prevText = btn ? btn.textContent : "";
  orderSubmitting = true; if (btn) { btn.disabled = true; btn.textContent = "অর্ডার হচ্ছে..."; }
  try {
    const orderId = Date.now(), txId = orderId + 1, now = Date.now();
    const userRef = doc(db, "users", userDocId), pkgRef = doc(db, "packages", String(pkg.id));
    const status = state.settings?.autoApproveOrders ? "Done" : "Processing";
    const gamerName = state.uidVerifiedName || state.uidManualName.trim() || state.user.name || state.user.emailOrPhone;
    const uidCopy = state.checkoutUid;
    let finalPrice = clientPrice, remainingBal = 0;
    await runTransaction(db, async (trx) => {
      const uSnap = await trx.get(userRef); if (!uSnap.exists()) throw new Error("অ্যাকাউন্ট পাওয়া যায়নি।");
      const pSnap = await trx.get(pkgRef);
      if (pSnap.exists()) {
        const pd = pSnap.data(); if (pd.isActive === false) throw new Error("প্যাকেজটি বর্তমানে Stock Out আছে।");
        const sp = Math.round(Number(pd.priceBdt || 0) * 100) / 100; if (Number.isFinite(sp) && sp > 0) finalPrice = sp;
      }
      const curBal = Number.isFinite(Number(uSnap.data().walletBalance)) ? Math.round(Number(uSnap.data().walletBalance) * 100) / 100 : 0;
      if (curBal + 1e-6 < finalPrice) throw new Error(`ওয়ালেটে পর্যাপ্ত ব্যালেন্স নেই! প্রয়োজন ৳${fmtMoney(finalPrice)}, আছে ৳${fmtMoney(curBal)}।`);
      remainingBal = Math.max(0, Math.round((curBal - finalPrice) * 100) / 100);
      trx.update(userRef, { walletBalance: remainingBal });
      trx.set(doc(db, "orders", String(orderId)), { id: orderId, userId: Number(state.user.id), gamerName, playerUid: uidCopy, categoryId: cat.id, packageName: pkg.name, priceBdt: finalPrice, paymentMethod: "Wallet", senderNumber: "", trxId: "", status, redeemCode: "", createdAt: now, customerName: state.user.name || state.user.emailOrPhone, customerAvatarBase64: state.user.avatarBase64 || "" });
      trx.set(doc(db, "transactions", String(txId)), { id: txId, userId: Number(state.user.id), userName: state.user.name || "", type: "TOPUP_PURCHASE", gateway: "Wallet", amountBdt: finalPrice, senderNumber: "", trxId: `ORD#${orderId}`, status: "Completed", note: `${pkg.name} • UID: ${uidCopy}`, createdAt: now });
    });
    lastOrderSig = sig; lastOrderAt = Date.now();
    state.user = { ...state.user, walletBalance: remainingBal }; renderHeader();
    state.checkoutCat = null; state.checkoutPkg = null; state.addStep = null;
    switchTab("ORDERS");
    const rows = [{ label: "Order ID", value: `#${orderId}` }, { label: "Package", value: pkg.name }];
    if (uidCopy) rows.push({ label: "Player UID", value: uidCopy });
    if (state.uidVerifiedName) rows.push({ label: "Player Name", value: state.uidVerifiedName });
    rows.push({ label: "Paid", value: `-৳${fmtMoney(finalPrice)}`, color: "#B91C1C" }, { label: "Remaining Balance", value: `৳${fmtMoney(remainingBal)}`, color: "#15803D" }, { label: "Status", value: status, color: status === "Done" ? "#15803D" : "#6227D2" });
    window.openSuccessPopup({ title: "অর্ডার সফল হয়েছে!", subtitle: "আপনার অর্ডারটি গ্রহণ করা হয়েছে।", rows, tab: "ORDERS", primaryText: "অর্ডার হিস্ট্রি দেখুন" });
  } catch (e) {
    showToast(e?.message || "অর্ডার করতে সমস্যা হয়েছে।");
    if (btn) { btn.disabled = false; btn.textContent = prevText || "Buy Now"; }
  } finally { orderSubmitting = false; }
};

window.parseCleanAmount = (raw) => { const d = toEnDigits(String(raw??"")).replace(/[^\d]/g,"").slice(0,7); return { text: d, value: d ? Number(d) : 0 }; };
window.onAddAmountInput = (raw) => {
  const p = window.parseCleanAmount(raw); state.addAmount = p.text;
  const i = document.getElementById("amAmountInput"); if (i && i.value !== p.text) i.value = p.text;
  const b = document.getElementById("amAmountSubmitBtn"); if (b) b.textContent = p.value >= 10 ? `সাবমিট করুন • ৳${fmtBdt2(p.value)}` : "সাবমিট করুন";
};
window.openAddMoney = () => {
  if (!state.user) return openAuthModal();
  state.addStep = "AMOUNT"; state.addAmount = ""; state.addTrx = ""; state.addInfoMsg = "";
  state.addGwCode = (state.gateways.find((g)=>g.isActive!==false)||{}).code || "bkash"; renderAddMoneyModal();
};
window.goAddMoneyGateway = () => {
  const i = document.getElementById("amAmountInput"), p = window.parseCleanAmount(i ? i.value : state.addAmount);
  state.addAmount = p.text;
  if (!p.value || p.value < 10) return showToast("সর্বনিম্ন ১০ টাকা (৳10) অ্যাড করতে হবে।");
  if (!state.gateways.some((g)=>g.isActive!==false)) return showToast("এই মুহূর্তে কোনো পেমেন্ট মাধ্যম চালু নেই।");
  state.addStep = "GATEWAY"; renderAddMoneyModal();
};
window.onAddTrxInput = (val, col) => { state.addTrx = String(val??""); window.updateVerifyBtn(col); };
window.updateVerifyBtn = (col) => {
  const b = document.getElementById("amVerifyBtn"); if (!b) return;
  const ready = String(state.addTrx||"").trim().length >= 5;
  b.style.background = ready ? col : col+"26"; b.style.color = ready ? "#fff" : col; b.style.boxShadow = ready ? `0 6px 16px ${col}55` : "none";
};
window.renderAddMoneyModal = () => {
  const gws = state.gateways.filter((g)=>g.isActive!==false), amt = window.parseCleanAmount(state.addAmount).value, amtFmt = fmtBdt2(amt), bn = state.addLangBn;
  if (state.addStep === "AMOUNT") {
    const chips = [20,50,100,250,500,1000,2000];
    document.getElementById("modalRoot").innerHTML = `<div class="overlay" onclick="closeModal()"><div class="sheet white" onclick="event.stopPropagation()"><div style="display:flex;justify-content:space-between;align-items:center;"><div><div style="font-weight:800;font-size:17px;">Add Money (টাকা যোগ করুন)</div><div style="font-size:12px;color:var(--purple);font-weight:700;">বর্তমান ব্যালেন্স: ৳${fmtBdt2(state.user.walletBalance)}</div></div><button class="icon-close" onclick="closeModal()">✕</button></div><label style="font-size:13px;font-weight:700;">কত টাকা অ্যাড করতে চান? (সর্বনিম্ন ৳১০)</label><div class="input-wrap"><input id="amAmountInput" inputmode="numeric" placeholder="যেমন: 20, 100, 500" value="${esc(state.addAmount)}" oninput="onAddAmountInput(this.value)"/><span style="padding:0 10px;font-weight:800;color:var(--muted);font-size:13px;">BDT</span></div><div class="quick-chips">${chips.map((c)=>`<button class="chip ${String(state.addAmount)===String(c)?'active':''}" onclick="state.addAmount='${c}';renderAddMoneyModal()">৳${c}</button>`).join("")}</div><button id="amAmountSubmitBtn" class="btn-primary btn-blue" onclick="goAddMoneyGateway()">সাবমিট করুন${amt>=10?` • ৳${amtFmt}`:""}</button></div></div>`;
    return;
  }
  if (state.addStep === "GATEWAY") {
    document.getElementById("modalRoot").innerHTML = `<div class="overlay checkout-bg"><div class="co-shell"><div class="co-card"><div class="co-toolbar"><button class="co-icon-btn" onclick="closeModal()">✕</button><div style="display:flex;gap:6px;"><button class="co-icon-btn" onclick="openHelplineModal()">🎧</button><button class="co-icon-btn" onclick="state.addLangBn=!state.addLangBn;renderAddMoneyModal()">文</button></div></div><div style="display:flex;align-items:center;justify-content:center;gap:10px;margin:18px 0 16px;"><div class="brand-logo" style="width:42px;height:42px;">${appLogoImg()}</div><strong style="font-size:19px;">${esc(appTitle())}</strong></div><div class="co-banner">📱 ${bn?"মোবাইল ব্যাংকিং":"Mobile Banking"}</div><div class="gw-grid" style="margin-top:16px;">${gws.map((g,i)=>`<button class="gw-tile ${gws.length%2===1&&i===gws.length-1?'odd-last':''}" onclick="state.addGwCode='${esc(g.code)}';state.addStep='DETAILS';renderAddMoneyModal()"><div class="gw-accent" style="background:${gwColor(g.code)};"></div><div class="gw-logo-area">${gwLogoMarkup(g.code,g.displayName)}</div><div class="gw-strip">${esc(g.displayName)} ${esc(g.accountType||"")}</div></button>`).join("")}</div><div style="text-align:center;margin:20px 0 6px;"><button style="border:none;background:transparent;color:var(--muted);font-weight:700;cursor:pointer;" onclick="state.addStep='AMOUNT';renderAddMoneyModal()">${bn?"অ্যামাউন্ট পরিবর্তন করুন":"Change Amount"}</button></div><button class="btn-primary btn-soft-blue" onclick="state.addStep='DETAILS';renderAddMoneyModal()">Pay ${amtFmt} BDT</button></div><div style="margin-top:12px;font-size:13px;color:#475569;font-weight:600;">Secured by ${esc(appTitle())}</div></div></div>`;
    return;
  }
  const gw = gws.find((g)=>g.code===state.addGwCode) || gws[0]; if (!gw) return closeModal();
  const col = gwColor(gw.code), bnName = gwBnName(gw.code, gw.displayName), act = gwActionLabel(gw.accountType), ready = String(state.addTrx||"").trim().length >= 5;
  const copyIco = `<svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg>`;
  document.getElementById("modalRoot").innerHTML = `<div class="overlay checkout-bg"><div class="co-shell"><div class="co-card"><div style="display:flex;justify-content:space-between;align-items:center;"><button class="co-icon-btn" onclick="state.addStep='GATEWAY';renderAddMoneyModal()">←</button><button class="co-icon-btn" onclick="state.addLangBn=!state.addLangBn;renderAddMoneyModal()">文</button></div><div style="text-align:center;padding:12px 0 16px;">${gwLogoMarkup(gw.code,gw.displayName)}</div><div class="inst-card" style="background:${col};"><div class="inst-row"><span class="inst-dot"></span><span>${bn?`আপনার ${esc(bnName)} মোবাইল অ্যাপে যান।`:`Open your ${esc(gw.displayName)} app.`}</span></div><div class="inst-row"><span class="inst-dot"></span><span>${bn?`“${act}” নির্বাচন করুন`:`Select “${act}”`}</span></div><div class="inst-row"><span class="inst-dot"></span><span style="flex:1;">${bn?"নম্বর লিখুন:":"Enter number:"} <strong style="font-size:15px;">${esc(gw.accountNumber)}</strong></span><button type="button" class="inst-copy-btn" style="color:${col};" onclick="copyText('${esc(gw.accountNumber)}','নম্বর',this)">${copyIco}</button></div><div class="inst-row"><span class="inst-dot"></span><span style="flex:1;">${bn?"পরিমাণ লিখুন:":"Enter amount:"} <strong style="font-size:15px;">${amtFmt} BDT</strong></span><button type="button" class="inst-copy-btn" style="color:${col};" onclick="copyText('${amtFmt}','পরিমাণ',this)">${copyIco}</button></div><div class="inst-row"><span class="inst-dot"></span><span>${bn?`এখন নিশ্চিত করতে আপনার ${esc(bnName)} পিন লিখুন।`:`Enter your PIN to confirm.`}</span></div><div class="inst-row"><span class="inst-dot"></span><span>${bn?"ট্রানজ্যাকশন আইডি নিচের বক্সে লিখুন এবং যাচাই করুন চাপুন।":"Enter TrxID below and tap Verify."}</span></div></div><div style="font-weight:800;font-size:14.5px;margin:16px 0 8px;">${bn?"ট্রানজ্যাকশন আইডি":"Transaction ID"}</div><div class="input-wrap" style="border-color:${col}66;"><input id="amTrxInput" placeholder="${bn?"ট্রানজ্যাকশন আইডি লিখুন":"Enter Transaction ID"}" value="${esc(state.addTrx)}" oninput="onAddTrxInput(this.value,'${col}')" onchange="onAddTrxInput(this.value,'${col}')" onpaste="setTimeout(()=>onAddTrxInput(this.value,'${col}'),20)"/><button type="button" class="paste-pill" style="background:${col}1f;color:${col};" onclick="pasteInto('amTrxInput')">${bn?"পেস্ট":"Paste"}</button></div><button type="button" id="amVerifyBtn" class="btn-primary" style="margin-top:14px;background:${ready?col:col+'26'};color:${ready?'#fff':col};box-shadow:${ready?'0 6px 16px '+col+'55':'none'};" onclick="submitAddMoney('${esc(gw.code)}')">${bn?"যাচাই করুন":"Verify"}</button></div><div style="margin-top:12px;font-size:13px;color:#475569;font-weight:600;">Secured by ${esc(appTitle())}</div></div></div>`;
};

let addMoneySubmitting = false;
window.submitAddMoney = async (gwCode) => {
  if (addMoneySubmitting) return;
  if (!state.user) { closeModal(); openAuthModal(); return showToast("প্রথমে Sign In করুন।"); }
  const amt = window.parseCleanAmount(state.addAmount).value;
  const trxEl = document.getElementById("amTrxInput"); if (trxEl) state.addTrx = trxEl.value;
  const trx = String(state.addTrx || "").trim().toUpperCase();
  if (amt < 10) return showToast("সর্বনিম্ন ৳10 অ্যাড করতে হবে।");
  if (trx.length < 5) return showToast("সঠিক ট্রানজ্যাকশন আইডি লিখুন বা পেস্ট করুন।");
  if (window._lastTrx === trx && Date.now() - (window._lastTrxAt || 0) < 15000) return showToast("এই ট্রানজ্যাকশন আইডি আগেই সাবমিট করা হয়েছে।");
  const gw = state.gateways.find((g)=>g.code===gwCode) || state.gateways.find((g)=>g.isActive!==false);
  if (!gw) return showToast("পেমেন্ট মাধ্যম পাওয়া যায়নি।");
  const btn = document.getElementById("amVerifyBtn"), prev = btn ? btn.textContent : "";
  addMoneySubmitting = true; if (btn) { btn.disabled = true; btn.textContent = "যাচাই হচ্ছে..."; }
  try {
    const txId = Date.now();
    await setDoc(doc(db, "transactions", String(txId)), { id: txId, userId: Number(state.user.id), userName: state.user.name || state.user.emailOrPhone || "", type: "ADD_MONEY", gateway: gw.displayName, amountBdt: amt, senderNumber: "", trxId: trx, status: "Pending", note: `Pending Admin verification (${gw.displayName})`, createdAt: txId });
    window._lastTrx = trx; window._lastTrxAt = Date.now();
    state.addStep = null; state.addAmount = ""; state.addTrx = "";
    switchTab("TRANSACTIONS");
    window.openSuccessPopup({ title: "রিকোয়েস্ট সফল হয়েছে!", subtitle: "Admin অ্যাপ্রুভ করলে টাকা আপনার ওয়ালেটে যোগ হবে।", rows: [{ label: "Payment Method", value: gw.displayName }, { label: "Amount", value: `৳${fmtBdt2(amt)}`, color: "#15803D" }, { label: "TrxID", value: trx, color: "#6227D2" }, { label: "Status", value: "Pending", color: "#B45309" }], tab: "TRANSACTIONS", primaryText: "হিস্ট্রি দেখুন" });
  } catch (e) {
    showToast("সাবমিট করতে সমস্যা হয়েছে: " + (e?.message || "আবার চেষ্টা করুন।"));
    if (btn) { btn.disabled = false; btn.textContent = prev || "যাচাই করুন"; }
  } finally { addMoneySubmitting = false; }
};

let redeemBusy = false;
window.claimRedeem = async () => {
  if (redeemBusy || !state.user) return;
  const code = (document.getElementById("redeemInput")?.value || "").trim().toUpperCase();
  if (!code) return showToast("কোড লিখুন");
  redeemBusy = true;
  try {
    const codeRef = doc(db, "redeem_codes", code), userRef = doc(db, "users", state.userDocId || state.user._docId), txId = Date.now();
    await runTransaction(db, async (trx) => {
      const cSnap = await trx.get(codeRef); if (!cSnap.exists() || !cSnap.data().isActive) throw new Error("কোডটি সঠিক নয় বা বন্ধ আছে।");
      const c = cSnap.data(); if ((c.usedCount||0) >= (c.maxUses||0)) throw new Error("এই কোডের সীমা শেষ হয়ে গেছে।");
      const uSnap = await trx.get(userRef);
      trx.update(codeRef, { usedCount: Number(c.usedCount||0) + 1 });
      trx.update(userRef, { walletBalance: Number(uSnap.data().walletBalance||0) + Number(c.rewardAmountBdt||0) });
      trx.set(doc(db, "transactions", String(txId)), { id: txId, userId: Number(state.user.id), userName: state.user.name||"", type: "REDEEM", gateway: "Redeem", amountBdt: Number(c.rewardAmountBdt||0), senderNumber: "", trxId: code, status: "Completed", note: c.rewardTitle || `Redeemed ${code}`, createdAt: Date.now() });
    });
    showToast("কোড সফলভাবে রিডিম হয়েছে!"); switchTab("TRANSACTIONS");
  } catch (e) { showToast(e?.message || "রিডিম করতে সমস্যা হয়েছে।"); } finally { redeemBusy = false; }
};

window.openAuthModal = () => {
  const isReg = state.authMode === "REGISTER";
  document.getElementById("modalRoot").innerHTML = `<div class="overlay center" onclick="closeModal()"><div class="popup-card" style="padding:20px;" onclick="event.stopPropagation()"><div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px;"><strong style="font-size:19px;">${isReg?"Create Account":"Sign In"}</strong><button class="icon-close" onclick="closeModal()">✕</button></div><div style="display:flex;flex-direction:column;gap:10px;">${isReg?`<div class="input-wrap"><input id="auName" placeholder="Full Name"/></div><div class="input-wrap"><input id="auPhone" placeholder="Phone Number"/></div>`:""}<div class="input-wrap"><input id="auId" placeholder="${isReg?"Email or Phone":"Email or Phone Number"}"/></div><div class="input-wrap"><input id="auPass" type="password" placeholder="Password"/></div><button type="button" class="btn-primary" id="auBtn" onclick="submitAuth()">${isReg?"Register":"Sign In"}</button><button style="border:none;background:transparent;color:var(--purple);font-weight:700;cursor:pointer;padding:8px;" onclick="state.authMode='${isReg?'SIGNIN':'REGISTER'}';openAuthModal()">${isReg?"আগেই অ্যাকাউন্ট আছে? Sign In":"নতুন অ্যাকাউন্ট তৈরি করুন (Register)"}</button></div></div></div>`;
};
let authBusy = false;
window.submitAuth = async () => {
  if (authBusy) return;
  const id = (document.getElementById("auId")?.value || "").trim(), pass = document.getElementById("auPass")?.value || "";
  if (!id || pass.length < 4) return showToast("সঠিক ইমেইল/নম্বর ও পাসওয়ার্ড দিন।");
  authBusy = true;
  try {
    const pwHash = await hashPassword(pass), docId = sanitizeKey(id);
    if (state.authMode === "REGISTER") {
      const name = (document.getElementById("auName")?.value || "").trim(), phone = (document.getElementById("auPhone")?.value || "").trim();
      if (!name) return showToast("আপনার নাম লিখুন।");
      const ref = doc(db, "users", docId); if ((await getDoc(ref)).exists()) return showToast("এই ইমেইল/নম্বর দিয়ে আগেই অ্যাকাউন্ট আছে।");
      const userObj = { id: Date.now(), name, emailOrPhone: id, phoneNumber: phone, passwordHash: pwHash, role: "USER", walletBalance: 0, isBanned: false, createdAt: Date.now(), avatarBase64: "" };
      await setDoc(ref, userObj); state.userDocId = docId; state.user = { ...userObj, _docId: docId };
      localStorage.setItem("etubd_user_doc_id", docId); closeModal(); renderHeader(); renderMain(); showToast("অ্যাকাউন্ট তৈরি হয়েছে!");
    } else {
      let snap = await getDoc(doc(db, "users", docId)), foundId = docId;
      if (!snap.exists()) { const res = await getDocs(query(collection(db, "users"), where("phoneNumber", "==", id))); if (!res.empty) { snap = res.docs[0]; foundId = snap.id; } }
      if (!snap.exists()) return showToast("অ্যাকাউন্ট পাওয়া যায়নি।");
      const u = snap.data(); if (u.role === "ADMIN") return showToast("অ্যাডমিন অ্যাকাউন্ট শুধু অ্যান্ড্রয়েড অ্যাপের জন্য।");
      if (u.isBanned) return showToast("এই অ্যাকাউন্টটি ব্যান করা হয়েছে।");
      if (u.passwordHash !== pwHash) return showToast("ভুল পাসওয়ার্ড দিয়েছেন।");
      state.userDocId = foundId; state.user = { ...u, walletBalance: Math.max(0, Number(u.walletBalance||0)||0), _docId: foundId };
      localStorage.setItem("etubd_user_doc_id", foundId); closeModal(); renderHeader(); renderMain(); showToast(`স্বাগতম, ${u.name}!`);
    }
  } catch (e) { showToast(e?.message || "সমস্যা হয়েছে।"); } finally { authBusy = false; }
};
window.openProfileModal = () => {
  document.getElementById("modalRoot").innerHTML = `<div class="overlay center" onclick="closeModal()"><div class="popup-card" style="padding:20px;text-align:center;" onclick="event.stopPropagation()"><div class="wallet-avatar" style="width:62px;height:62px;margin:0 auto 10px;font-size:22px;">${state.user.avatarBase64?`<img src="${imgSrc(state.user.avatarBase64)}" alt=""/>`:esc((state.user.name||"U").slice(0,1).toUpperCase())}</div><div style="font-weight:800;font-size:18px;">${esc(state.user.name)}</div><div style="font-size:12.5px;color:var(--muted);margin-bottom:14px;">${esc(state.user.emailOrPhone)}</div><div class="balance-bar" style="margin-bottom:12px;"><span style="font-weight:700;color:var(--muted);">Wallet Balance</span><strong style="color:var(--purple);font-size:18px;">৳${fmtBdt2(state.user.walletBalance)}</strong></div><button class="btn-primary" style="margin-bottom:8px;" onclick="openAddMoney()">+ Add Money</button><button class="paste-pill" style="width:100%;justify-content:center;padding:12px;background:var(--canc-bg);color:var(--canc-fg);" onclick="signOut(true)">Sign Out</button></div></div>`;
};
window.signOut = (t = true) => { state.user = null; state.userDocId = ""; localStorage.removeItem("etubd_user_doc_id"); closeModal(); renderHeader(); renderMain(); if (t) showToast("সাইন আউট করা হয়েছে।"); };

renderHeader(); renderMain(); startListeners();
</script>
</body>
</html>
