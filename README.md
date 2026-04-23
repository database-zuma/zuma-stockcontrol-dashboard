# Zuma Control Stock

Standalone dashboard Control Stock (Retail + Online) — landing langsung di view stockcontrol dari master dashboard.

## URL
- Production: https://database-zuma.github.io/zuma-stockcontrol-dashboard/

## Approach: full-copy (Opsi Y)

Karena view ini paling kompleks (~1.400 baris JS + butuh sales detail data ~83k records), repo ini pakai **full-copy** dari `dashboard_inventory.html` master + patch kecil:
- CSS inject: sidebar di-hide, container full width
- JS inject: auto-navigate ke `switchView('stockcontrol')` saat load
- `<title>` ganti ke "Zuma Control Stock"

## Features (full dari master)
- Control Stock Retail: kode_kecil view + SKU view, pivot per store per bulan
- Control Stock Online: sama tapi untuk online-bali/jakarta
- Filter area, store, series, tier
- Export Excel multi-sheet
- Semua sub-fitur master tetap jalan 100%

## Trade-off
- File size ~1.2MB (besar tapi cached setelah 1x load)
- Load time sama dengan master (10 endpoint + phase 2 sales detail per bulan)

## API endpoints used
Semua 10 endpoint master: `/api/stock`, `/api/stores`, `/api/store-areas`, `/api/max-stock`, `/api/sales/aggregate`, `/api/targets`, `/api/assortment`, `/api/sales/aggregate-online`, `/api/stock/consignment`, `/api/kodemix-lookup` — plus `/api/sales/detail?from=&to=` per bulan.

## Sync dari master
Kalau master `dashboard_inventory.html` ter-update, sync manual:
```bash
cp /Users/database-zuma/stock-inventory-dashboard/dashboard_inventory.html /Users/database-zuma/zuma-stockcontrol-dashboard/index.html
# Lalu apply ulang patch (title + CSS/JS inject) — lihat CLAUDE.md
```
