# 6amico.com — Setup Locale Step-by-Step

Guida completa per ricreare l'applicazione 6amico.com sul tuo computer locale.

---

## 📋 Prerequisiti

Software da installare prima di iniziare:

| Tool | Versione consigliata | Link |
|------|---------------------|------|
| **Node.js** | 18.x o 20.x LTS | https://nodejs.org |
| **Yarn** | 1.22+ | `npm install -g yarn` |
| **Python** | 3.11.x | https://python.org |
| **MongoDB Community** | 7.x | https://www.mongodb.com/try/download/community |
| **Git** | qualsiasi | https://git-scm.com |

> **Importante**: non usare `npm` per il frontend. Usa **yarn** (il progetto è strutturato con `yarn.lock`).

---

## 1️⃣ MongoDB — Setup

### Installazione + avvio
**Mac (Homebrew)**:
```bash
brew tap mongodb/brew
brew install mongodb-community@7.0
brew services start mongodb-community@7.0
```

**Linux (Ubuntu/Debian)**:
```bash
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
sudo apt update && sudo apt install -y mongodb-org
sudo systemctl start mongod
```

**Windows**: usa l'installer ufficiale dal sito MongoDB, seleziona "Run as Network Service".

### Verifica che gira
```bash
mongosh
# Dovresti vedere il prompt > test
> show dbs
> exit
```

### Restore dei dati 6amico
Lo ZIP contiene la cartella `mongo_dump_6amico/` con 56 file JSON (tutti i comuni, frazioni, monumenti, parrocchie, eventi, ecc. — 115.874 documenti totali).

```bash
# Dalla root dello ZIP estratto:
cd mongo_dump_6amico
mongosh
> use 6amico_db
> exit

# Per ogni file JSON, importa nella collection corrispondente:
mongoimport --db 6amico_db --collection villages --file villages.json --jsonArray
mongoimport --db 6amico_db --collection comuni --file comuni.json --jsonArray
mongoimport --db 6amico_db --collection frazioni --file frazioni.json --jsonArray
mongoimport --db 6amico_db --collection monuments --file monuments.json --jsonArray
mongoimport --db 6amico_db --collection parishes --file parishes.json --jsonArray
mongoimport --db 6amico_db --collection liturgical_events --file liturgical_events.json --jsonArray
mongoimport --db 6amico_db --collection accounts --file accounts.json --jsonArray
mongoimport --db 6amico_db --collection users --file users.json --jsonArray
mongoimport --db 6amico_db --collection events --file events.json --jsonArray
mongoimport --db 6amico_db --collection merchants --file merchants.json --jsonArray
mongoimport --db 6amico_db --collection products --file products.json --jsonArray
mongoimport --db 6amico_db --collection flipbooks --file flipbooks.json --jsonArray
mongoimport --db 6amico_db --collection avvisi --file avvisi.json --jsonArray
mongoimport --db 6amico_db --collection world_cities --file world_cities.json --jsonArray
# … e così via per le altre 42 collections

# OPPURE script batch unico (Linux/Mac):
for f in *.json; do
  col=$(basename "$f" .json)
  mongoimport --db 6amico_db --collection "$col" --file "$f" --jsonArray
done
```

---

## 2️⃣ Backend FastAPI — Setup

### Crea ambiente Python
```bash
cd 6amico-sorgente/backend
python3 -m venv venv
source venv/bin/activate          # Mac/Linux
# venv\Scripts\activate           # Windows
pip install --upgrade pip
```

### Installa dipendenze
```bash
pip install -r requirements.txt
pip install emergentintegrations --extra-index-url https://d33sy5i8bnduwe.cloudfront.net/simple/
```

### Configura .env
Il file `backend/.env` è già incluso nello ZIP — controlla che contenga i valori delle tue chiavi API.

⚠️ **Sostituisci** la `MONGO_URL` con quella locale:
```env
MONGO_URL=mongodb://localhost:27017
DB_NAME=6amico_db
```

