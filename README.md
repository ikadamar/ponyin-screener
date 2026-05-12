# Ponyin Screener — Solana Trading Intel

Screener token Solana real-time terinspirasi dari [ponyin.id](https://ponyin.id). Data dari DexScreener API.

## Fitur
- 📊 **Real-time data** — auto-refresh setiap 30 detik
- 🎯 **Market Cap Tier** — NANO / MICRO / SMALL / MID / LARGE
- ⚠️ **Bundle Detection** — deteksi token dengan pola bundled launch
- 👥 **Cabal Detection** — deteksi coordinated wallet buys
- ⚡ **Boosted Tokens** — token dengan DexScreener boost aktif
- 🔍 **Filter** — search, tier filter, bundle/cabal only
- 📈 **Sort** — klik header kolom untuk sort (mcap, volume, change, dll)
- 3 Tab: **Trending**, **New Pairs**, **Boosted**

## Deploy ke Vercel

### Cara 1: Via Vercel CLI
```bash
npm i -g vercel
vercel login
vercel --prod
```

### Cara 2: Via GitHub + Vercel Dashboard
1. Push project ke GitHub
2. Buka [vercel.com](https://vercel.com) → New Project
3. Import repo → Deploy (tanpa perlu config apapun)

### Cara 3: Drag & Drop (paling mudah)
1. Build dulu: `npm run build`
2. Buka [vercel.com/new](https://vercel.com/new)
3. Drag folder project ke Vercel

## Local Development
```bash
npm install
npm run dev
# Buka http://localhost:3000
```

## Catatan
- Bundle & Cabal detection bersifat **heuristik** (bukan on-chain scan sungguhan)
- Data dari DexScreener public API (rate limit berlaku)
- DYOR sebelum trading
