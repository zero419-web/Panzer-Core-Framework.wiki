![LOGO](https://img.shields.io/badge/Capitolo_:-Tecnico_|_Legislativo-af00af)

# 🛡️ Capitolo 5 : Paradigma Difensivo Avanzato e Logiche di Autodifesa

- 📷🌐 Nel panorama dello sviluppo web classico orientato alla Pubblica Amministrazione 🏛️, il client ( *il browser del cittadino 📱 o dell'operatore 👨‍💼👩‍💼* ) viene comunemente considerato un terminale passivo o un ambiente intrinsecamente protetto dalle sandbox native del sistema operativo 💻.
   - Con **⚙️ Core Panzer v7.9.66+ 🪖** ( *affiancato da SDK `v2.4.0.0` / VaultManager `v1.2.3` 🔑, App `v2.4.7.0` 📊 con derivazione `DEV-ID` 🫆, `deepFreeze` ricorsivo ❄️🛡️ su `PIN_MODAL_THEME` e intestazioni JSDoc con emoji 📚✨, Visore Sandbox `v1.6.3.0` 🔒👁️ con `PDF.js 6.2.108` 📄 confinato nell'`iframe`, canale `MessageChannel` 🔌, watermark `64×64` 💧🫆 con ECC `RS(28, 22)` su `GF(256)` + `CRC32` e kill-switch DOM 🚨🛑, e verifica forense offline 🔍🧪 tramite `PANZER_ANALISI_FORENSE_DEMO.html` `v3.8` con catena di aggancio reticolo/foto/tessere `runGridLock` / `runPhotoLock` / `runPhotoTiles`, riquadro verde con dettaglio tag `openTagModal`, validazione formati/magic bytes e recupero ECC `RS(28, 22)`* ), questo assunto viene radicalmente superato introducendo il filtro online a caveau chiuso 🔒🌐 (`CONFIG.VAULT_CLOSED_CODE_EXTENSIONS_ONLINE_ONLY`), i controlli anti-CSRF su `fetch`, il protocollo **🕳️ "Black-Hole"** di sterilizzazione forense, l'integrità di `userCache` 🗄️ tramite impronta vincolata a contesto e salt derivato dalla chiave in RAM (`getHash` con `PANZER_USERCACHE_SALT_V1` + `X-PWA-Hash` 🧬 con fallback forense `isValidBlob` `v5.7`, politica DNA PDF configurabile, ramo firme `PAdES / CAdES / P7M` e scansione streaming multi-chunk su catene di filtri ordinate `createPdfFilterStream` / `scanPdfStreamStreaming` 🌊🔬 a Caveau bloccato 🔒), la sessione cifrata persistente con TTL, timer attivo `sessionExpiryTimer`, epoca atomica `vaultLockEpoch`, protezione contro il rollback dell'orologio di sistema 🕰️ e bonifica esplicita dei byte grezzi 🧹 (`sessionKeyStore` ⏳🔑), la coda mutex FIFO `enqueuePinOperation`, l'epoca atomica `activeSyncId` e continuità della chiave dedicata durante i download massivi di sync (`performSync` / `smartDownload` / `encryptBlob` + `clearSyncKey()` 🔑📥), la bonifica RAM garantita nei blocchi `finally` 🧹 (`.fill(0)`) con slicing esatto delle viste ✂️ (`byteOffset` / `byteLength`), l'hardening del Cache Hit Layer (`204`/`304`, `response.bodyUsed` in `injectSecurityHeaders` 💉🔰 con `COOP`, `Permissions-Policy`, `HSTS` e CSP base) e del Critical Fallback Block 🚧, il rilevamento coerente dello stato di blocco del caveau, gli avvisi dedicati di chiusura Caveau 🔔, inattività del visore (`VIEWER_IDLE_MS` 👁️⏳) e tetto massimo di consultazione (`VIEWER_MAX_SESSION_MS` ⏱️🔒), e il sistema di protezione a riposo basato su PIN (`wrapped_master_key` con lockout unificato `registerPinFailure`, validazione `validateNonTrivialPin` su 16–32 caratteri e protezione anti-sovrascrittura) e Passkey (`prf_wrapped_master_key` 🔑🎁 via WebAuthn PRF 🔐🧬 + HKDF-SHA256 con separazione errori PIN/PRF, helper/rate-limit `500 ms` e contatore biometrico non distruttivo `MAX_PRF_ATTEMPTS = 9`) per la massima protezione del dato sensibile 💾 🔐 **Zero-Trust.**

- ⚙️ Il framework adotta una filosofia 🔐 *Zero-Trust* spinta alle estreme conseguenze applicative, presumendo che l'ambiente d'esecuzione locale sia **☣️ ostile per definizione**. Il codice client-side è strutturato per resistere a tentativi di reverse engineering 🕵️❌, manipolazione dello stato logico in memoria RAM 🧠, esfiltrazione dei dati dallo storage 🗄️ o tentativi di deviazione del flusso di esecuzione ( *hooking* 🪝🏴‍☠️ ).

---

## 🛠️ 1. Ingegneria Inversa del Rischio : Dal Low-Level al Web Native

- La sicurezza di *⚙️🪖 Core Panzer v7.9.66+* non si basa su astrazioni documentali, ma sulla comprensione fisica dei vettori di vulnerabilità 🎯.

- I classici paradigmi di compromissione a basso livello vengono intercettati e neutralizzati a runtime tramite istruzioni native in 🍦 Vanilla JavaScript ⚡:

### 🟥 Vettore : Deviazione del Flusso ( Code Injection / EIP Hijacking 🪝 )

- 🎛️ Nei sistemi nativi, l'alterazione del puntatore di istruzione consente di saltare i controlli logici.

- Nel contesto PWA 📲, questo si traduce nel tentativo di **iniettare script malevoli ( XSS avanzati 🚨 o estensioni malevole del browser 🌐 )** per modificare le funzioni di validazione del client.

- 🛡️ **Schermatura Panzer v7.9.66+ 🪖 :** Controllo di integrità atomico guidato dal Service Worker ⚙️ immutabile, configurazioni e temi UI congelati (`Object.freeze` / `deepFreeze` ❄️🛡️ su `PIN_MODAL_THEME`, `UNLOCK_PAGE_THEME`, `ERROR_PAGE_THEME`, `INCOGNITO_MODAL_THEME`, `CACHE_WIPE_MODAL_THEME`, `PURGE_SUCCESS_MODAL_THEME`, sanitizzazione `applyUiTheme` lato SW e nonce monouso su `generateUnlockPage` / `generateErrorPage` `v2.5`), montaggio DOM sicuro senza `innerHTML` (`replaceChildren()` e `DocumentFragment`) e visore isolato in `iframe` (`js/sandbox_viewer.js` `v1.6.3.0` 🔒👁️ con **PDF.js 6.2.108 📄** confinato nel visore, canale `MessageChannel` 🔌, watermark forense `64×64` 💧🫆 con ECC `RS(28, 22)` su `GF(256)` + `CRC32` ancorato al `DEV-ID` 🫆 e kill-switch DOM 🚨🛑). Ogni transizione di stato logico dell'applicazione è deterministica e isolata dal contesto globale del window object.

### 🟥 Vettore : Esfiltrazione dalla RAM 🧠, Tampering in Cache / Storage Carving 🗄️

- I software che centralizzano le sessioni sul server, salvano dati in chiaro nei cookie o nel LocalStorage o non verificano l'integrità delle risorse in cache espongono l'utente al furto dei token, alla manomissione degli asset locali o all'esfiltrazione di informazioni sensibili residenti fisicamente sul disco 💾.

- 🛡️ **Schermatura Panzer v7.9.66+ 🪖 :** Implementazione dell'approccio *Zero-Knowledge* potenziato, del filtro online a caveau chiuso 🔒🌐 (`CONFIG.VAULT_CLOSED_CODE_EXTENSIONS_ONLINE_ONLY`), dell'integrità su `userCache` 🗄️ (`getHash` con `PANZER_USERCACHE_SALT_V1` / `X-PWA-Hash` 🧬 legato a contesto e salt opaco derivato da `encryptionKey` in RAM, con fallback `isValidBlob` `v5.7`, politica DNA PDF configurabile, ramo firme `PAdES / CAdES / P7M` e decompressione streaming multi-chunk su catene di filtri ordinate `createPdfFilterStream` / `scanPdfStreamStreaming` 🌊🔬 a Caveau bloccato 🔒 e rimozione protetta `try/catch` 🛡️), del **Key Wrapping 🔑🎁 (PIN PBKDF2 `900.000` iterazioni con fallback `100.000` + WebAuthn PRF 🔐🧬 / HKDF-SHA256 + AES-GCM)**, del `sessionKeyStore` ⏳🔑 con TTL a 10 minuti, timer attivo `sessionExpiryTimer`, epoca atomica `vaultLockEpoch`, protezione contro il rollback dell'orologio di sistema 🕰️ e bonifica dei byte grezzi 🧹 (`rawBytes`), della coda mutex FIFO `enqueuePinOperation` e della continuità della chiave dedicata durante i download massivi di sync (`performSync` / `smartDownload` / `encryptBlob` con epoca `activeSyncId` + `clearSyncKey()` 🔑📥).
I dati risiedono in locale all'interno di `IndexedDB` (`PWA_Vault` 🏦) cifrati con 🔑 **AES-GCM ( 256 bit )**, protetti a riposo da un pacchetto cifrato (`wrapped_master_key`) derivato dai byte del PIN dell'operatore (*`900.000` iterazioni PBKDF2, configurabili da `PBKDF2_PIN_Interations` con fallback `100.000`, `SHA-256`, lockout PIN unificato `registerPinFailure`*) e da credenziale Passkey (`prf_wrapped_master_key` derivato via HKDF-SHA256 con dominio `PANZER_WEBAUTHN_PRF_KEK_V1` e salt casuale, con separazione esplicita degli errori PIN/PRF, helper/rate-limit `500 ms` e contatore biometrico non distruttivo `MAX_PRF_ATTEMPTS = 9`), con fallback multilivello (`platform` -> esterno `USB/NFC/QR` -> PIN) e DNA Check `v5.7` 🔬🧬 sul plaintext decifrato.
   - 🧼 Ogni buffer di memoria in transito 🧠 (inclusi i buffer di calcolo hash/salt, i buffer dello streaming/decompressione PDF, i buffer del test canarino 🐤, i byte grezzi `rawBytes` di sessione, i buffer sensibili PRF 🔐🧬, i buffer decifrati nel Cache Hit Layer / varianti / placeholder 🖼️ e i buffer del visore sandbox 🔒👁️ alla chiusura) viene bonificato forzatamente tramite <code>Uint8Array.fill(0)</code> 🧹 nei blocchi <code>finally</code> con slicing esatto delle viste ✂️ (<code>byteOffset</code> / <code>byteLength</code>).
   - In caso di eccezioni, il protocollo <b>🕳️ Black-Hole</b> sterilizza l'errore per impedire che i dettagli tecnici possano fornire vettori di attacco 🗡️🏴‍☠️ per l'esfiltrazione, restituendo risposte HTTP coerenti senza rilanciare oggetti plain non-<code>Error</code>.

---

## 🧪 2. Il Canarino Volatile 🐤 ( *Atomic Integrity Control & 🕳️ Black-Hole - 🪖 v7.9.66+* )

- 🔍 Per rilevare manipolazioni della **RAM 🧠**, alterazioni delle risorse in cache 🗄️ o tentativi di manomissione, il framework utilizza la **Canary String** 💎 e le impronte di integrità (`X-PWA-Hash` 🧬 / `isValidBlob` `v5.7` 🔬🧬). 

- ⚡ Ad ogni ciclo di verifica del caveau tramite `PanzerVaultManager` e `deepVaultValidation`, il **Service Worker ⚙️** esegue un test atomico, verificando coerentemente sia la presenza della chiave in RAM 🔑 (supportando sia `wrapped_master_key` sia `prf_wrapped_master_key`) sia lo stato di blocco (`vaultLocked` 🔒) e bonificando in `finally` 🧹 i buffer impiegati nella verifica canarino. Qualora si verifichi una discrepanza ( tampering o *bit rot* 💥 ), anziché esporre dettagli dell'errore, il sistema invoca il protocollo <b>🕳️ Black-Hole</b>: l'eccezione viene sterilizzata in un oggetto privo di metadati sensibili, bloccando immediatamente l'esecuzione prima di ogni possibile *Information Disclosure* 🔒.

```mermaid
graph TD
    A[⚡ Avvio Boot Applicazione] --> B[💎 Allocazione Canarino in Memoria]
    B --> C[🧪 Esecuzione Ciclica Test Cripto, Hash & Vault Check]
    C --> D{🤔 L'esito è corretto?}
    D -- SI ✅ --> E[⚙️ Operatività Standard<br>Stato Deterministico Sicuro]
    D -- NO 🚨 Alterazione/Tampering --> F[🔥 TRIGGER: ZEROIZATION / RIMOZIONE<br>Purga Atomica o Scarto Risorsa]
    E --> C
```
---

## 🚨 3. Gestione Inattività (Timer 10 Minuti, Background 60s, Session TTL & Visore) & Protocollo di ZEROIZATION 🧹

- ⏱️ **Protezione Inattività (Vault Lock, Session TTL & Richiesta PIN/Passkey) :** Allo scadere del timer di inattività di 10 minuti gestito da `PanzerVaultManager` (e in coordinamento con il blocco automatico in background a 60s 🔒⏱️, l'avviso dedicato alla chiusura del Caveau 🔔, l'avviso di inattività del visore `VIEWER_IDLE_MS` 👁️⏳, il tetto massimo di consultazione `VIEWER_MAX_SESSION_MS` ⏱️🔒 e la scadenza TTL del `sessionKeyStore` in IndexedDB 🗄️ con timer attivo `sessionExpiryTimer` ed epoca atomica `vaultLockEpoch` per l'ibernazione del Service Worker, con protezione contro il rollback dell'orologio di sistema 🕰️ e bonifica dei byte grezzi 🧹), il sistema si isola in modalità protetta (`Vault Locked` 🔒), azzerando la Master Key in RAM 🔑 e allineando lo stato di blocco tra Service Worker e client per prevenire accessi non autorizzati da postazione incustodita. Questa fase **non distrugge i dati 💾**, ma richiede semplicemente il **rinserimento del PIN** o la verifica tramite **Passkey (WebAuthn PRF 🔐🧬)** dell'operatore per decifrare il pacchetto protetto 🔑🎁 e ripristinare la sessione operativa (mentre sulle risorse di `userCache` subentra automaticamente il controllo forense `isValidBlob` `v5.7` 🔬🧬).
- 💥 **Purga Atomica (Zeroization Reale) :** Scatta esclusivamente in caso di anomalie critiche, manomissioni dolose 🚨, fallimento del test Canary 🐤💎 o corruzioni strutturali irreversibili (mentre i fallimenti biometrici/PRF fino a `MAX_PRF_ATTEMPTS = 9` con rate-limit di 500 ms sospendono solo la via Passkey senza distruggere il caveau). Il motore attiva il "Black-Hole" 🕳️, purga tutte le cache (`Destroy_ALL_Caches` 🗄️🔥), cancella il database IndexedDB (`PWA_Vault`), reimposta `encryptionKey = null`, `clearSyncKey()`, `globalPlaceholderBlob = null` e `vaultLocked = false` e ripristina lo stato sterile.

```mermaid
graph TD
    A[🚨 Rilevazione Anomalia / Violazione Critica] --> B[💥 INNESCO PURGA ATOMICA]
    B --> C[🗄️ Sfratto Totale Storage<br>Cancellazione IndexedDB e Cache]
    B --> D[🛡️ Auto-Isolamento Client<br>Ripristino Stato Sterile]
```

---

## 🏛️ 4. Conformità Strutturale per l'Ente Locale (AgID / ACN / GDPR) 💼

- 📮 L'introduzione di questo paradigma risponde direttamente agli obblighi normativi che i Responsabili della Transizione Digitale ( **RTD** 🎬 ) e i dirigenti della PA 🏛️ devono garantire per legge ⚖️ :

- 🇪🇺 **Articolo 32 GDPR :** La purga atomica 💣 combinata con la sterilizzazione forense Black-Hole 🕳️, la bonifica RAM garantita in `finally` 🧹 e la verifica d'integrità delle risorse in cache 🧬 garantisce che, anche **in caso di violazione fisica o compromissione, il dispositivo non contenga informazioni ricostruibili o alterate non rilevate.** 
   - Il dato si auto-distrugge 💥, e la logica di difesa è resa inintelligibile all'attaccante 🕵️❌.

- 🇮🇹 **Direttiva NIS2 e Linee Guida AgID :** Sposta la conformità dalle mere checklist burocratiche alla resilienza matematica 📐. 
   - 🏛️ L'Ente non deve più "sperare" che l'infrastruttura sia sicura, l'applicazione si difende da sola in modo autonomo e distribuito sul territorio 🗺️.

- 🔓 **Assenza di Vendor Lock-in :** Essendo scritto in puro *🍦 Vanilla JavaScript ⚡*, questo impianto di sicurezza non dipende da librerie esterne che potrebbero subire attacchi alla Supply Chain ⚔️⛓️, garantendo indipendenza tecnologica totale allo Stato 🇮🇹.

***

[↩ Torna alla Home](home) 🏠

👈 🔥 **[Capitolo 4:<br>La Prova del Battesimo di Fuoco<br>( *Debug & Log* 🐞📊 )](5-collaudo-devtools)**
 - Telemetria di console, log (`📦🛡️`, `📦🔓`, ... ) e diagrammi di sequenza per la gestione delle emergenze. 📊🚨

👉 📑 **[Capitolo 6:<br>Determina di Adozione Immediata](7-determina)**
 - 🏛️💼 Modello documentale pronto ed esecutivo per i dirigenti della Pubblica Amministrazione.