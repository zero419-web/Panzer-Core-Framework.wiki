![LOGO](https://img.shields.io/badge/Capitolo_:-Tecnico-af0000)

# ⚙️ Capitolo 2 : Architettura e Funzionamento <br> ( 🧐 Sotto il cofano )

- Il funzionamento del Motore <br>🪖 *Panzer v7.9.66+* si basa sull'**Isolamento dei Flussi 🔀🛡️**, sull'**Erogazione Polimorfa 🔀🎭** basata sui profili hardware della rete 📡🌐, sul filtro online selettivo a caveau chiuso 🔒🌐 (`CONFIG.VAULT_CLOSED_CODE_EXTENSIONS_ONLINE_ONLY`), sul protocollo di sterilizzazione forense **🕳️ "Black-Hole"**, sull'integrità di `userCache` 🗄️ tramite impronta vincolata a contesto/salt (`getHash` con `PANZER_USERCACHE_SALT_V1` + `X-PWA-Hash` con fallback forense `isValidBlob` `v5.7` a Caveau bloccato 🔐), sulla persistenza di sessione con TTL, timer attivo `sessionExpiryTimer`, epoca di blocco `vaultLockEpoch`, protezione contro il rollback dell'orologio di sistema 🕰️ e bonifica dei byte grezzi (`sessionKeyStore` ⏳🔑), sulla serializzazione mutex FIFO delle mutazioni critiche (`enqueuePinOperation`), sull'epoca atomica di sincronizzazione (`activeSyncId`) e continuità della chiave dedicata durante i download massivi di sync (`performSync` / `smartDownload` / `encryptBlob` 🔑📥), sulla bonifica RAM garantita nei blocchi `finally` 🧹 con slicing esatto delle viste (`byteOffset` / `byteLength`), sull'hardening del Cache Hit Layer (`204`/`304`, `response.bodyUsed` in `injectSecurityHeaders` 💉🔰 con `COOP`, `Permissions-Policy`, `HSTS` e CSP base) e del Critical Fallback Block 🚧, e sul meccanismo di **Key Wrapping 🔑🎁 (PBKDF2 `900.000` iterazioni con fallback `100.000`, lockout PIN unificato via `registerPinFailure` + WebAuthn PRF 🔐🧬 con helper/rate-limit `500 ms`, contatore biometrico non distruttivo `MAX_PRF_ATTEMPTS = 9` e fallback multilivello / HKDF-SHA256 + AES-GCM)**, affiancato dalla derivazione forense del `DEV-ID` 🫆 tramite **HMAC-SHA256**, dal **Visore Sandbox (`v1.6.3.0`) 🔒👁️** con **PDF.js 6.2.108 📄** confinato nell'`iframe`, canale `MessageChannel` 🔌, **watermark forense 64×64 💧🫆** con ECC `RS(28, 22)` su `GF(256)` + `CRC32` e kill-switch DOM 🚨🛑, e dalla **verifica forense offline 🔍🧪** (`PANZER_ANALISI_FORENSE_DEMO.html` `v3.8`), progettato per garantire la massima tolleranza ai guasti 🛠️ e protezione dei dati della PA 🏛️.

<details>
<summary>ℹ️ <strong>Regolatore di Flusso Polimorfo</strong></summary>

🔀🎭 Il **Regolatore di Flusso Polimorfo** si attiva a ogni singola richiesta dell'utente 📱 tramite la routine `assegnaFlussoPolimorfo`, decidendo in tempo reale ⏱️⚡ se instradare la richiesta via `Network-First` 🌐🏎️ o `Stale-While-Revalidate` ( **SWR 🔄** ) in base ai *profili hardware* estratti da `getNetworkProfile`.

</details>

<details>
<summary>⚠️ <strong>Emergency Wipe & Configurazione Telemetria</strong></summary>

🚨 In caso di fallimento del test crittografico a runtime sul Canary Data 🐤💎 o di 3 tentativi errati di inserimento PIN 🔐 nel modulo `PanzerVaultManager`, il Service Worker ⚙️ attiva la routine distruttiva di Emergency Wipe 💣💥 e `Destroy_ALL_Caches` 🗄️🔥, cancellando l'intera stiva per prevenire violazioni di tipo Cache Poisoning 🍄☠️ o corruzioni strutturali.

⚠️ **Configurazione**: L'algoritmo esegue campionamenti RTT e downlink 📡 tramite `navigator.connection`. Non disabilitare le API di telemetria di rete 📊.

</details>

***

## ⚖️ Analisi Comparativa: 
- Standard Minimi di Sicurezza 🛡️
  - 🏦 PA ( 🥊Vs🥊 ) 🪖 Panzer v7.9.66+


```mermaid
graph LR
    %% Stili Generali
    classDef default fill:#1a1a1a,stroke:#333,stroke-width:2px,color:#fff;
    classDef pa fill:#2d2d3d,stroke:#ff5555,stroke-width:2px,color:#fff;
    classDef panzer fill:#2d2d3d,stroke:#8888ff,stroke-width:3px,color:#fff;
    classDef root fill:#2d2d3d,stroke:#0000ff,stroke-width:2px,color:#fff;

    %% Nodo Radice
    ROOT[🥊Vs🥊<br>Confronto Standard di Sicurezza]:::root

    %% Ramo Standard Minimi PA
    ROOT --> PA[❌ Software PA Standard<br>Livello Commerciale Comune]:::pa
    
    PA --> PA_MEM[🧠 Gestione Memoria Volatile]:::pa
    PA_MEM --> PA_MEM_VULN[🔓 <b>Dati sensibili in chiaro</b> nella RAM<br>Soggetti a Memory Scraping fino al Garbage Collector]:::pa
    
    PA --> PA_NET[🌐 Resilienza di Rete]:::pa
    PA_NET --> PA_NET_VULN[🛑 Dipendenza totale da connettività attiva<br>UI bloccata o errore 404 in caso di blackout]:::pa
    
    PA --> PA_INTEG[📦 Integrità Applicativa]:::pa
    PA_INTEG --> PA_INTEG_VULN[⚠️ Cache del browser vulnerabile<br>Nessun controllo binario sui file iniettati]:::pa

    PA --> PA_TELE[📊 Telemetria e Log]:::pa
    PA_TELE --> PA_TELE_VULN[💬 Log di debug dispersi e attivi in produzione<br>Briciole di pane informative per reverse engineering]:::pa

    %% Ramo Architettura Panzer v7.9.66+
    ROOT --> PZ[🪖 Motore Panzer v7.9.66+<br>Architettura Zero-Trust Resiliente]:::panzer
    
    PZ --> PZ_MEM[🧠 Gestione Memoria Volatile]:::panzer
    PZ_MEM --> PZ_MEM_SEC[🔐 <b>Key Wrapping & Session TTL:</b> Master Key protetta a riposo<br>tramite PBKDF2 / WebAuthn PRF + AES-GCM, sessionKeyStore con timer attivo e anti-rollback, sync key, slicing viste & purga in finally ☢️]:::panzer
    
    PZ --> PZ_NET[🌐 Resilienza di Rete]:::panzer
    PZ_NET --> PZ_NET_SEC[🛡️ <b>Offline Bunker Mode:</b> Dynamic Adaptive Network Resiliency<br>con UI di fallback e protocollo 🕳️ Black Hole]:::panzer
    
    PZ --> PZ_INTEG[📦 Integrità Applicativa]:::panzer
    PZ_INTEG --> PZ_INTEG_SEC[🔍 <b>Validazione Binaria, Hash & Visore:</b> getHash/X-PWA-Hash,<br>Magic Numbers, DNA Check su plaintext, PDF streaming multi-chunk con filtri ordinati v5.6 & PAdES/CAdES/P7M, Watermark 64×64 RS 28,22 GF256 + CRC32 & Sandbox Viewer]:::panzer

    PZ --> PZ_TELE[📊 Telemetria e Log]:::panzer
    PZ_TELE --> PZ_TELE_SEC[⚙️ <b>Telemetria Forense & Sterilizzazione Log 🕳️🏴‍☠️</b>]:::panzer
```

***

### ⚡ Strategia di Fetch : Regolatore di Flusso 🎭 Polimorfo a `5` Sezioni :

- ⚙️ Il motore adotta un algoritmo dinamico gestito dalla routine   
🔀🎭 `assegnaFlussoPolimorfo` per scongiurare il blocco dell'interfaccia in caso di connettività degradata ( *fenomeno della "Lie-Fi" 🤥🛜* ), orchestrato dai parametri di `CONFIG.networkResilient.profiles` e strutturato in **5 Sezioni operative distinte**:

<details>
<summary><b>🔹 🚥🌐 Profilazione Hardware della Rete ( `assegnaFlussoPolimorfo` ) :</b></summary>
<br>Il sistema calcola in tempo reale ⏱️ un punteggio di efficienza basato sui parametri hardware di <code>navigator.connection</code> ( downlink e RTT 📡 ), commutando istantaneamente la strategia di erogazione 🔀🎭 e mappando i limiti estratti dal dizionario dei profili :
<br><br>

| 📡 Profilo Rete | 📊 Limite Parallelismo (`limit`) | ⏳ Timeout di Connessione (`timeout`) | 🔀🎭 Strategia ed Erogazione Polimorfa |
| :--- | :--- | :--- | :--- |
| ⚡ **Ultrafast** | 📦 12 file | ⏱️ 15 secondi | Forza 🌐 `Network-First` (Massima freschezza asset dal server) |
| 🚀 **Fast** | 📦 8 file | ⏱️ 20 secondi | Forza 🌐 `Network-First` (Massima freschezza asset dal server) |
| 🐢 **Medium** | 📦 4 file | ⏱️ 45 secondi | 🌐 `Network-First` se cache vuota, altrimenti commuta su 🔄 `SWR` |
| 📉 **Low** | 📦 2 file | ⏱️ 90 secondi | Forza 🔄 `Stale-While-Revalidate` (Continuità via stiva locale 🗄️) |
| 🚨 **Verylow** | 📦 1 file | ⏱️ 120 secondi | **🚷👮‍♂️ Blocco d'ufficio dello Smart Sync 🔄** / Solo erogazione locale 🗄️ |

</details>

```mermaid
graph TD
    %% Definizione degli stili visivi per massima leggibilità
    classDef inizio fill:#1a1a1a,stroke:#113355,stroke-width:2px,color:#fff;
    classDef sezione fill:#1a1a1a,stroke:#333,stroke-width:2px,color:#fff;
    classDef successo fill:#1a1a1a,stroke:#28a745,stroke-width:2px,color:#fff;
    classDef recupero fill:#1a1a1a,stroke:#ffc107,stroke-width:2px,color:#fff;
    classDef errore fill:#1a1a1a,stroke:#dc3545,stroke-width:2px,color:#fff;

    %% FLUSSO DEL CICLO DELLE 5 SEZIONI
    A[📱 L'utente clicca o chiede una pagina] --> B(🚷 Sezione I: Pulizia & Validazione URI con validateAndSanitizeAssetPath)
    class A inizio;
    class B sezione;

    B --> C{📡 Sezione II: C'è Internet?}
    class C sezione;

    %% RAMO INTERNET PRESENTE
    C -- ⚡ Sì, Internet Funziona --> D[📥 Scarica i dati freschi dal Server]
    D --> E[🏦 Salva una copia protetta in Cassaforte con cifratura AES-GCM o Hash X-PWA-Hash]
    E --> F[✅ Mostra la pagina aggiornata all'utente]
    class D successo;
    class E successo;
    class F successo;

    %% RAMO INTERNET FALLITO / LIE-FI
    C -- 🐢 No / Internet Troppo Lento --> G(🔀 Sezione III: Fallback in Cassaforte / Magazzino)
    G --> H[🗄️ Prende la copia dalla cache principale o dal Magazzino]
    H --> I[🔐 Decifra con DNA Check oppure verifica X-PWA-Hash / isValidBlob v5.7 e 🧹 bonifica i buffer]
    I --> J[⚠️ Mostra la pagina salvata all'utente]
    class G recupero;
    class H recupero;
    class I recupero;
    class J recupero;

    %% GESTIONE IMMAGINI (SEZIONE IV)
    A --> K(🖼️ Sezione IV: Controllo Immagini & Varianti)
    class K sezione;
    
    K --> L{🔬 L'immagine principale si carica?}
    class L sezione;
    
    L -- ❌ No, errore caricamento --> M{📐 Esiste un'immagine alternativa variata?}
    L -- 🎯 Sì --> N[🟢 Mostra l'immagine originale]
    class N successo;
    
    M -- 🎯 Sì --> O[📦 Verifica variante e mostra l'alternativa]
    M -- 🚯 No --> P[📜 Inietta l'immagine di cortesia / BROKEN_BLOB]
    class O recupero;
    class P recupero;

    %% AVARIA TOTALE (SEZIONE V)
    J --> Q{🕵️‍♂️ Sia Internet che Cassaforte hanno fallito?}
    F --> Q
    class Q sezione;
    
    Q -- 🚨 Sì, Blocco Totale --> R(🏴 Sezione V: Schermata di Cortesia)
    R --> S[❌ Mostra Pagina d'Errore 503 generateErrorPage Sterile]
    class R errore;
    class S errore;
```

***
### 🔄 Ciclo di Sincronizzazione Intelligente ( `INIT_DB` & Universal Scanner ) :

- 📣 Attivato tramite messaggistica **IPC ✉️↔️📬** protetta (`event.origin === self.origin` e `CONFIG.ALLOWED_IPC_TYPES`) dall'evento `INIT_DB`, il motore di sincronizzazione esegue una validazione preventiva 🛡️, bonifica 🧹 e allineamento predittivo degli asset 📦 tramite logiche combinate:

<details>
<summary><b>🔹🚦 Validazione Anticipata, Epoca Atomica `activeSyncId`, Vincoli del Profilo & Abort Controller :</b></summary>
<br>Prima di alterare lo stato globale (<code>isSyncing</code>), il motore valida il limite massimo di risorse consentite (<code>MAX_ALLOWED_ASSETS = 500</code> su <code>overrideCoreAssets</code> 🛑), acquisisce un contatore d'epoca atomico <code>activeSyncId</code> (<code>mySyncId</code>) affinché il blocco <code>finally</code> di una sincronizzazione precedente o abortita non sovrascriva mai lo stato di un ciclo subentrato, e verifica lo stato del Caveau 🔐 (agganciando una chiave dedicata al sync <code>syncEncryptionKey</code> se il caveau è sbloccato, vincolata al segnale di abort e ripulita con <code>clearSyncKey()</code> su uscita, errore e <code>finally</code>). Successivamente interroga <code>getNetworkProfile</code> 📡: se il profilo è <em>Verylow</em> 🚨 o la rete decade 📉, il ciclo impone un blocco preventivo (<code>syncAbortController.abort()</code> 🛑) per non saturare la banda degradata dell'utente.
</details>
<details>
<summary><b>🔹🧠 Universal Scanner & Download in Parallelo :</b></summary>
<br>🔹 Sfrutta la routine <code>universalScanner</code> (ricorsiva fino a 12 livelli con protezione anti-JSON bomb 💣 e tetto massimo di 999 nodi) per scansionare il database 🗄️ e agganciare asset correlati.<br>🔹 Avvia lo scaricamento delle risorse tramite <code>smartDownload</code> 📥, rispettando il tetto massimo di file simultanei (<code>limit</code>). L'attesa dei download eseguiti in parallelo ⚡ è gestita tramite <code>Promise.race</code> con segnale di abort per neutralizzare memory leak 🧠 su dispositivi mobili 📱.
<br><br>
🔹 Eventuali interruzioni o blocchi del Caveau durante il sync rilanciano eccezioni gestite da un catch globale che azzera lo stato (<code>isSyncing = false</code> solo sull'epoca attiva), notifica <code>SYNC_RETRY</code> 🔄 quando opportuno e restituisce report dettagliati 📊 via <code>postMessage</code>.
</details>

***

## 🔍 Validazione Strict via SW Forensics `v5.7` ( `isValidBlob`, `createPdfFilterStream`, `scanPdfStreamStreaming` & `getHash` ) :

- ⚔️ Per sventare attacchi di *🍄 Cache Poisoning*, iniezioni di vettori malevoli 🗡️ o corruzioni dei flussi telematici, ogni risorsa binaria viene intercettata e sottoposta a una validazione sequenziale e rigorosa ( *Strict DNA Check* 🧬🔬 ) su tre scomparti stagni prima dell'ammissione nel Bunker 📦🛡️ o nel Magazzino 📦🔓, affiancata dalla verifica d'impronta `getHash` (`X-PWA-Hash`) per `userCache` e dall'iniezione sicura degli header HTTP difensivi (`injectSecurityHeaders` 💉🔰, con `COOP`, `Permissions-Policy`, `HSTS`, CSP base, gestione esplicita delle risposte vuote `204`/`304` e guardia su `response.bodyUsed`):

<details>
<summary><b>🔹 ⚖️📐 Controllo Dimensionale, Policy DNA PDF & Tolleranza :</b></summary>
<br>
Verifica in tempo reale ⏱️ della consistenza del file rispetto a <code>CONFIG.minSizeMap</code> (incluse le leve configurabili in <code>CONFIG.minSizeMap.pdf</code>: <code>rejectUndecodableFilters</code>, <code>rejectOnDecompressFailure</code>, <code>rejectSignedIfUndecodable</code> e <code>rejectOnInspectionLimit</code> secondo la regola <em>unknown ≠ safe</em>). Se il payload scende sotto il limite assoluto di sicurezza (<code>minAbsoluteByte</code>), l'asset viene rigettato d'ufficio ❌ prima di allocare RAM 🧠 per l'analisi binaria.
</details>

<details>
<summary><b>🔹 🧬 FASE 1 (TESTA) : Magic Numbers, Header Probe & Firme CAdES/P7M :</b></summary>
<br>
Ispezione forense 🕵️‍♂️ del segmento iniziale del file (fino a 4096 byte). Verifica la corrispondenza delle firme esadecimali (<code>magicNumbers.header</code> 🔢) per formati WEBP, JPEG, PNG, SVG e buste CAdES/P7M (ASN.1 <code>3082</code>/<code>3081</code>, MIME <code>pkcs7</code>/<code>p7m</code>/<code>smime.p7m</code>), bloccando tentativi di MIME-sniffing 🚫🔖👃 o file poliglotti ed eseguendo controlli rigorosi su tag/eventi ostili negli SVG (anche oltre <code>maxSvgBytes</code> a <code>2 MB</code>).
</details>

<details>
<summary><b>🔹 ⚓ FASE 2 (CODA) : Marcatori di Chiusura (Anti-Append Attacks & PAdES) :</b></summary>
<br>
Ispezione chirurgica degli ultimi byte (<code>maxFooterBytes</code>): <code>(4096 byte per image, 16384 byte per pdf, 8192 byte per universal)</code> per intercettare attacchi di accodamento ( <em>Append Attacks</em> 🪝⚔️ ) verificando i marcatori standard di chiusura (es. <code>%%EOF</code> per i PDF 📄, <code>IEND</code> per i PNG 🖼️) e rilevando firme PAdES (<code>/ByteRange</code> / <code>/Type /Sig</code> / SubFilter / <code>/Contents</code>) con flag <code>isSignedDocument</code> / <code>signatureKind</code>.
</details>

<details>
<summary><b>🔹 🪵 FASE 3 (CORPO) : Analisi Profonda PDF, Ramo PAdES/CAdES/P7M & Decompressione Streaming Multi-Chunk (`createPdfFilterStream` & `scanPdfStreamStreaming` `v5.7`) :</b></summary>
<br>
🕵️ Ispezione euristica eseguita sui PDF 📄 e documenti firmati (con eventuale <code>skipPdfStreamScan</code> su CAdES puro senza magic PDF se consentito dalla policy e wiring di <code>shouldRejectUndecodableStream(signed)</code>). Tramite <code>readStreamFilters</code>, <code>createPdfFilterStream</code> e <code>scanPdfStreamStreaming</code> (<code>TransformStream</code> + <code>DecompressionStream</code> su blocchi da <code>1 MB</code> senza caricare l'intero file in RAM, con overlap testuale di <code>64</code> caratteri tra i frammenti decompressi e controllo token-safe <code>/js</code>) decomprime progressivamente gli stream PDF multi-chunk anche con catene di filtri ordinate (<code>ASCIIHexDecode</code>, <code>ASCII85Decode</code>, <code>RunLengthDecode</code>, <code>LZWDecode</code> con gestione <code>/EarlyChange</code> e <code>FlateDecode</code> <code>deflate</code>/<code>deflate-raw</code>, risolvendo alias <code>/AHx</code>, <code>/A85</code>, <code>/LZW</code>, <code>/Fl</code>, <code>/RL</code> e offuscamenti esadecimali <code>/#46lateDecode</code>) fino al limite <code>MAX_OUTPUT_BYTES</code> (<code>maxDecompressedSize * 4</code>) cercando pattern malevoli 🚨 (<code>/javascript</code>, <code>/js</code>, <code>/launch</code>, <code>/submitform</code>, <code>/importdata</code>, <code>/uricall</code>, <code>/openaction</code> ecc.). Adotta inoltre una politica fail-soft su errori transitori di decompressione o <code>Content-Length</code> non allineato quando l'header <code>%PDF-</code> è valido, mantenendo il rigetto su stream non ispezionabili (<code>/Encrypt</code>, filtri indiretti <code>N G R</code>, <code>ObjStm</code> con <code>/Predictor > 1</code>) o superamento dei limiti d'ispezione secondo la politica configurata.
</details>

<details>
<summary><b>🔹 🧬🗄️ Impronta & Verifica `userCache` (`getHash` & `X-PWA-Hash`) :</b></summary>
<br>
In scrittura (<code>processAndStore</code>), le risorse non cifrate destinate a <code>userCache</code> 🗄️ ricevono l'header <code>X-PWA-Hash</code> calcolato da <code>getHash</code> (<code>mode: 'sign'</code>) sul payload vincolato a contesto (<code>path</code>, <code>type</code>, <code>date</code>, <code>lastMod</code>) e al salt deterministico derivato dalla <code>encryptionKey</code> 🔑 in RAM (<code>PANZER_USERCACHE_SALT_V1</code> con IV fisso dedicato). In lettura e sulle varianti immagine 🖼️, se il Caveau è sbloccato 🔓 viene verificata l'impronta (<code>mode: 'verify'</code>); se il Caveau è bloccato 🔒 (o manca il tag), viene eseguito il fallback forense <code>isValidBlob</code> <code>v5.6</code> 🔬🧬, con rimozione protetta (<code>try/catch</code>) in caso di manomissione o corruzione.
</details>

<details>
<summary><b>🔹 ⏳💤 Ottimizzazione Adattiva CPU ( Thermal Shield `waitTillIdle` ) :</b></summary>
<br>
Prima dell'elaborazione pesante dei PDF 📄, la funzione invoca <code>waitTillIdle</code> 🌡️🛡️ calcolando il <em>drift</em> dell'Event Loop per introdurre una micro-pausa dinamica proporzionale allo stress della CPU 🧠, prevenendo il blocco hardware ⚙️.
</details>

<details>
<summary><b>🔹 🧼 Bonifica Ermetica della Memoria Volatile :</b></summary>
<br>
In un blocco <code>finally</code> blindato 🛡️, tutti i buffer di transito in RAM 🧠 (<code>headerBuffer</code>, <code>tailBuffer</code>, <code>activeBuffers</code>, buffer di calcolo hash/salt, buffer dello streaming/decompressione PDF, buffer del test canarino 🐤 e byte grezzi di sessione 🔑) vengono sovrascritti fisicamente tramite l'invocazione nativa <code>.fill(0)</code> 🧹 dopo la creazione dei relativi <code>Blob</code>/<code>Response</code> (Anti-Memory Inspection 🕵️❌).
</details>

```mermaid
graph LR
    %% Definizione degli Stili
    classDef startEnd fill:#000000,stroke:#1c7ed6,stroke-width:3px,color:#ffffff,font-weight:bold;
    classDef process fill:#000000,stroke:#868e96,stroke-width:2px,color:#ffffff;
    classDef dsc fill:#000000,stroke:#f59f00,stroke-width:2.5px,color:#ffffff,font-weight:bold;
    classDef active fill:#000000,stroke:#0ca678,stroke-width:3px,color:#ffffff,font-weight:bold;
    classDef err fill:#000000,stroke:#c92a2a,stroke-width:3px,color:#ffffff,font-weight:bold;

    subgraph COL_1 [1. INPUT & DIMENSIONE]
        A([📥 START: isValidBlob v5.7]) --> B{Response / Blob?}
        B --> C[Estrai Blob & Calcola minSize]
        C --> D{Size < minSize?}
        D -- Sì --> E[⚠️ Scarta]
        D -- No --> F[Alloca Buffer]
    end

    subgraph COL_2 [2. FASE 1 & 2: TESTA E CODA]
        F --> G[Fase 1: Magic Numbers Header]
        G --> H{Header Valido?}
        H -- No --> I[🚨 Err Testa]
        H -- Sì --> J[Fase 2: Footer / %%EOF]
        J --> K{Footer Valido?}
        K -- No --> L[🚨 Err Coda]
        K -- Sì --> M[Fase 3: Corpo & PDF Stream]
    end

    subgraph COL_3 [3. FASE 3: PDF STREAMING v5.6]
        M --> N{È PDF / Stream?}
        N -- Sì --> O[⏳ waitTillIdle + scanPdfStreamStreaming Filtri Ordinati]
        O --> P{Pattern Malevolo / Stream Non Ispezionabile?}
        P -- Sì --> Q[🚨 Pattern / Errore Rilevato]
        P -- No --> R[valid = true]
        N -- No --> R
    end

    I --> S
    L --> S
    Q --> S
    R --> S

    subgraph COL_4 [4. BONIFICA & END]
        S[Blocco Finally: wipeRAM] --> T[⚡ Uint8Array.fill 0 su tutti i buffer]
        T --> U([📤 END: Result valid/blob/response])
    end

    class A,U startEnd;
    class C,F,G,J,O process;
    class B,D,H,K,N,P dsc;
    class E,I,L,Q err;
    class M,T,R active;
```

***
### 📦 Gestione dei Magazzini e della Memoria ( Key Wrapping & Vault ) :

- ⚙️ Il sistema opera una separazione netta dello storage logico locale 🗄️, protetto da crittografia hardware-assisted 🔐 e IndexedDB (`PWA_Vault` 🏦):

<details>
<summary>➡️ <strong>Sicurezza Volatile in RAM 🧠, Key Wrapping 🔑🎁, Session TTL ⏳🔑 & Continuità Sync 🔑📥 :</strong></summary>

- 🔑 Sul `ServiceWorker.js` (`v7.9.66+`), la **Master Key** non risiede in chiaro ma viene protetta a riposo su IndexedDB 🗄️ tramite il pacchetto `wrapped_master_key` derivato dai byte del PIN inserito dall'operatore (**PBKDF2** `900.000` iterazioni con fallback `100.000`, `SHA-256`, lockout PIN unificato via `registerPinFailure` in `getStoredKey`, validazione PIN `validateNonTrivialPin` 16–32 caratteri e blocco anti-sovrascrittura `ANTI-OVERWRITE`) e tramite **WebAuthn PRF 🔐🧬** (`prf_wrapped_master_key` derivato via **HKDF-SHA256** con dominio `PANZER_WEBAUTHN_PRF_KEK_V1` e salt casuale), con separazione esplicita degli errori PIN/PRF, coda mutex FIFO `enqueuePinOperation` sulle mutazioni di stato/PIN/PRF, helper centralizzati con anti-hammering (`PRF_MIN_INTERVAL_MS = 500 ms`, `getMaxPrfAttempts`, `getPrfMinIntervalMs`, `touchPrfAttemptGate`, `GET_PRF_CONFIG` con `prfLocked`, `REPORT_PRF_FAILURE`), contatore biometrico separato e non distruttivo (`MAX_PRF_ATTEMPTS = 9`), slicing esatto delle viste (`byteOffset` / `byteLength`), bonifica sistematica in `finally` (`.fill(0)` 🧹), filtro online a caveau chiuso 🔒🌐 (`CONFIG.VAULT_CLOSED_CODE_EXTENSIONS_ONLINE_ONLY`), verifiche anti-CSRF su `fetch`, pagine autonome tematizzate runtime via `UI_THEME` / `SET_UI_THEME` (`generateUnlockPage` `v2.5` con verifica sessione prima del form e nonce CSP, e `generateErrorPage` `v2.5` con segnalazione email a nonce monouso 🖥️), `sessionKeyStore` con TTL a 10 minuti, timer attivo `sessionExpiryTimer`, epoca atomica `vaultLockEpoch`, protezione contro il rollback dell'orologio di sistema 🕰️ e bonifica esplicita dei `rawBytes` (`fill(0)` 🧹) per la continuità durante l'ibernazione del Service Worker, e continuità della chiave dedicata (`syncEncryptionKey` su `performSync` / `smartDownload` / `encryptBlob` con epoca `activeSyncId`, pulita con `clearSyncKey()`) per completare i download massivi già avviati senza estendere il TTL globale.
- 🔏 Lato client (`SDK v2.4.0.0` / `VaultManager v1.2.3` & `APP v2.4.7.0` con derivazione `DEV-ID` 🫆 forense via HMAC-SHA256, `deepFreeze` ricorsivo su `PIN_MODAL_THEME` ❄️🛡️ e intestazioni JSDoc con emoji 📚✨), `PanzerVaultManager` gestisce il controllo di stato all'avvio/refresh (`initVaultCheck` con guardia anti-rientro e retry con backoff fino a 5 tentativi per il restore sessione offline/Android, oltre alla pipeline temi `UNLOCK_PAGE_THEME`, `ERROR_PAGE_THEME`, `INCOGNITO_MODAL_THEME`, `CACHE_WIPE_MODAL_THEME`, `PURGE_SUCCESS_MODAL_THEME` e `DEF_PLACEHOLDER_LOGO` sigillati con `deepFreeze`, rilevamento coerente dello stato di blocco e ascolto di `pageshow`/`controllerchange`), il blocco automatico in background dopo 60 secondi su desktop e Chrome mobile (`visibilitychange`, `pageshow`, `focus` con timestamp persistente), gli avvisi dedicati di chiusura Caveau 🔒🔔, inattività del visore (`VIEWER_IDLE_MS` 👁️⏳) e tetto massimo di consultazione (`VIEWER_MAX_SESSION_MS` ⏱️🔒), la guardia *single-flight* (`_promptUnlockIfLocked`) che previene doppi prompt PIN/Passkey offline o al rientro dal background e l'allineamento PRF end-to-end (`_getPrfConfigFromSW`, `getPrfConfig`, `_sendPrfUnlockToSW`, `_reportPrfFailureToSW`, `prfLocked` / `prfRateLimited` in UI e catena di fallback multilivello `platform` -> esterno `USB/NFC/QR` -> PIN).
- 🔒👁️ **Visore Isolato Sandbox (`js/sandbox_viewer.js` v1.6.3.0) & Analisi Forense Offline 🔍🧪 (`PANZER_ANALISI_FORENSE_DEMO.html` `v3.8`):** Rendering protetto in `iframe` (`sandbox="allow-scripts"`) con **PDF.js 6.2.108 📄** confinato nell'`iframe`, canale `MessageChannel` 🔌 autenticato con `nonce`, **watermark forense 64×64 💧🫆** (payload 32 byte con ECC `RS(28, 22)` su `GF(256)` + `CRC32` ancorato al `DEV-ID` HMAC), kill-switch anti-tampering DOM (`MutationObserver` 🚨🛑), assenza di script inline e di `innerHTML` (uso esclusivo di `replaceChildren()` e `DocumentFragment`), zeroization della RAM (`Uint8Array.fill(0)` 🧹) alla chiusura e verifica forense offline tramite `PANZER_ANALISI_FORENSE_DEMO.html` `v3.8` (catena `runGridLock` / `runPhotoLock` / `runPhotoTiles`, residuo *High-Pass* con riquadro verde e modale dettaglio tag `openTagModal`, validazione formati/magic bytes `isSupportedImageBlob`, recupero ECC `RS(28, 22)` su `GF(256)`, `💻 Rileva PC` o selettori manuali + calcolo/confronto del `DEV-ID` dal PIN Break-Glass 🔨🔐).
- 🕳️ **Protocollo Black-Hole :** Ogni anomalia runtime viene catturata tramite `createCleanError`, sterilizzando gli stack trace per prevenire reverse engineering 🕵️❌ e restituendo risposte HTTP coerenti (`403` / `404` / `500` / `generateErrorPage`) o `503` con corpo `null` su richieste `HEAD` nel Critical Fallback Block (con `await CoreAssets_Destroy_Caches()` 🧹🗄️ su risorsa critica non recuperabile a rete attiva).
- 🧼 **Pacchetti Binari** 📦0️⃣1️⃣: I buffer temporanei di transito, sessione, test canarino 🐤 e cifratura (`encryptBlob`, `decryptBuffer`, `getStoredKey`, `getHash`, `sessionKeyStore` e Cache Hit Layer / varianti / placeholder 🖼️) vengono sovrascritti forzatamente tramite `.fill(0)` 🧹 dopo la creazione dei relativi `Blob`/`Response` (Anti-Memory Inspection 🕵️❌).

</details>

<details>
<summary><b>🔹📦🛡 ( Bunker ), mappato in `CONFIG.cacheName` (`PA_PANZER_ENGINE_v7.9.66`)</b></summary>
<br>Area protetta 🛡️ per i file core e d'infrastruttura ⚙️. Le risorse subiscono cifratura simmetrica AES-GCM a 256 bit 🔐. In lettura offline 📴, il Service Worker decifra al volo 🔓, esegue il DNA Check `v5.7` sul plaintext 🔬🧬, bonifica la RAM 🧹 e serve il file con header personalizzati 💉🔰.
</details>

<details>
<summary><b>🔹📦🔓 ( Magazzino ), mappato in `CONFIG.userCacheName` (`user_PA_PANZER_ENGINE_v7.9.66`)</b></summary>
<br>Area sussidiaria 🗄️ per risorse utente dinamiche 📱, vincolate al Time-To-Live (TTL) di 7 giorni (`CONFIG.userCacheTTL` ⏳), marcate con impronta `X-PWA-Hash` (`PANZER_USERCACHE_SALT_V1`) vincolata a contesto/salt in scrittura e verificate in lettura/varianti a Caveau sbloccato 🔓 con fallback a `isValidBlob` `v5.7` 🔬🧬 a Caveau bloccato 🔒.
</details>

***
### 🧬 Routine di Factory Reset, Messaggistica Frontend e Re-Installazione Totale (Canary Check)
Il motore implementa una logica di tolleranza ai guasti 🛠️ di tipo distruttivo-rigenerativo 💣🔄 interamente sincronizzata con l'interfaccia utente 🖥️:

<details>
<summary><b>🔹🐤🗄️ Canary Vault Check (`deepVaultValidation`):</b></summary>
<br>All'attivazione e a intervalli regolari (`verifyVaultIntegrity`), viene eseguito un test crittografico 🔐 sul vettore statico `vaultCanaryText` 🐤💎 (anche quando la chiave è già presente in RAM, supportando sia `wrapped_master_key` sia `prf_wrapped_master_key`) con gara adattiva protetta da `waitTillIdle` 🌡️🛡️ e bonifica in `finally` 🧹 dei buffer del test canarino in `getStoredKey`. Se fallisce 🚨, solleva un `VAULT_COMPROMISED_AND_CLEANED` ed esegue un wipe preventivo 💣.
</details>
<details>
<summary><b>🔹🗄️🔥 Tabula Rasa Immediata & Evacuazione Core:</b></summary>
<br>In caso di aggiornamento radicale o violazione 🚨 (`Destroy_ALL_Caches`), il sistema purga i database 🗄️💥, reimposta stato, `globalPlaceholderBlob` / `globalPlaceholderPromise` e sessione ⏳🔑 (con timer attivo `sessionExpiryTimer`, epoca atomica `vaultLockEpoch` e controllo anti-rollback orologio 🕰️) e invia un broadcast `CORE_UPDATE_RELOAD` 🔄 a tutti i client.
</details>

***
## 🛠️ Diagramma Globale (Fetch & Sync Engine v7.9.66+)

```mermaid
graph TD
    subgraph FETCH_EVENT ["📡 Evento Fetch: Intercettazione Richiesta Client"]
        A["📱 Richiesta Client (FetchEvent)"] --> B["🔍 Parsing URL & Normalizzazione (normalize)"]
        B --> C["🛡️ Filtri di Sicurezza (Schema, Metodo, Anti-CSRF, Origin)"]
        
        C -->|No| D["⏩ Ignora / Delega al Browser"]
        C -->|Sì| E["🛠️ Controllo /favicon.ico"]
        
        E -->|Sì| F["Response 204 (No Content)"]
        E -->|No| G["🗄️ Apertura Cache (Bunker / Magazzino)"]
        
        G --> H["📦 Verifica Esistenza Cache (existsInMain / cached)"]
        
        H --> I["🧬 Valuta assegnaFlussoPolimorfo"]
        
        I --> J["🎯 Strategia Esecutiva Rilevata"]
        
        %% SCENARIO 1: SWR / NETWORK FIRST
        J -->|SWR / NetworkFirst| K["⚡ Attiva SWR_SAVE o NetworkFirst"]
        K --> L["🌐 checkRealOnline fetch"]
        L -->|Sì| M["📥 fetch() di Rete con Timeout & AbortController"]
        M -->|OK 200| N["💉 injectSecurityHeaders() (COOP, HSTS, CSP, guardia 204/304 & bodyUsed)"]
        N --> O["⚙️ processAndStore() + isValidBlob v5.7() + Cifratura AES-GCM / X-PWA-Hash"]
        
        %% CACHE HIT / FALLBACK LAYER
        I --> T["🗄️ Risorsa Trovata in Cache (cached)"]
        
        T -->|Sì| U["🔐 Verifica X-PWA-Encrypted == true"]
        U -->|Sì| V["🔑 verifyVaultIntegrity() + decryptBuffer() + DNA Check v5.7 & Bonifica"]
        V -->|Successo| W["🔓 Rilascia Response Decrittata (Bunker-Decrypted)"]
        V -->|Errore| X["🚨 Elimina risorsa corrotta + Response 403/404/500 o ErrorPage"]
        U -->|No| Y["📦 Verifica X-PWA-Hash (Caveau sbloccato) o isValidBlob v5.7 (Caveau bloccato)"]
        Y -->|Valido| Y_OK["✅ Rilascia Cache Magazzino"]
        Y -->|Manomesso / Corrotto| X
        
        T -->|No| Z["🛸 Tentativo Ricerca Variante Alt (.webp, .jpg, .png, ecc.)"]
        Z -->|Trovata| Z_CHK["🧬 Verifica Hash / isValidBlob v5.7 Variante + Bonifica"]
        Z_CHK -->|Valida| AA["📥 Eroga Risorsa Variante"]
        Z_CHK -->|Manomessa / Corrotta| Z
        Z -->|Non Trovata| AB["🖼️ Controllo Tipo (Immagine o HTML)"]
        
        AB -->|Immagine| AC["🖼️ Eroga Placeholder / GLOBAL_BROKEN_BLOB"]
        AB -->|HTML| AD["🖥️ generateErrorPage (Pagina 503 Sterile CSP)"]
    end

    style A fill:#1f4e79,stroke:#fff,stroke-width:2px,color:#fff
    style I fill:#2e75b6,stroke:#fff,stroke-width:2px,color:#fff
    style W fill:#70ad47,stroke:#fff,stroke-width:1px,color:#fff
    style Y_OK fill:#70ad47,stroke:#fff,stroke-width:1px,color:#fff
    style X fill:#c00000,stroke:#fff,stroke-width:2px,color:#fff
    style AD fill:#c00000,stroke:#fff,stroke-width:2px,color:#fff
```

***

[↩ Torna alla Home](Home) 🏠

👈 📄 **[Capitolo 1:<br>Introduzione alla PWA ed EUPL v1.2](1-introduzione)**
 - 👨‍⚖️📜 Analisi dei requisiti legali, conformità al CAD (Art. 68/69) e filosofia dello sviluppo 🍦 Vanilla JS senza framework esterni.

👉 💡 **[Capitolo 3:<br>Note Finali ed Esempi di Utilizzo nella PA](3-utilizzo)**
 - 🏛️📵 Casi d'uso reali per la digitalizzazione degli Enti Locali e gestione dei servizi offline sul territorio.