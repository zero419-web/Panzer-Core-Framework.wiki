# Capitolo 11: Difesa, Mentalità Purple Team e Resilienza

> **Nota di allineamento architetturale (v7.9.42+)**: Le descrizioni tecniche di questo capitolo sono allineate ai moduli reali del progetto: `ServiceWorker.js` (`PANZER v7.9.42+`), `SDK.js` (`v2.3.8.2`), `app.js` (`v2.4.3.4`) e `js/sandbox_viewer.js` (`v1.0.1.0`). Dove il testo fa riferimento a logiche applicative o moduli complementari del progetto, i riferimenti sono stati ricondotti ai meccanismi effettivi presenti nei sorgenti.

In questo capitolo esaminiamo come trasformare le tecniche offensive analizzate in precedenza in contromisure difensive verificabili, adottando un approccio **Purple Team** (la collaborazione continua tra chi attacca e chi difende per migliorare rilevamento, contenimento e resilienza).

---

## 11.1 Difesa in profondità applicata al perimetro Web / PWA

Una difesa efficace non si affida a un singolo controllo, ma a strati complementari che riducono la superficie d'attacco e rendono più costoso o rumoroso l'abuso di ciascun canale:

1. **Isolamento del contesto e del rendering (`Sandbox` / `CSP` / `Cross-Origin Isolation`)**:
   - Limitazione delle capacità di script non attendibili tramite Content Security Policy (`CSP`), disabilitando `unsafe-inline` e `unsafe-eval` ove possibile.
   - Isolamento del rendering dei contenuti sensibili o potenzialmente ostili tramite contesti confinati (come `js/sandbox_viewer.js` `v1.0.1.0`) e comunicazione esplicita tramite messaggi validati anziché accesso diretto a DOM/stato privilegiato.
2. **Controllo della superficie nel Service Worker (`ServiceWorker.js` `PANZER v7.9.42+`)**:
   - Verifica rigorosa delle origini, dei percorsi e delle intestazioni nelle intercettazioni (`fetch` e `message`).
   - Gestione prudente della cache e delle risorse offline per evitare avvelenamento della cache o esposizione di dati sensibili su dispositivi condivisi.
3. **Integrità del payload e validazione strutturale (`isValidBlob`)**:
   - Ispezione a strati dei dati binari prima dell'elaborazione completa, riducendo il rischio di parser flaw, payload malformati o decompression bomb.
4. **Protezione dei segreti e del ciclo di vita in memoria (`Vault` / `sessionKeyStore`)**:
   - Riduzione al minimo della permanenza in chiaro di chiavi e dati sensibili in memoria, con azzeramento esplicito dei buffer al termine dell'uso e scadenza temporale delle sessioni.

---

## 11.2 Dettaglio tecnico dei meccanismi difensivi principali

### A. Sincronizzazione, controllo del carico e jitter (`waitTillIdle`, `deepVaultValidation`, `injectTimingNoise`)

Nelle architetture asincrone e nei Service Worker, picchi di carico sull'event loop o tentativi ripetuti ad alta frequenza possono causare race condition, timeout spurii o probing temporale. Nel `ServiceWorker.js` (`PANZER v7.9.42+`):

- `waitTillIdle(minPauseMs, timeoutMs)` misura l'eventuale sfasamento dell'event loop (`driftEventLoop = Math.max(0, tempoEffettivo - ATTESA_TEST_MS)`) e calcola una pausa adattiva pari a `pausaBaseMinima + (driftEventLoop * 25)`, contenuta entro il limite superiore `timeoutMs`.
- In `deepVaultValidation`, la corsa protetta (`thermalShieldRace`) introduce un timeout casuale scalato sul tentativo (`randomTimeoutMs` con jitter `250ms–600ms * attempt`), riducendo la prevedibilità temporale sotto stress.
- `injectTimingNoise` aggiunge rumore temporale (padding e jitter casuale) per attenuare la correlazione diretta tra tempi di risposta e stati interni.

**Lezione difensiva**: combinare backoff/jitter e controlli di salute dell'event loop aiuta a stabilizzare i flussi critici, ma non sostituisce mai l'autenticazione, l'autorizzazione e la validazione deterministica degli input.

---

### B. Validazione a strati di blob e PDF (`isValidBlob`)

Elaborare file binari o documenti complessi (come PDF o immagini vettoriali/raster) senza ispezione preventiva espone a file troncati, strutture anomale o espansioni eccessive in memoria. Nel meccanismo `isValidBlob` del `ServiceWorker.js` (`PANZER v7.9.42+`):

1. **Fase 1 — Ispezione dell'intestazione (`HEAD`)**:
   - Legge un'intestazione iniziale limitata (`maxHeaderBytes`, pari a `4096` byte di default per PDF, immagini e modalità universale), estendendo la lettura fino a `maxSvgBytes` (`65536` byte) per gli SVG e fino a `maxRasterBytes` (`65536` byte) per i formati raster.
2. **Fase 2 — Ispezione della coda (`TAIL`)**:
   - Verifica la porzione finale del blob tramite `maxFooterBytes`, calibrata sul tipo di risorsa: `4096` byte per `image`, `16384` byte per `pdf` e `8192` byte per `universal`.
