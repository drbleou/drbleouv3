# Dr Bleou Hybrid â€“ Trading Dashboard (Streamlit)

**Stack**: Streamlit + Plotly + ccxt + ta + SQLite  
**Modes**: Paper Trading (par dÃ©faut) â€¢ Live (Bitget Futures, si clÃ©s API fournies)  
**SÃ©curitÃ©**: Authentification (username/password), chiffrement des clÃ©s API (Fernet), sessions persistantes  
**OAuth**: Optionnel "Sign in with Google" via `streamlit-oauth`

---

## 1) DÃ©ploiement rapide (100% gratuit) â€“ Streamlit Community Cloud

1. **TÃ©lÃ©chargez cet archive** puis **uploadez** le dossier dans un **nouveau repo GitHub**.
2. Allez sur **streamlit.io â†’ Community Cloud** et connectez votre GitHub.
3. **Deploy a new app** â†’ SÃ©lectionnez votre repo â†’ main branch â†’ `streamlit_app.py` en entrypoint.
4. Ouvrez lâ€™onglet **Secrets** de lâ€™app (ðŸ“œ) et collez quelque chose comme :
   ```toml
   APP_SECRET_KEY="change-me"
   # (facultatif si live)
   BITGET_API_KEY="..."
   BITGET_API_SECRET="..."
   BITGET_API_PASSPHRASE="..."
   # (facultatif si Google OAuth)
   GOOGLE_CLIENT_ID="..."
   GOOGLE_CLIENT_SECRET="..."
   GOOGLE_REDIRECT_URI="https://<votre-app>/"
   ```
5. Cliquez **Deploy**. Lâ€™app dÃ©marre en mode **Paper Trading** si aucune clÃ© API nâ€™est fournie.

**Notes**  
- Le stockage SQLite est persistant **sur Streamlit Cloud** (liÃ© au repo).  
- Sans clÃ©s, aucune transaction rÃ©elle nâ€™est passÃ©e ; tout reste en mode **Backtest / Paper**.

---

## 2) DÃ©ploiement alternatif (gratuit) â€“ Render

1. CrÃ©ez un repo GitHub avec ce projet.  
2. Sur **render.com**, crÃ©ez un **Web Service** :
   - Runtime: Python 3.11
   - Build: `pip install -r requirements.txt`
   - Start: `streamlit run streamlit_app.py --server.port $PORT --server.address 0.0.0.0`
3. Ajoutez les **Environment Variables** (mÃªmes clÃ©s que dans Streamlit Secrets).  
4. DÃ©ployez.

---

## 3) Comptes & SÃ©curitÃ©

- **Auth**: Ã©cran de **login local** (username/password par dÃ©faut `admin`/`admin` Ã  modifier dans `auth_config.yaml`).  
- **Google OAuth** (optionnel): activez-le en renseignant les variables et en cochant la case "Google Login" dans **ParamÃ¨tres**.  
- **ClÃ©s API Bitget**: stockÃ©es chiffrÃ©es (Fernet) si vous fournissez un **mot de passe maÃ®tre** aprÃ¨s login. Sans mot de passe maÃ®tre, les clÃ©s ne sont **jamais** Ã©crites.

---

## 4) Univers de MarchÃ©s

Par dÃ©faut, 20 paires **USDT Perp** (Bitget) :

- Tier A (>$200): BTCUSDT, ETHUSDT, BNBUSDT, SOLUSDT, XRPUSDT  
- Tier B ($100â€“$50): ADAUSDT, DOGEUSDT, AVAXUSDT, MATICUSDT, DOTUSDT  
- Tier C ($50â€“$1): LINKUSDT, ATOMUSDT, LTCUSDT, TRXUSDT, FILUSDT  
- Tier D (<$1): SHIBUSDT, PEPEUSDT, SUIUSDT, ARBUSDT, OPUSDT

Vous pouvez les modifier dans **ParamÃ¨tres â†’ Univers**.

---

## 5) FonctionnalitÃ©s

- **Dashboard** temps rÃ©el: positions paper/live, PnL, courbes equity, mÃ©triques (Sharpe/Sortino, MaxDD).  
- **StratÃ©gies**: EMA(50/100), RSI(14), MACD(12,26,9), Bollinger(20,2), OBV + Volume.  
- **EntrÃ©es** (Long):  
  - EMA50 > EMA100, RSI sort de survente (â†‘30), MACD croisement haussier, touche Bollinger basse avec expansion, volume en hausse.  
- **EntrÃ©es** (Short):  
  - EMA50 < EMA100, RSI sort de surachat (â†“70), MACD croisement baissier, touche Bollinger haute, divergence volume baissiÃ¨re.  
- **Sorties intelligentes**: retournement RSI/MACD, cassure S/R, baisse volume, heures de frais Ã©levÃ©es, signaux de risque.  
- **Risque**: SL 2% (ou 4Ã—ATR), TP en scaling (20â€“30% puis 60â€“80%), levier 5â€“15Ã— (live), position max 10% capital.  
- **Backtests** 1+ an, rÃ©gimes bull/bear/sideways, mÃ©triques complÃ¨tes.

---

## 6) Lancer en local

```bash
python -m venv .venv && source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r requirements.txt
streamlit run streamlit_app.py
```

---

## 7) Mentions

- Ce projet est un **gabarit Ã©ducatif**. Le trading comporte des **risques Ã©levÃ©s**. Utilisez le mode Paper et testez avant tout usage rÃ©el.
# Dr Bleou Hybrid â€“ Pro v2

## SÃ©curitÃ© (IMPORTANT)
- **Ne jamais** committer vos clÃ©s Bitget sur Git.
- Utilisez les **Secrets** (Streamlit) ou **Variables dâ€™environnement** (Render).
- **Activez le chiffrement local** (mot de passe maÃ®tre) avant de stocker dans SQLite.
- **Supprimez lâ€™utilisateur par dÃ©faut** dans `auth_config.yaml` et crÃ©ez le vÃ´tre.

## NouveautÃ©s v2
- EMA200, ADX, WaveTrend
- Divergences rÃ©elles (RSI & MACD vs prix)
- Alertes **Telegram** (BOT_TOKEN + CHAT_ID)
- Mode **Portefeuille multi-stratÃ©gies** avec sizing par **corrÃ©lation**
- **Filtre session US** 09:00â€“15:00 UTC (activÃ© par dÃ©faut)
# Dr Bleou Hybrid â€“ Pro v3

### NouveautÃ©s
- ðŸ”” **Alertes conditionnelles**: Drawdown, proximitÃ© liquidation, marge disponible basse, fenÃªtres de **frais Ã©levÃ©s** (configurables).
- ðŸ§  **Nouvelles stratÃ©gies**: `Momentum/Breakout` et `Mean-Revert`.
- ðŸ¤– **Order Router Portefeuille**: combine les stratÃ©gies, calcule des poids par corrÃ©lation et **envoie** les ordres (live).
- ðŸ“² **Confirmations Telegram**: messages pour exÃ©cutions live avec **rÃ©cap PnL**.

**IMPORTANT SÃ‰CURITÃ‰**: Ne commitez pas vos clÃ©s, utilisez Secrets/ENV, supprimez lâ€™utilisateur par dÃ©faut, et activez le chiffrement local avant tout stockage.
