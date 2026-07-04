# DogeTools — SPL Token Launcher on Solana

Clone de doge.tools avec Phantom Wallet réel + création de tokens SPL on-chain.

## Features
- ✅ Phantom & Solflare wallet connect (real)
- ✅ SPL token creation on Solana mainnet
- ✅ Portfolio viewer (real on-chain balances)
- ✅ Add liquidity → redirect Raydium
- ✅ Market maker bot (simulation UI)

## Deploy sur Vercel (30 secondes)

### Option 1 — Drag & Drop (le plus simple)
1. Va sur https://vercel.com → Sign up gratuit
2. Dashboard → "Add New" → "Project"
3. Clique "Upload" ou glisse le dossier `dogetools/`
4. Clique "Deploy"
5. Ton site est live sur `dogetools-xxx.vercel.app`

### Option 2 — Via GitHub (recommandé pour les mises à jour)
1. Crée un repo GitHub : https://github.com/new
2. Upload les fichiers (`index.html` + `vercel.json`)
3. Va sur https://vercel.com → "Import Git Repository"
4. Sélectionne ton repo → Deploy
5. Chaque push GitHub = mise à jour automatique du site

### Option 3 — CLI Vercel
```bash
npm i -g vercel
cd dogetools
vercel
```

## Coûts de déploiement Solana (mainnet)
- Création token : ~0.02 SOL
- + Revoke freeze : +0.01 SOL
- + Revoke mint : +0.01 SOL
- + Revoke metadata : +0.01 SOL

## Stack
- Pure HTML/CSS/JS (zero framework, zero build step)
- @solana/web3.js v1.87.6 (CDN)
- Phantom / Solflare wallet adapter natif
- Raydium pour la liquidité (redirect)