(le altre chiavi STRIPE/RESEND/EMERGENT_LLM possono rimanere uguali alla produzione)

### Avvia il backend
```bash
# Da /backend con venv attivo:
uvicorn server:app --reload --host 0.0.0.0 --port 8001
```

Verifica con browser su `http://localhost:8001/api/` (dovresti vedere `{"message":"6amico API up"}`).

---

## 3️⃣ Frontend React — Setup

### Installa dipendenze
```bash
cd 6amico-sorgente/frontend
yarn install
```

> Questo richiede ~3-5 minuti la prima volta.

### Configura .env
Crea `frontend/.env` con questo contenuto:
```env
REACT_APP_BACKEND_URL=http://localhost:8001
```

### Avvia il frontend
```bash
yarn start
```

Si apre automaticamente sul browser: `http://localhost:3000`

---

## 4️⃣ Verifica funzionamento

| Endpoint | URL | Cosa devi vedere |
|----------|-----|------------------|
| Home pubblica | http://localhost:3000 | Hero "Il social del territorio italiano" |
| Comune Campli | http://localhost:3000/comune/campli | Pro Loco Quick View + Sagra Porchetta |
| Parrocchie | http://localhost:3000/parrocchie | 12 parrocchie listate |
| Admin | http://localhost:3000/admin | Login form |
| API health | http://localhost:8001/api/ | JSON `{"message":"…"}` |

### Login admin locale
- Password Bearer: `6amico-Admin-A8hK3p`
- Oppure dalla pagina `/admin` con la stessa password

---

## 5️⃣ Foto e media

La cartella `backend/uploads/` è inclusa nello ZIP. Contiene tutte le foto caricate:
- `admin/` — foto caricate dal pannello (Hero comuni, gallery, monumenti)
- `flipbooks/` — PDF dei libri sfogliabili
- `wall/{user_id}/` — foto bacheca utenti

Le foto sono già **watermarked** "6AMICO Certified". I path nei record DB puntano già a `/api/uploads/...` quindi appena copi la cartella tutto funziona automaticamente.

---

## 6️⃣ Comuni Featured (Wave 1)

Dopo il restore Mongo questi 4 comuni sono attivi su `/comuni`:

| Slug | Comune | Frazioni | Monumenti |
|------|--------|----------|-----------|
| `campli` | Campli (TE) | 48 | 21+ |
| `mosciano-sant-angelo` | Mosciano Sant'Angelo (TE) | 12+ | molti |
| `crognaleto` | Crognaleto (TE) | molte | — |
| `castiglione-messer-raimondo` | Castiglione Messer Raimondo (TE) | molte | — |

Le altre **7.900+** comuni italiani sono in `comuni` (database completo italiano) ma non featured.

---

## 7️⃣ Troubleshooting comune

**Errore "Cannot connect to MongoDB"**:
- Verifica che mongod sia in esecuzione: `brew services list` / `systemctl status mongod`
- Controlla che la `MONGO_URL` in `backend/.env` sia `mongodb://localhost:27017`

**Errore "EMERGENT_LLM_KEY not found"**:
- Le funzioni AI (traduzioni, AI Fill) richiedono questa chiave. Senza, le funzioni AI non vanno ma il resto del sito funziona normalmente.

**Frontend non si compila**:
- `rm -rf node_modules yarn.lock && yarn install`
- Verifica versione Node: `node --version` (deve essere 18+ o 20+)

**Stripe checkout fallisce**:
- Le chiavi `STRIPE_API_KEY` nel .env sono di test (`sk_test_...`). Per pagamenti reali serve `sk_live_...`

---

## 📞 Note finali

- Il file `.env` contiene chiavi sensibili — **mai committarlo in repo pubblici**
- Per backup periodici dei dati: `mongodump --db 6amico_db --out ./backup-$(date +%Y%m%d)`
- Per push del codice su GitHub usa la feature "Save to GitHub" sulla piattaforma Emergent (gestisce token automaticamente)

Buon lavoro con 6amico.com! 🇮🇹⛪🏛️
