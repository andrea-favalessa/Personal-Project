# Newsletter Automation

Workflow n8n per il monitoraggio automatico di startup via RSS feed, con estrazione dati AI e generazione di analisi VC.

## Stack
- **n8n** (self-hosted via Docker)
- **Google Sheets** - Database di startup
- **Gmail** - Notifiche email
- **Notion** - Knowledge base con articoli VC
- **Groq API** - LLaMA 3.3 70B per estrazione e generazione articoli

## Workflow Overview
Il workflow monitora 3 feed RSS (tech.eu, Silicon Canals, Tech Funding News), filtra articoli per keywords (manufacturing, industrial, deep tech, ecc.), estrae dati strutturati con AI, salva su Google Sheets, invia email e genera articoli VC full su Notion.

**Polling**: Ogni 4 ore

👉 **Vedi [WORKFLOW.md](WORKFLOW.md) per la documentazione completa**

## Setup Locale

### Prerequisiti
- Docker installato
- API keys per: Groq, Google Cloud, Notion
- Database Notion creato
- Spreadsheet Google preparato

### Passi di installazione

1. **Crea il volume Docker**
   ```bash
   docker volume create n8n_data
   ```

2. **Avvia n8n**
   ```bash
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
   ```

3. **Apri n8n**
   - Vai a `http://localhost:5678`
   - Completa il setup iniziale

4. **Importa il workflow**
   - Clicca su "Import"
   - Carica il file `workflows/newsletter-automation.json`

5. **Configura le credenziali**
   - **Google Sheets OAuth2**: Autorizza l'accesso a Sheets e Drive
   - **Gmail OAuth2**: Autorizza l'invio di email
   - **Notion API**: Inserisci il token di integrazione
   - **Groq API**: Inserisci l'API key

6. **Aggiorna gli ID nel workflow**
   - Google Sheets document ID
   - Notion database ID
   - Email recipient address

7. **Testa il workflow**
   - Esegui manualmente prima di abilitare la pianificazione

## Configurazione Dettagliata

### Google Cloud Setup
1. Crea un nuovo progetto in Google Cloud Console
2. Abilita: Sheets API, Gmail API, Drive API
3. Crea OAuth2 credentials (tipo: Web application)
4. Aggiungi `http://localhost:5678/rest/oauth2/callback` come redirect URI
5. In n8n, autorizza quando richiesto

### Notion Setup
1. Vai a https://www.notion.com/my-integrations
2. Crea una nuova integrazione
3. Copia il token
4. Nel tuo workspace Notion, condividi il database con l'integrazione
5. Inserisci il database ID e token in n8n

### Groq Setup
1. Registrati su https://console.groq.com
2. Copia l'API key
3. Inserisci in n8n come Authorization header: `Bearer gsk_...`

## File Structure
```
n8n-newsletter/
├── README.md                              # Questo file
├── WORKFLOW.md                            # Documentazione dettagliata del workflow
└── workflows/
    └── newsletter-automation.json         # n8n workflow completo
```

## Data Flow
```
RSS Feeds → Filter → Duplicate Check → AI Extraction (Groq)
                         ↓
                    Google Sheets + Email + Notion
                         ↓
                    AI Article Generation (Groq)
                         ↓
                    Notion Publishing
```

## Customization

### Modificare i feed RSS
Aggiungi o rimuovi feed RSS dai nodi trigger iniziali.

### Modificare le keywords
Nel nodo "Filter", aggiungi/rimuovi le condizioni di ricerca.

### Cambiare recipient email
Nel nodo "Send a message", aggiorna l'indirizzo email.

### Adattare il prompt VC
Nel secondo HTTP Request (Groq), modifica il system prompt e le istruzioni per generare articoli con stile diverso.

## Troubleshooting

| Problema | Soluzione |
|----------|-----------|
| "Credenziali scadute" | Rivedi le OAuth2 credentials in n8n |
| "Database non trovato" | Verifica il Notion database ID e permissions |
| "Rate limit Groq" | Aumenta l'intervallo tra polling o aggiorna il piano |
| "Duplicati non rilevati" | Verifica che Google Sheets abbia la colonna `link` |

## Note Importanti
- **Groq API**: Monitorare i limiti di utilizzo
- **Google OAuth**: Ricorda che le credenziali scadono; riaurorizza regolarmente
- **Notion**: Se cambi la struttura del database, aggiorna i field mapping nel nodo Notion
- **Backup**: Salva regolarmente i workflow e le tue credenziali

## License
MIT