3. **Fase 3 — Analisi a chunk e stream per i PDF**:
   - Invece di caricare l'intero file in un unico buffer monolitico, la scansione procede a blocchi (`CHUNK_SIZE`, `1048576` byte di default) con sovrapposizione (`OVERLAP_SIZE`, `4096` byte), valutando la struttura (`pdfStructureOnly`) e decomprimendo gli stream `/FlateDecode` tramite `DecompressionStream` entro un tetto massimo (`MAX_DECOMPRESSED_STREAM_SIZE = 50 * 1024 * 1024`, ossia 50 MB).

**Lezione difensiva**: impostare tetti espliciti per header, footer, chunk e stream decompressi previene l'esaurimento della memoria (DoS) e blocca in anticipo strutture non conformi.

---

### C. Gestione delle chiavi, Vault e bonifica della memoria (`encryptionKey`, `sessionKeyStore`, `createCleanError`)

La sicurezza di un Vault locale dipende sia dalla robustezza crittografica a riposo sia da ciò che accade in RAM durante l'esecuzione:

- **Chiave in memoria e protezione a riposo**: la chiave operativa in memoria (`encryptionKey`) è gestita con `extractable: false` quando importata o generata, impedendone l'esportazione diretta tramite Web Crypto. A riposo, nello store `keys` del database IndexedDB `PWA_Vault`, la chiave master è protetta tramite `wrapped_master_key` e `vault_salt` (derivazione con PBKDF2 SHA-256 a `100.000` iterazioni) e, ove configurato, tramite `prf_wrapped_master_key`, `prf_salt` e `prf_credential_id` (basati su WebAuthn PRF e HKDF-SHA256 con info `"PANZER_WEBAUTHN_PRF_KEK_V1"`).
- **Sessione temporanea (`sessionKeyStore`)**: una sessione effimera gestisce `session_wrap_key` e `session_wrapped_key` con durata limitata (`SESSION_TTL_MS = 10 * 60 * 1000`, cioè 10 minuti), riducendo la finestra di esposizione in caso di abbandono del terminale.
- **Azzeramento dei buffer e messaggi d'errore sterili**: nel blocco `finally` di `isValidBlob`, i buffer sensibili (`headerBuffer`, `tailBuffer` e quelli tracciati in `activeBuffers`, così come `chunkBuffer` e `chunkBuffersToClean` durante la scansione dei chunk PDF) vengono sovrascritti con zeri tramite `.fill(0)`. Sul fronte diagnostico, gli errori vengono normalizzati tramite `createCleanError(...)` (con `stack: undefined`, come ad esempio in `SUBMIT_PIN` con `createCleanError("VaultSetupError", ...)`), evitando di far trapelare stack trace interni o dettagli sensibili verso l'esterno.

**Lezione difensiva**: l'azzeramento esplicito dei buffer e la sanitizzazione degli errori riducono le tracce in memoria e nei log, ma vanno sempre affiancati a un corretto isolamento del contesto di esecuzione.

---

## 11.3 Workflow Purple Team: come testare e validare le difese

Un esercizio Purple Team efficace collega una **ipotesi di attacco**, un **controllo difensivo**, un **test riproducibile** e una **metrica di verifica**:

1. **Definire lo scenario e il criterio di successo**:
   - Esempio: verificare che un PDF con stream `/FlateDecode` eccessivo o struttura corrotta venga respinto entro i limiti configurati (`MAX_DECOMPRESSED_STREAM_SIZE` / `maxFooterBytes`) senza bloccare il Service Worker.
2. **Eseguire il test controllato (Red / Purple)**:
   - Preparare campioni di test benigni, casi limite (dimensioni al confine delle soglie) e input anomali in un ambiente isolato (`app.js` `v2.4.3.4`, `SDK.js` `v2.3.8.2`, `js/sandbox_viewer.js` `v1.0.1.0`, `ServiceWorker.js` `v7.9.42+`).
3. **Osservare telemetria, esiti e residui (Blue / Purple)**:
   - Verificare che il rifiuto avvenga in modo pulito (`createCleanError`), che i buffer vengano ripuliti (`headerBuffer`, `tailBuffer`, `activeBuffers`) e che non vi siano regressioni sulle prestazioni o sulla durata della sessione (`sessionKeyStore`).
4. **Chiudere il ciclo con un intervento mirato**:
   - Se emerge un margine di miglioramento (ad esempio un caso limite non coperto o un messaggio troppo generico per l'utente finale), aggiornare la regola o il test di regressione e rieseguire la verifica.

---

## 11.4 Checklist di resilienza operativa

- [ ] Tutte le soglie di lettura (`maxHeaderBytes`, `maxFooterBytes`, `CHUNK_SIZE`, `MAX_DECOMPRESSED_STREAM_SIZE`) sono esplicite, documentate e testate su casi limite.
- [ ] I buffer binari temporanei (`headerBuffer`, `tailBuffer`, `activeBuffers`, buffer di chunk PDF) vengono azzerati con `.fill(0)` anche nei percorsi di errore.
- [ ] Le chiavi operative mantengono `extractable: false` ove applicabile e la sessione temporanea rispetta `SESSION_TTL_MS`.
- [ ] Gli errori esposti o registrati passano da `createCleanError(...)` senza esporre stack trace grezzi o segreti.
- [ ] Le interazioni tra `ServiceWorker.js`, `SDK.js`, `app.js` e `js/sandbox_viewer.js` sono coperte da test di regressione Purple Team.