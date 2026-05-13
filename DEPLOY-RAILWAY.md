# 🚀 Deploy 6amico su Railway — Guida passo-passo

Questa guida ti porta dal repository GitHub al sito live su Railway.

---

## Prerequisiti
- ✅ Codice già caricato su GitHub: https://github.com/6amico/6amico-v2
- 📝 Account Railway gratuito: https://railway.app (login con GitHub)
- 📝 Database MongoDB cloud (gratis): https://www.mongodb.com/atlas

---

## Passo 1 — Crea il database MongoDB Atlas (gratis)

1. Vai su https://www.mongodb.com/atlas → "Try Free"
2. Registrati con email (o Google)
3. Quando ti chiede di creare un cluster:
   - Scegli **"M0 Free"** (gratis per sempre, 512MB — più che sufficiente)
   - Provider: **AWS**
   - Region: **Frankfurt (eu-central-1)** o **Milan** (più veloce dall'Italia)
   - Cluster name: `6amico`
   - Clicca "Create"
4. **Security → Quickstart:**
   - Username: `6amico`
   - Password: clicca "Autogenerate Secure Password" e **COPIALA IN UN FILE DI TESTO**
   - Clicca "Create User"
5. **Network Access:**
   - "Add IP Address" → scegli **"Allow Access From Anywhere"** (`0.0.0.0/0`) → Confirm
6. **Connect → Drivers:**
   - Copia la stringa di connessione (es: `mongodb+srv://6amico:<password>@6amico.xxxxx.mongodb.net/`)
   - Sostituisci `<password>` con la password copiata prima
   - **Salvala in un file di testo** — ti servirà tra poco

---

## Passo 2 — Deploy Backend su Railway

1. Vai su https://railway.app → "Start a New Project"
2. Scegli **"Deploy from GitHub repo"** → autorizza Railway ad accedere al tuo account
3. Seleziona il repo **`6amico/6amico-v2`**
4. Railway rileverà due cartelle. Clicca sul servizio creato → **Settings:**
   - **Service Name:** `backend`
   - **Root Directory:** `/backend`
   - **Build Command:** `pip install -r requirements.txt` (dovrebbe essere auto-rilevato)
   - **Start Command:** `uvicorn server:app --host 0.0.0.0 --port $PORT`
5. Tab **Variables** → aggiungi queste variabili (una per una):

   ```
   MONGO_URL = <la stringa connessione MongoDB Atlas copiata prima>
   DB_NAME = amico_db
   ADMIN_PASSWORD = 6amico-Admin-A8hK3p
   EMERGENT_LLM_KEY = <la tua chiave Emergent Universal Key>
   PUBLIC_BASE_URL = https://www.6amico.com
   CORS_ORIGINS = *
   ```

6. Tab **Settings → Networking → "Generate Domain"**
   - Railway ti darà un URL tipo: `backend-production-xxxx.up.railway.app`
   - **COPIALO** — ti serve per il frontend

7. Railway inizia il build. Aspetta ~3 minuti. Quando vedi "Success" il backend è live.
8. Test veloce: apri `https://backend-production-xxxx.up.railway.app/api/comuni?limit=1` nel browser. Se vedi JSON con un comune, funziona! 🎉

---

## Passo 3 — Deploy Frontend su Railway

1. Nello stesso progetto Railway → **"+ New" → "GitHub Repo"** → stesso repo `6amico/6amico-v2`
2. Service Name: `frontend`
3. **Settings:**
   - **Root Directory:** `/frontend`
   - **Build Command:** `yarn install && yarn build`
   - **Start Command:** `npx serve -s build -l $PORT`
4. Tab **Variables:**

   ```
   REACT_APP_BACKEND_URL = https://backend-production-xxxx.up.railway.app
   ```
   (metti l'URL del backend copiato al passo 2.6)

5. Tab **Settings → Networking → "Generate Domain"**
   - Railway ti darà un URL tipo: `frontend-production-yyyy.up.railway.app`
6. Aspetta il build (~5 minuti il primo). Apri l'URL: dovresti vedere 6amico live! 🎉

---

## Passo 4 — Seed del database (primo avvio)

La prima volta il database è vuoto. Per popolarlo:

1. Apri: `https://backend-production-xxxx.up.railway.app/api/seed` (POST request)
   - Usa il Terminal del browser (F12 → Console):
   ```js
   fetch('https://backend-production-xxxx.up.railway.app/api/seed', {method:'POST'}).then(r=>r.json()).then(console.log)
   ```
2. Aspetta 30 secondi. Vedrai i comuni e le frazioni popolati.
3. Ricarica il frontend → Borghi e contenuti visibili.

---

## Passo 5 — Configura il dominio www.6amico.com

### Su Railway (frontend):
1. Servizio `frontend` → **Settings → Networking → Custom Domain**
2. Inserisci: `www.6amico.com`
3. Railway ti darà un valore CNAME tipo: `frontend-production-yyyy.up.railway.app`

### Su TopHost (pannello DNS):
1. Login TopHost → DNS del dominio `6amico.com`
2. Modifica record CNAME `www` → punta a `frontend-production-yyyy.up.railway.app`
3. Aggiungi record A `old` → IP del tuo server WordPress attuale (per mantenere online il vecchio sito su `old.6amico.com`)
4. Salva. Propagazione DNS: 15 minuti - 2 ore.

---

## ❓ Problemi comuni

| Problema | Soluzione |
|---|---|
| Backend crasha con "mongo connection error" | Controlla `MONGO_URL` in Variables, deve includere la password |
| Frontend mostra pagina bianca | Controlla `REACT_APP_BACKEND_URL` in Variables, deve puntare al backend Railway |
| Chatbot non risponde | Verifica `EMERGENT_LLM_KEY` e che ci sia credito |
| Admin login non funziona | `ADMIN_PASSWORD` deve essere esattamente `6amico-Admin-A8hK3p` |
| CORS error in browser | `CORS_ORIGINS = *` in Variables del backend |

---

## 💰 Costi

- **Railway:** $5/mese gratis (hobby plan) — coprono ~500 ore di uptime, sufficienti per backend + frontend
- **MongoDB Atlas M0:** gratis per sempre, 512MB
- **Totale:** ~$0/mese finché il traffico è basso. Se crescete: ~$10-20/mese.

---

Se qualcosa non va, scrivimi con lo screenshot dell'errore e lo risolviamo insieme!
