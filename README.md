# Gilly's

Gilly's è un **meta-harness** desktop per macOS e Windows costruito attorno a un'idea semplice: **le schede**. Come le interfacce grafiche hanno cambiato i sistemi operativi rispetto alla sola riga di comando, Gilly's raccoglie in un unico spazio tutto quello che serve per capire, sviluppare e fare pratica, lavorando direttamente dal tuo PC.

Uso l'AI fin dai primi GPT, da quando andavo a scuola. Usandola tutti i giorni per anni mi sono scontrato con due frustrazioni fisse:

1. **Le interfacce restavano chiuse in una finestra di testo.** Prima solo la chat nella sandbox web del provider, poi gli harness da terminale o da editor: più potenti, ma comunque bloccati su un flusso lineare. Per farli lavorare bene dovevo costruirmi skill, comandi personalizzati e giri di file a mano.
2. **Anche così restavano sempre troppe app separate.** Chat, lavagna, editor, terminale, PDF e browser incastrati su uno schermo piccolo, ognuno con interfacce, scorciatoie e font diversi. Troppa confusione e troppe energie sprecate sull'attrito invece che su quello che stai facendo.

Gilly's è l'ambiente che avrei voluto avere: uno spazio infinito pronto ad accogliere le tue idee, dove tu pensi, parli o scrivi codice, e l'AI orchestra le schede giuste sul momento.

Il resto di questo README è pensato come manuale di riferimento.

## Usare Gilly's in pratica

Trascini un PDF, uno screenshot o un file sulla lavagna e parli con Gilly's a voce. Mentre spiega, costruisce sulla lavagna una scheda interattiva con grafici o parametri manipolabili dal vivo, apre l'editor di codice accanto e sottolinea singole righe o parole nel momento esatto in cui ne parla. Se lo interrompi a metà frase per cambiare direzione, si ferma subito e ti segue.

Per esempio: chiedi a Gilly's di spiegarti un algoritmo, disegnare il grafico interattivo sulla lavagna, scrivere il codice passo passo nell'editor condiviso ed eseguirlo nel terminale senza mai cambiare finestra.

### Continuare su iPad o iPhone

Apri il pannello **Remoto** su Mac o Windows, attiva il **tunnel temporaneo** e apri il link o scansiona il QR dal telefono o dal tablet. Su iPad usi la lavagna con touch e Apple Pencil (o come schermo **Companion** affiancato al PC); su iPhone hai un'interfaccia essenziale pensata per voce e AirPods. Quando hai finito puoi chiudere il tunnel in un click, altrimenti si spegne da solo dopo 12 ore.

## Scarica e primo avvio (v2.1.6)

