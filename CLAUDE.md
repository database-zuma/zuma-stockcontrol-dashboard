# Zuma Control Stock — Agent Context

Standalone view Control Stock (spawned dari `stock-inventory-dashboard`) pakai pattern **Opsi Y** (full-copy + auto-navigate).

## Pattern: full-copy, not surgical

Berbeda dengan 5 dashboard lain (stockbyarea/skusearch/summaryreport/redistribusi/maxstock) yang surgical-extract, 2 repo ini (control stock + inventory core) pakai full-copy karena:
- JS dependency-nya terlalu dalam (~1.400+ baris untuk stockcontrol, ~2.000 buat inventory)
- Butuh data sales detail heavy (~83k records × 3 bulan)
- Risiko bug tinggi kalau surgical

## Patch layer

Di atas copy master file, ada 2 injeksi:

```html
<!-- Before </head> -->
<style id="standalone-overrides">
  body { padding-left: 0 !important; }
  .view-toggle { display: none !important; }
  .dashboard-body { margin-left: 0 !important; }
  .container { max-width: 100% !important; padding: 20px !important; }
  .view-container { display: none; }
  .view-container.active { display: block; }
</style>

<!-- Before </body> -->
<script id="standalone-autoview">
  setTimeout(function(){ switchView('stockcontrol'); }, 400);
</script>
```

## Sync manual

Kalau master ter-update dan mau sync:

```bash
cd /Users/database-zuma/zuma-stockcontrol-dashboard
cp ../stock-inventory-dashboard/dashboard_inventory.html index.html
# Re-apply patches:
python3 -c "
import re
f = 'index.html'
html = open(f).read()
html = re.sub(r'<title>[^<]*</title>', '<title>Zuma Control Stock</title>', html, count=1)
css = '<style id=\"standalone-overrides\">body{padding-left:0!important}.view-toggle{display:none!important}.dashboard-body{margin-left:0!important}.container{max-width:100%!important;padding:20px!important}.view-container{display:none}.view-container.active{display:block}</style>'
js  = '<script id=\"standalone-autoview\">setTimeout(function(){switchView(\"stockcontrol\")},400);</script>'
html = html.replace('</head>', css + '</head>', 1)
html = html.replace('</body>', js + '</body>', 1)
open(f, 'w').write(html)
"
git add -A && git commit -m 'chore: sync from master dashboard_inventory.html' && git push
```

## Key constants (sama seperti master)
- `API_BASE` = `https://srv1346756.hstgr.cloud`
- `API_KEY` = `97d25067-a2ca-44ba-ac5b-61539b627271`
- Deploy: `https://database-zuma.github.io/zuma-stockcontrol-dashboard/`

## Safe edit rules
- **Jangan edit inline di file ini** — edit di master dulu, baru sync ke sini.
- Kalau butuh edit khusus di sini, tambahkan sebagai patch terpisah di bawah `<script id="standalone-autoview">` biar clear mana yang upstream vs local.
