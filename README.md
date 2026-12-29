# Gilly's

Gilly's è un **meta-harness** desktop per macOS e Windows costruito attorno a un'idea semplice: **le schede**. Come le interfacce grafiche hanno cambiato i sistemi operativi rispetto alla sola riga di comando, Gilly's raccoglie in un unico spazio tutto quello che serve per capire, sviluppare e fare pratica, lavorando direttamente dal tuo PC.

Uso l'AI fin dai primi GPT, da quando andavo a scuola. Usandola tutti i giorni per anni mi sono scontrato con due frustrazioni fisse:

1. **Le interfacce restavano chiuse in una finestra di testo.** Prima solo la chat nella sandbox web del provider, poi gli harness da terminale o da editor: più potenti, ma comunque bloccati su un flusso lineare. Per farli lavorare bene dovevo costruirmi skill, comandi personalizzati e giri di file a mano.
2. **Anche così restavano sempre troppe app separate.** Chat, lavagna, editor, terminale, PDF e browser incastrati su uno schermo piccolo, ognuno con interfacce, scorciatoie e font diversi. Troppa confusione e troppe energie sprecate sull'attrito invece che su quello che stai facendo.

Gilly's è l'ambiente che avrei voluto avere: uno spazio infinito pronto ad accogliere le tue idee, dove tu pensi, parli o scrivi codice, e l'AI orchestra le schede giuste sul momento.

Il resto di questo README è pensato come guida rapida.

## Usare Gilly's in pratica

Trascini un PDF, uno screenshot o un file sulla lavagna e parli con Gilly's a voce. Mentre spiega, costruisce sulla lavagna una scheda interattiva con grafici o parametri manipolabili dal vivo, apre l'editor di codice accanto e sottolinea singole righe o parole nel momento esatto in cui ne parla. Se lo interrompi a metà frase per cambiare direzione, si ferma subito e ti segue.

Per esempio: chiedi a Gilly's di spiegarti un algoritmo, disegnare il grafico interattivo sulla lavagna, scrivere il codice passo passo nell'editor condiviso ed eseguirlo nel terminale senza mai cambiare finestra.

### Continuare su iPad o iPhone

Apri il pannello **Remoto** su Mac o Windows, attiva il collegamento temporaneo e apri il link o scansiona il QR dal telefono o dal tablet. Su iPad usi la lavagna con touch e Apple Pencil (o come schermo **Companion** affiancato al PC); su iPhone hai un'interfaccia essenziale pensata per voce e AirPods. Quando hai finito puoi chiudere il collegamento in un click, altrimenti si spegne da solo dopo 12 ore.

## Scarica e primo avvio (v2.1.6)

- **macOS (Apple Silicon, 24.3 MB):** [Gilly.s_2.1.6_aarch64.dmg](https://github.com/VALENTINOGIGLIO/gillys-releases/releases/download/v2.1.6/Gilly.s_2.1.6_aarch64.dmg)
- **Windows 10 / 11 (x64, 9.3 MB):** [Gilly.s_2.1.6_x64-setup.exe](https://github.com/VALENTINOGIGLIO/gillys-releases/releases/download/v2.1.6/Gilly.s_2.1.6_x64-setup.exe)
- Tutte le release: https://github.com/VALENTINOGIGLIO/gillys-releases/releases

Al primo avvio il sistema può mostrare un avviso perché l'app è indipendente: su macOS autorizzala da **Impostazioni di Sistema → Privacy e sicurezza**; su Windows clicca **Ulteriori informazioni → Esegui comunque**.

Configurazione guidata:

1. Apri Gilly's: la procedura guidata installa in automatico i componenti necessari senza farti usare il terminale.
2. Collega il provider AI che usi già (**Antigravity**, **Claude**, **Gemini** o **Codex**).
3. Nella schermata di attivazione copia il tuo **Machine ID** e inserisci il codice di attivazione ricevuto per il tuo dispositivo.

## Cosa puoi fare

- **Lavagna infinita:** grafici interattivi 2D/3D, formule matematiche, PDF, documenti Office, video, note e annotazioni a mano libera. I file caricati dall'utente (foto, screenshot, PDF) restano integri.
- **Voce bidirezionale e podcast:** parli e ascolti in modo fluido, con supporto sia online sia offline.
- **Editor condiviso e terminale:** modifica ed evidenziazione live del codice insieme all'AI, esecuzione rapida, SQL e terminale integrato.
- **Navigazione integrata:** apri e consulti pagine web direttamente sulla lavagna senza cambiare finestra.
- **Aggiornamenti automatici:** l'app segnala e installa direttamente le nuove versioni.

## Dati, provider esterni e note

- **Esecuzione sul tuo PC:** Gilly's gira in locale sul tuo dispositivo e non ha un server cloud proprietario che salva i tuoi file o legge le tue chat.
- **Provider AI esterni:** le richieste ai modelli AI passano ovviamente dai provider che colleghi tu (Antigravity, Anthropic/Claude, Google/Gemini, OpenAI/Codex), con il tuo account e secondo le loro policy.
- **Accesso remoto on-demand:** spento di default, con spegnimento automatico dopo 12 ore.
- **Nota Windows:** l'esperienza d'uso è praticamente identica al Mac. L'unica funzione esclusiva macOS è l'integrazione con Calendario Apple; su Windows il terminale Ubuntu richiede WSL o Docker (altrimenti usa il prompt di sistema).

## Requisiti di sistema

- **macOS:** Apple Silicon, macOS 13 o successivo.
- **Windows:** Windows 10 / 11 (64-bit); WSL 2 o Docker Desktop opzionali per il terminale Ubuntu.
- **Mobile / Tablet:** iPadOS / iOS tramite browser o schermata Home.

## Licenza e diritti

© 2026 Valentino Giglio. Tutti i diritti riservati.

Gilly's è software proprietario. Senza autorizzazione scritta dell'autore sono vietati la copia, la modifica, la redistribuzione, la vendita e l'uso non autorizzato del software, così come la decompilazione o il reverse engineering salvo nei limiti espressamente consentiti dalla legge applicabile. Il nome **Gilly's** è riservato.