- **macOS (Apple Silicon, 24.3 MB):** [Gilly.s_2.1.6_aarch64.dmg](https://github.com/VALENTINOGIGLIO/gillys-releases/releases/download/v2.1.6/Gilly.s_2.1.6_aarch64.dmg)
- **Windows 10 / 11 (x64, 9.3 MB):** [Gilly.s_2.1.6_x64-setup.exe](https://github.com/VALENTINOGIGLIO/gillys-releases/releases/download/v2.1.6/Gilly.s_2.1.6_x64-setup.exe)
- Tutte le release: https://github.com/VALENTINOGIGLIO/gillys-releases/releases

Al primo avvio il sistema può mostrare un avviso perché l'app è indipendente: su macOS autorizzala da **Impostazioni di Sistema → Privacy e sicurezza**; su Windows clicca **Ulteriori informazioni → Esegui comunque**.

Configurazione guidata:

1. Apri Gilly's: il **Setup Wizard** installa in automatico i componenti necessari (`uv`, Node, `cloudflared`).
2. Scegli il provider AI che usi già tra **Antigravity**, **Claude**, **Gemini** o **Codex**.
3. Nella schermata di attivazione copia il tuo **Machine ID** (`GP-XXXX-XXXX-XXXX-XXXX`) e incolla il codice di sblocco (`GILLYS-1...`) legato al dispositivo.

## Cosa include la build attuale

- **Lavagna infinita a 60 FPS** con schede interattive 2D/3D, formule LaTeX, PDF, Word, Excel, PowerPoint, video, note e annotazioni a mano libera. I file caricati dall'utente (foto, screenshot, PDF) restano integri.
- **Voce bidirezionale e podcast:** sintesi vocale cloud (Edge TTS) o locale offline (Kokoro), trascrizione vocale offline (`mlx-whisper` su Apple Silicon, `faster-whisper` su Windows).
- **Editor condiviso (CodeMirror 6)** con modifica ed evidenziazione live da parte dell'AI, esecuzione snippet, supporto SQL e terminale integrato.
- **Co-browser integrato** nella lavagna per aprire e ispezionare pagine web senza uscire dall'app.
- **Integrazioni opzionali:** server MCP `cinema-director` (32 tool), Obsidian, bridge Telegram privato con allowlist sul `chat_id`, e auto-updater firmato integrato.

## Dati, provider esterni e limiti noti

- **Esecuzione locale (`127.0.0.1`):** Gilly's non ha un server cloud che salva i tuoi file o legge le tue chat.
- **Provider AI esterni:** le richieste ai modelli AI passano ovviamente dai provider che colleghi tu (Antigravity, Anthropic/Claude, Google/Gemini, OpenAI/Codex), con il tuo account e secondo le loro policy.
- **Accesso remoto on-demand:** spento di default, con scadenza automatica a 12 ore.
- **Differenze su Windows:** l'uso quotidiano è quasi identico al Mac, ma l'integrazione con Calendario Apple è disponibile solo su macOS. Per il terminale Ubuntu su Windows servono WSL o Docker (altrimenti apre `cmd.exe`), e il terminale Windows usa pipe invece di un ConPTY completo (i comandi normali funzionano, ma app a schermo intero come `vim` no).

## Architettura e dettagli tecnici

- **App Desktop (Tauri v2 / Rust):** shell nativa per macOS (`aarch64`) e Windows (`x64`) con setup wizard automatico, controllo di integrità SHA-256, licenza offline firmata Ed25519, auto-updater firmato e gestione processi con Windows Job Object.
- **Backend locale (Python / FastAPI / Cython):** gira su `127.0.0.1` con 13 router REST/SSE/WebSocket, hub WebSocket role-aware (`owner` / `guest` con redazione completa dei dati locali per gli ospiti), SQLite WAL + FTS5 BM25 per memoria e ricerca, e Co-Browser Playwright con guard anti-SSRF. Nelle build rilasciate il backend è compilato in moduli nativi Cython (`.so` su macOS, `.pyd` su Windows).
- **Frontend SPA & shell multi-dispositivo:** TypeScript con lavagna GPU (`translate3d` + viewport culling a 60 FPS), contratto polimorfico `CardSurface`, CodeMirror 6, xterm.js, KaTeX e PDF.js. Interfacce dedicate Apple HIG per iPad (touch/Pencil e modalità Companion) e iPhone (Voice Orb e AirPods).
- **Motore AI e voce:** supporto multi-provider (`Antigravity`, `Claude`, `Gemini`, `Codex`). TTS tramite Edge TTS (cloud), Kokoro (locale offline) e fallback di sistema (`say` su macOS, Windows SAPI su Windows). STT offline tramite `mlx-whisper` su Apple Silicon e `faster-whisper` su Windows.
- **Estensibilità e sicurezza remota:** server MCP `cinema-director` (`32` tool), bridge Telegram opzionale con allowlist rigida su `chat_id` (default-deny), accesso remoto on-demand a 12 ore via `cloudflared` o Tailscale protetto da Cloudflare Access (JWKS RS256), Passkey WebAuthn, PIN monouso rate-limited e controlli CSRF/CSWSH.

### Requisiti di sistema

- **macOS:** Apple Silicon (`aarch64`), macOS 13 o successivo.
- **Windows:** Windows 10 / 11 (`x64`); WSL 2 o Docker Desktop opzionali per usare il terminale Ubuntu.
- **Mobile / Tablet:** iPadOS / iOS tramite browser o PWA da schermata Home.
