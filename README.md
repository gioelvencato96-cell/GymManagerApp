# GymManager Coach Suite

Applicazione desktop in Python/Tkinter per coach di fitness, powerlifting e bodybuilding.

## Funzionalita principali

- gestione coach con login e reset password via email
- gestione atleti e anagrafica
- invio questionario anamnestico via email
- gestione programmi di allenamento
- libreria esercizi
- check-in e monitoraggio progressi
- storico allenamenti

## Struttura repository

```text
GymManagerApp/
├── data/
│   ├── gym_data.json           # dati locali runtime, ignorati da git
│   └── raw/                    # file Excel grezzi, ignorati da git
├── legacy/
│   └── gym_manager_old.py
├── scripts/
│   ├── analyze_excel.py
│   └── create_anamnesi_form.gs
├── src/
│   └── gym_manager_app/
│       ├── app.py
│       └── config/
│           ├── app_config.py
│           └── email_config.py
├── main.py
├── requirements.txt
└── README.md
```

## Setup

1. Crea e attiva un ambiente virtuale Python.
2. Installa le dipendenze:

```bash
pip install -r requirements.txt
```

3. Configura il mittente applicazione in `src/gym_manager_app/config/app_config.py`.
4. Configura SMTP in `src/gym_manager_app/config/email_config.py`.

## Avvio

```bash
python main.py
```

## API atleta mobile

Questo repository ora include uno scaffold backend minimale per una futura app atleta iOS/Android.

### Cosa espone

- login atleta via email + data di nascita
- profilo atleta corrente
- questionario anamnesi sincronizzato
- programma assegnato all'atleta

### Avvio API

```bash
pip install -r requirements.txt
python api_main.py
```

Oppure:

```bash
pip install -e .
gym-manager-api
```

### Endpoint principali

- `POST /api/mobile/auth/login`
- `GET /api/mobile/me`
- `GET /api/mobile/questionnaire`
- `GET /api/mobile/program`
- `POST /api/mobile/auth/logout`

### Nota architetturale

Questo e solo il backend iniziale. Per pubblicare davvero su App Store o Google Play serve ancora una app mobile client che consumi questi endpoint.

## App atleta mobile

Il repository include uno scaffold Expo in `mobile_app/` che consente all'atleta di:

- accedere con email + data di nascita
- vedere il questionario anamnesi sincronizzato
- vedere il programma di allenamento assegnato

### Avvio locale

1. Avvia il backend:

```bash
python api_main.py
```

2. Avvia l'app mobile:

```bash
cd mobile_app
npm install
npm start
```

3. Apri Expo Go su telefono e scansiona il QR code mostrato nel terminale.

### Rete locale

Se usi un telefono reale, il backend deve essere raggiungibile sull'IP LAN del PC. Nell'app mobile il valore iniziale e configurato su `http://192.168.1.53:8000` e puo essere modificato dalla schermata di login atleta.

## PWA atleta (gratis)

E disponibile anche una versione PWA (Progressive Web App) senza App Store/Play Store, installabile da browser su iOS e Android.

### Avvio PWA

1. Avvia il backend:

```bash
python api_main.py
```

2. Apri nel browser il link:

```text
http://127.0.0.1:8000/pwa/
```

3. Per accesso da telefono in rete locale usa:

```text
http://IP_DEL_PC:8000/pwa/
```

4. Per accesso remoto usa URL HTTPS pubblico (es. ngrok) e apri:

```text
https://TUO-DOMINIO/pwa/
```

### Installazione sul telefono

- iOS (Safari): Condividi -> Aggiungi a schermata Home
- Android (Chrome): menu -> Installa app / Aggiungi a schermata Home

### Invito atleta via email

Puoi inviare direttamente il link PWA all'atleta. E supportato anche un link con parametri precompilati:

```text
https://TUO-DOMINIO/pwa/?email=atleta@example.com&api=https://TUO-DOMINIO
```

L'atleta apre il link, fa login con email + data di nascita e visualizza questionario e programma.

## Configurazione email

- `src/gym_manager_app/config/app_config.py`: nome e indirizzo email mittente dell'app
- `src/gym_manager_app/config/email_config.py`: host, porta, username, password e TLS SMTP

### Setup credenziali SMTP

1. Copia il file di esempio:
   ```bash
   cp src/gym_manager_app/config/email_config.example.py src/gym_manager_app/config/email_config.py
   ```

2. Modifica `email_config.py` con le credenziali reali del tuo server SMTP.

3. **Importante**: `email_config.py` è ignorato da git, non sarà mai committato.

## Google Form anamnesi

L'app puo importare automaticamente le risposte del Google Form nella sezione `Questionario Anamnesi`.

### Flusso supportato

1. L'atleta compila il Google Form.
2. Un Google Apps Script espone le risposte come JSON.
3. GymManager sincronizza quelle risposte e le salva nel file dati locale.

### Setup sincronizzazione

1. Apri `scripts/create_anamnesi_form.gs` in Google Apps Script.
2. Esegui `createGymManagerAnamnesiForm()` una volta per creare form e foglio risposte.
3. Distribuisci lo script come `Web app` con accesso in lettura.
4. Copia l'URL finale `/exec` della web app.
5. In GymManager apri `Questionario Anamnesi` e usa `Configura Sync` per salvare quell'URL.
6. Da quel momento puoi usare `Sincronizza Google Form`, oppure aprire la sezione per aggiornare automaticamente i dati.

### Requisito importante

L'email raccolta dal Google Form deve corrispondere all'email salvata nell'atleta dentro GymManager, altrimenti la risposta viene saltata.

## Note GitHub

- `data/gym_data.json` e i file Excel in `data/raw/` sono ignorati da git
- `src/gym_manager_app/config/email_config.py` è ignorato da git per proteggere le credenziali
- il file di esempio (`email_config.example.py`) è tracciato e serve come template
"# GymManagerApp" 
