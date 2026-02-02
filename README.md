# DannStoree
terimakasi sudah berbelanja di toko kami
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DannStoree - Top Up Game</title>
  <meta name="description" content="DannStoree - Top Up Game cepat, aman, murah. Order langsung via WhatsApp." />
  <style>
    :root{
      --bg:#f6f7fb;
      --card:#ffffff;
      --text:#111827;
      --muted:#6b7280;
      --primary:#2563eb;
      --primary2:#1d4ed8;
      --ring: rgba(37,99,235,.25);
      --border:#e5e7eb;
      --shadow: 0 10px 25px rgba(0,0,0,.08);
      --radius:18px;
    }
    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial;
      background: radial-gradient(900px 500px at 20% 0%, rgba(37,99,235,.10), transparent 60%),
                  radial-gradient(900px 500px at 80% 10%, rgba(16,185,129,.10), transparent 60%),
                  var(--bg);
      color:var(--text);
    }
    a{color:inherit;text-decoration:none}
    .wrap{max-width:1100px;margin:0 auto;padding:20px}
    .nav{
      display:flex;align-items:center;justify-content:space-between;
      padding:14px 16px;border:1px solid var(--border);
      background:rgba(255,255,255,.7);
      backdrop-filter: blur(10px);
      border-radius: 999px;
      box-shadow: 0 6px 18px rgba(0,0,0,.05);
      position: sticky; top: 12px; z-index: 50;
    }
    .brand{display:flex;gap:10px;align-items:center;font-weight:800}
    .logo{
      width:38px;height:38px;border-radius:12px;
      background: linear-gradient(135deg, var(--primary), #22c55e);
      box-shadow: 0 10px 18px rgba(37,99,235,.25);
    }
    .navlinks{display:flex;gap:14px;align-items:center}
    .navlinks a{
      padding:10px 12px;border-radius:999px;color:var(--muted);
      border:1px solid transparent;
    }
    .navlinks a:hover{color:var(--text);border-color:var(--border);background:#fff}
    .cta{
      padding:10px 14px;border-radius:999px;
      background:var(--primary); color:#fff; font-weight:700;
      border:1px solid rgba(255,255,255,.35);
      box-shadow: 0 10px 18px rgba(37,99,235,.22);
    }
    .cta:hover{background:var(--primary2)}
    .hero{
      margin-top:22px;
      display:grid;
      grid-template-columns: 1.15fr .85fr;
      gap:18px;
      align-items:stretch;
    }
    .card{
      background: rgba(255,255,255,.75);
      backdrop-filter: blur(10px);
      border:1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding:18px;
    }
    .headline{
      font-size: clamp(26px, 3.2vw, 44px);
      line-height: 1.05;
      margin: 6px 0 10px;
      letter-spacing: -0.02em;
    }
    .sub{
      color:var(--mut
