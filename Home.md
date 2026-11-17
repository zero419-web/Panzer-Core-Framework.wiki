![LOGO](https://img.shields.io/badge/Introduzione_:-Manuale_Guida-210387)

# 📚 Wiki Ufficiale:<br>⚙️🪖 Panzer-Core-Framework

## 📢 Benvenuti nella *Documentazione tecnica Ufficiale !*
> [!IMPORTANT]
> 🌐 Compatibilità Motore del Browser.
> 
> **ℹ️ Nota:** 
> 
>    - 🏗️ Il progetto è ottimizzato per l'esecuzione nativa in ambienti basati su motore :
>       - **🌐 Google Chrome / Chromium ✅** 
>           - ⚙️ Motore: **js `V8` 🆗**
>       - **🧭 Safari Improved ☑️**
> 
> - ⚠️ **Nota:** Altri motori `js` possono non essere compatibili...
>

> [!NOTE]
> ℹ️ **Stato della Documentazione**:
>   - **📚 Wiki:** `v2.7.0`

### `⚙️ il CORE = Service Worker`<br>**( SW )** di questa *PWA =*<br>`Progressive Web App`   
Applica la filosofia:        
🔐 **Zero-Trust** & 🔬 **SW Forensics**    
alla connettività di rete 📡🌐, garantendo l'isolamento dei   
🔀 flussi e la continuità in contesti isolati.

---


> [!NOTE]
> 💡 La demo live serve per provare immediatamente: la resilienza, la modalità bunker, ecc...
> 
<h2 align="center">
 <a href="https://zero419-web.github.io/Panzer-Core-Framework/">
  <strong>
    👁️‍🗨️ SDK DEMO - On-line 🌐
  </strong>
 </a>
</h2>

---

> [!IMPORTANT]
> 🤝 **Contribuire**:
> - 🐞 Per bug o migliorie CAD <br> apri una [Issue](https://github.com) o una Pull Request.

---

> [!NOTE]
> - 📖 Nota Metodologica e Approccio Ingegneristico...
>
> 📘 **Nota di conformità e sicurezza:**  
La presente documentazione utilizza la terminologia standard del paradigma:   
> - 🟣 **Purple Teaming** e della       
>   🛡️ **Defense in Depth :**
>     * ( *sicurezza proattiva e difensiva* ).
>       
> 📣 L'uso di analogie e metafore :   
> - 🚀🪖 **Balistiche / Militari**    
> descrive formalmente le contromisure di indurimento applicativo ( **Software Hardening** 🪨 ) implementate nativamente nel   
> codice ( 🍦 **Vanilla JS** ) a tutela dell'integrità dei    
> 💾🏛️ **Dati della Pubblica Amministrazione**, in piena conformità con le linee guida    
> 📜 **AgID** e il *Codice dell'Amministrazione Digitale.*

---

> [!TIP]
> ➡️ Benvenuto!
> - 💥 Se riscontri crash...
>   - 🧹🔄 pulisci la cache o forza l'aggiornamento del **Service Worker** per riallineare la Stiva 🏬 alla Versione Corrente...

---

## ℹ️ **Introduzione :**<br>⚙️ **CORE : Panzer v7.9.16+** 🪖

![LOGO](https://img.shields.io/badge/Logo-⚙️🪖_CORE_PANZER_v7.9.16+-1f4e79)
<p align="center"><img src="https://raw.githubusercontent.com/zero419-web/Panzer-Core-Framework/main/sw_logo.svg" width="200" alt="Core Panzer v7.x+ - Logo"></p>

---

> [!NOTE]
> ℹ️ **Stato del Progetto :**
>   - `( Stable )`
>     - **Service Worker :**
>       - ⚙️ **CORE:** 
>         - `🪖 Panzer v7.9.16+`
>     - **Client SDK & App :**
>       - 🌀 **SDK:** `v2.3.7`
>       - 📊 **APP:** `v2.4.2`
>
> - 📄 **Licenza :**
>   - 🇪🇺📜 👉 [EUPL v1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12)
>
> - 🏛️ **PA Compliance :**
>   - 📜 **AgID / CAD Art.** `68-69`.
>   - 📜 **GDPR Art.** `5 / 25 / 32`.
>
> - 🔒 **Security :**
>   - 🔐 Zero-Trust
>   - 🔑 AES-GCM 256-bit (Pin-Protected Key Wrapping)
>   - 🫙 RAM Isolation 🧹
>   - 🐤 Canary String 💎
>   - 🔬🧬 SW Forensics 🕵️
>   - ❌⏱️ Anti-Timing Attack
>   - 🚫🕳️🏴‍☠️ Anti-Profiling
>

---
### 🏆 La Dottrina : 
- ⚙️ L'architettura del motore non considera l'ambiente d'esecuzione del   
browser ( *Client-Side* ) come una    
🫙🪱 **Sandbox** intrinsecamente sicura, ma come un **Territorio ostile** ☠️, *potenzialmente compromesso o instabile.*    
La continuità operativa e la 🛡️💾 **Protezione del dato sensibile della Pubblica Amministrazione** vengono garantite attraverso la scomposizione geometrica del flusso telematico.

- 🔐 **Filosofia Zero-Trust Radicale ( Mai fidarsi, verificare sempre )**
Nelle architetture **PWA tradizionali**, il Service-Worker si fida cecamente delle risposte del Network o dell'integrità dei Database locali.
   
### **Il Paradigma di** *Panzer v7.9.16+* 🪖 **:**

   - 🫙🔑 **Isolamento della Chiave & Pin-Protected Key Wrapping :**
      - La `🔑💨 KEY` crittografica non è semplicemente non esportabile in RAM, ma viene protetta a riposo su IndexedDB mediante un pacchetto cifrato (`wrapped_master_key`) derivato dai byte del PIN inserito dall'operatore tramite **PBKDF2 (100.000 iterazioni, SHA-256)**, staccandosi da qualsiasi persistenza in chiaro e richiedendo la validazione asincrona della stiva tramite il modulo `PanzerVaultManager`.

   - 🚧⏱️ **Sbarramento - ( Anti-Timing Attack ) :** 
      - 💾 Il database locale non viene considerato infallibile.
      - ⚙️ Il motore implementa una 🏁 gara asincrona contro un ⏱️ timeout casuale **calcolato sul reale stress della CPU.**  
Questo meccanismo esclude i falsi positivi causati da freeze hardware dell'I/O e intercetta all'istante le **rimozioni dolose dei record** eseguite tramite manipolazione a caldo.

- 🔬🕵️ **SW Forensics** <br> ( *Ispezione Binaria Sequenziale* ):
   - 📦🚀 Ogni risorsa in transito verso il Cache Storage o verso il rendering a schermo deve superare la validazione forense prima di ricevere il visto di conformità 📄🪪 :
      - 1 ( 🚫🔖👃 *Anti-MIME-Sniffing* ).
      - 2 ( 🚫🪝⚔️ *Anti-Append Attack* ).
      - 3 ( 🕵️⚙️📄 *Analisi Euristica PDF* — con sbarramenti estesi fino a 50MB ). <br><br> ℹ️ **Nota :** `migliorata dalla versione 7.8+ e perfezionata nella v7.9.16+ di Panzer 🪖.`

- 🫙🔀 **Isolamento Compartimentato** dei Flussi e Continuità Cautelativa
Il ciclo di vita degli eventi di fetch è segregato all'interno del Fetch Strict Layer, un'architettura di instradamento a `5` sezioni indipendenti.
   - 🔀🌐 **I flussi telematici vengono normalizzati**, depurati dai parametri di query ed instradati dinamicamente in base alla telemetria hardware del segnale di rete.

- 🇮🇹🏛️ **Indipendenza e Longevità Istituzionale ( CAD & AgID ).**

Il ⚙️🪖 motore **Panzer v7.9.16+** (supportato da SDK v2.3.7 e App v2.4.2) è ingegnerizzato seguendo il principio di sovranità tecnologica :

- **🟢 Zero Vendor Lock-in :** 100% codice nativo Vanilla JS. 🍦   
L'assenza totale di librerie o framework di terze parti azzera la superficie d'attacco sulla Supply Chain ⛓️, **garantendo conformità assoluta all'Art. 69 del CAD per il riuso software nella PA** e superando i rigidi capitolati di ispezione e censimento su **Developers Italia.**

---
> [!WARNING]
> 📦🚨 **PROTOCOLLO DI BLINDATURA IN PRODUZIONE** <br> ( *OVERRIDE NATIVO DEGLI INTERCETTORI GLOBALI* )
> 
> Al fine di garantire la massima conformità ai paradigmi di sicurezza logica    
> 🔐 **Zero-Trust** e impedire operazioni non autorizzate di **Reverse Engineering**, manipolazione dei flussi o la fuga di informazioni sensibili tramite la        
> 📊🛠️ **Console del Browser** in ambiente di produzione :
>
> 🏛️ **Tale architettura consente  all'Istruttore Informatico 🧑‍💻 dell'Amministrazione o ai tecnici ispettivi** degli organi preposti ( **AgID / Developers Italia / ACN** ) 🏛️  
> di eseguire il collaudo visivo e l'audit completo nei **DevTools** 🛠️ e, successivamente, **attivare la blindatura nativa** dell'applicazione per l'esercizio pubblico.
>
> ℹ️ **L'Ente in fase di deployment definitivo deve applicare perentoriamente questo interruttore di inibizione globale.** O usare inibitori simili, per la **blindatura di sicurezza.**
> 

<details>
<summary><b>🔹 ⚙️🔨🏛️ Logica di inibizione a carico dell'Ente e dell'Appaltatore ( OVERRIDE DEI CANALI DI TELEMETRIA E LOGGING FORENSE ) :</b></summary>
<br>

```javascript
// Logiche per il REGISTRO FORENSE !
/**
 * @description 💾 Memorizzazione globale dei descrittori nativi prima di eseguire l'override.
 * Garantisce che le funzioni di rete e di pulizia possano rompere la ricorsione in ogni momento,
 * isolando i flussi diagnostici standard dalle sottomissioni remote verso l'Ente.
 */
const originaleConsoleWarn = console.warn;
const originaleConsoleError = console.error;

/**
 * @fileoverview 📄 REGISTRO DI CONFIGURAZIONE INTERNA E PARAMETRICI DI CONTROLLO
 * @module PA_Audit_Bunker/Config
 * @description Definisce i vincoli strutturali, l'endpoint telematico di destinazione,
 * i tracciati URI fittizi delle risorse in cache ed i profili di tolleranza di rete.
 * Rispetta i dettami di interoperabilità e resilienza richiesti dai capitolati della PA.
 */
const AUDIT_CONFIG = {
    /** * @description Endpoint istituzionale per il conferimento dei tracciati di auditing. */
    endpointTelemetria: "https://sicurezza.comune.local/api/v1/telemetry",

    /** * @description Prefisso fittizio normalizzato per il transito e lo stivaggio molecolare dei log. */
    pathFintoLog: "pa_audit_bunker/log_",

    /** * @description Intestazioni formali per la validazione strict dei payload e dello stato crittografico. */
    headersFormali: {
        origin: "Cache-Bunker-Panzer",
        contentType: "application/json",
        headerCifrato: "X-PWA-Encrypted",
        headerData: "X-PWA-Date",
        headerProvenienza: "X-PA-Audit-Origin"
    }
};

/**
 * @function blindaTelemetriaPA
 * @description ⚙️🔨🏛️ Inibisce i canali di logging ordinari per prevenire l'esposizione di dati 
 * sensibili in ambiente di produzione (Anti-Data-Leakage). Forza l'intercettazione e l'elevazione
 * forense delle anomalie verso la cache e l'endpoint di controllo.
 */
function blindaTelemetriaPA() {
    // ⚠️ Inibizione perentoria dei canali diagnostici standard per prevenire data leakage in locale
    console.log = function() {};
    console.info = function() {};

    /**
     * @method console.warn
     * @description ⚠️ Intercettore globale dei messaggi di avviso e anomalie di transito.
     * Incapsula la traccia sul canale nativo e devia il payload sul buffer criptato di cache.
     */
    console.warn = function(...args) {
        originaleConsoleWarn.apply(console, ["[⚠️ WARNING PA ADAPTER]", ...args]);
        const messaggioWarn = args.join(" ");
        if (typeof spedisciLogAllEnte === "function") {
            spedisciLogAllEnte({
                timestamp: Date.now(),
                livello: "WARN_SECURITY_INSPECTION",
                payload: messaggioWarn
            });
        }
    };

    /**
     * @method console.error
     * @description 🚨 Intercettore globale delle eccezioni fatali e delle violazioni di integrità.
     * Vincola l'Ente alla tracciabilità perentoria dei crash ai fini della responsabilità oggettiva.
     */
    console.error = function(...args) {
        originaleConsoleError.apply(console, ["[ 🚨 CRITICAL PA ADAPTER ]", ...args]);
        const messaggioErrore = args.join(" ");
        if (typeof spedisciLogAllEnte === "function") {
            spedisciLogAllEnte({
                timestamp: Date.now(),
                livello: "FATAL_SECURITY",
                payload: messaggioErrore
            });
        }
    };
}

/**
 * @function spedisciLogAllEnte
 * @async
 * @description 🏛️🔐 Riceve la telemetria forense, eleva il metadato e la blinda d'ufficio
 * all'interno del magazzino cache criptato del Panzer prima di ogni transito di rete.
 * @param {Object} logPayload - Oggetto strutturato contenente i metadati dell'evento.
 */
async function spedisciLogAllEnte(logPayload) {
    try {
        // 🔒 Elevazione del livello di sicurezza prima della storicizzazione locale
        logPayload.livello += "_BUNKER_ARMED";

        // 💾 PERSISTENZA BLINDATA IN CACHE D'UFFICIO
        if (typeof stivaLogInCache === "function") {
            await stivaLogInCache(logPayload);
        } else {
            originaleConsoleError.apply(console, [
                "[🚨 PA AUDIT - VAULT LOCKOUT]", 
                "Sottosistema di persistenza volatile in Cache non accessibile!"
            ]);
        }
    } catch (criticalError) {
        // Blocco di emergenza assoluta: usa il descrittore nativo sterilizzato per il protocollo Black-Hole
        originaleConsoleError.apply(console, [
            "[ 🚨 PA AUDIT - CATASTROPHIC FAILURE ]", 
            "Impossibile blindare la telemetria nel bunker criptato: ERR_SECURITY_ORCHESTRATION_DATA_MUTED"
        ]);
    }
}

/**
 * @function stivaLogInCache
 * @async
 * @description 🏛️🔐 Salva il log forense cifrato direttamente nella Cache come risorsa volatile.
 * Inserisce il payload sotto forma di Response binaria cifrata (`encryptBlob`) associata ad un URI fittizio,
 * garantendo la persistenza isolata ed effettuando la bonifica perentoria della RAM.
 * @param {Object} logPayload - Dati strutturati di telemetria e audit da blindare in conformità al CAD.
 */
async function stivaLogInCache(logPayload) {
    try {
        // ⚓ APERTURA DEL MAGAZZINO CACHE NATIVO DEL 🪖 PANZER v7+
        const cache = await caches.open(CONFIG.cacheName);
        const timestamp = Date.now();
        
        // 🔗 GENERAZIONE E NORMALIZZAZIONE STRICT DELL'URI VIRTUALIZZATO
        const logUri = normalize(`${CONFIG.ROOT}${AUDIT_CONFIG.pathFintoLog}${timestamp}.json`);

        // 🧠 ENCODING DEL PAYLOAD IN STREAM BINARIO PER PREVENIRE TRACCIABILITÀ IN CHIARO IN RAM
        const stringaLog = JSON.stringify(logPayload);
        const encoder = new TextEncoder();
        const bufferGrezzo = encoder.encode(stringaLog);
        const blobGrezzo = new Blob([bufferGrezzo], { type: AUDIT_CONFIG.headersFormali.contentType });

        // 🔐 CIFRATURA MOLECOLARE AES-GCM 256-BIT (FUNZIONE NATIVA CORE PANZER)
        const blobCifrato = await encryptBlob(blobGrezzo);

        // 📜 INIEZIONE METADATI E INTESTAZIONI FORMALI DI TRACCIABILITÀ
        const nuoveHeaders = new Headers();
        nuoveHeaders.set('Content-Type', AUDIT_CONFIG.headersFormali.contentType);
        nuoveHeaders.set(AUDIT_CONFIG.headersFormali.headerCifrato, 'true');
        nuoveHeaders.set(AUDIT_CONFIG.headersFormali.headerData, timestamp.toString());

        const rispostaLog = new Response(blobCifrato, { status: 200, headers: nuoveHeaders });

        // 📥 STIVAGGIO ATOMICO NELLA CACHE COMO RISORSA DI TRANSITO
        await cache.put(logUri, rispostaLog);

        // 🧹 BONIFICA PERENTORIA DELLA RAM (Anti-Memory Inspection Protection)
        bufferGrezzo.fill(0);

        // 📡 TELEMETRIA DI RETE ADATTIVA: Innesco automatico immediato dello svuotamento della coda
        await svuotaCodaLogDallaCache();

        } catch (errore) {
        originaleConsoleError.apply(console, [
            "[ 🚨 PA AUDIT - CACHE STOWAGE FAULT ]", 
            "ERR_CACHE_STOWAGE_DENIED"
        ]);
    }
}

/**
 * @function svuotaCodaLogDallaCache
 * @async
 * @description 📡🔄 Scansiona le risorse di log salvate nella cache, le decifra a runtime,
 * le trasmette all'Ente e le ELIMINA dalla cache solo ed esclusivamente se l'invio ha successo.
 * Sfrutta ESCLUSIVAMENTE la profilazione dinamica interna del Panzer per determinare lo stato online reale.
 */
async function svuotaCodaLogDallaCache() {
    // 📊 PROFILAZIONE FISICA DEL CANALE INTERNO DEL PANZER
    const profile = getNetworkProfile(self.navigator);
    
    // 🚫 CONTROLLO DETERMINISTICO NATIVO: Se il profilo non esiste o coincide con i parametri hardware 
    // del blocco radio 'Verylow' (ovvero quando il sistema rileva lo stato offline reale), abortisce istantaneamente.
    if (!profile || profile.limit === CONFIG.networkResilient.profiles['Verylow'].limit) {
        return;
    }

    try {
        // 📥 ACCESSO AL SEGMENTO DI CACHE CERTIFICATO
        const cache = await caches.open(CONFIG.cacheName);
        const chiaviInCache = await cache.keys();

        // 🕵️‍♂️ SCANSIONE CICLICA PER L'ISOLAMENTO DEGLI ASSET COMPATIBILI COI LOG TELEMETRICI
        const logPendenti = chiaviInCache.filter(req => req.url.includes(`/${AUDIT_CONFIG.pathFintoLog}`));

        // 🏁 ZERO LOG CORRISPONDENTI: RILASCIO IMMEDIATO DEL THREAD LOCK
        if (logPendenti.length === 0) return;

        for (const richiesta of logPendenti) {
            // 🌐 AGGIORNAMENTO RUNTIME PROFILO: Verifica se la rete è precipitata nel frattempo
            const controlloProfiloCorrente = getNetworkProfile(self.navigator);
            if (!controlloProfiloCorrente || controlloProfiloCorrente.limit === CONFIG.networkResilient.profiles['Verylow'].limit) {
                break;
            }

            const rispostaCifrata = await cache.match(richiesta);
            if (!rispostaCifrata) continue;

            // 📦 ESTRAZIONE BLOB CRITTOGRAFATO DALLA RISORSA DI TRANSITO
            const blobCifrato = await rispostaCifrata.blob();
            
            // 🔓 DECIFRATURA:
            let blobDecifrato = await decryptBlob(blobCifrato);
            const bufferDecifrato = await blobDecifrato.arrayBuffer();
            
            const decoder = new TextEncoder();
            const stringaLog = new TextDecoder().decode(bufferDecifrato);
            const oggettoLog = JSON.parse(stringaLog);

            // ✍️ MARCATURA FORENSE: Tracciabilità delle transizioni di stato del pacchetto
            oggettoLog.livello += "_RETRANSMITTED_FROM_CACHE_RESOURCE";

            // ⏱️ RESILIENZA: Gestione del timeout adattivo ricavato dal profilo reale
            const controller = new AbortController();
            const timeoutId = setTimeout(() => controller.abort(), profile.timeout * 1000);

            try {
                // 📡 TRASMISSIONE VERSO L'ENDPOINT DELL'ENTE PUBBLICO
                const rispostaRete = await fetch(AUDIT_CONFIG.endpointTelemetria, {
                    method: "POST",
                    headers: {
                        "Content-Type": AUDIT_CONFIG.headersFormali.contentType,
                        [AUDIT_CONFIG.headersFormali.headerProvenienza]: AUDIT_CONFIG.headersFormali.origin
                    },
                    body: JSON.stringify(oggettoLog),
                    signal: controller.signal
                });

                // 🔥 CONDIZIONE IMPERATIVA DI BONIFICA DELLE RISORSE LOCALI
                if (rispostaRete.ok) {
                    // ELIMINAZIONE DEFINITIVA DALLA CACHE: Avviene SOLO dopo la certezza matematica del 200 OK
                    await cache.delete(richiesta);
                }
            } catch (erroreInvio) {
                // 🚨 SE CEDE LA RETE DURANTE IL TRANSITO, IL LOG RIMANE SALVO E PROTETTO NELLA RISORSA CACHE
                originaleConsoleError.apply(console, ["[ 🚨 PA AUDIT - RETRANSMIT NETWORK INTERRUPTED ]", errorelnvio.message]);
                break; 
            } finally {
                // 🧯 DISATTIVAZIONE MONITOR DI TIMEOUT E DISTRUZIONE MEMORIA RESIDUA
                clearTimeout(timeoutId);

                // 🧯 PULIZIA MOLECOLARE (Previene attacchi di Cold Boot e ispezione dei segmenti di memoria volatili)
                new Uint8Array(bufferDecifrato).fill(0);
                blobDecifrato = null;
            }
        }
    } catch (erroreGenerale) {
        originaleConsoleError.apply(console, [
            "[ 🚨 PA AUDIT - CACHE ENGINE CRITICAL ]", 
            "ERR_CACHE_ENGINE_FAULT"
        ]);
    }

}

// self.addEventListener('fetch', (event) => { ...
// 🌐 SEZIONE II: FLUSSO DI INSTRADAMENTO RETE ATTIVA (ONLINE GATEWAY)
		// const finalStrategy = assegnaFlussoPolimorfo(cached, self.navigator);
		// const isOnline = await checkRealOnline('fetch');
		// if (isOnline) {
			
			// 🏛️ INNESTO FORMALE DEL CODICE: SVUOTAMENTO CODA LOG IN BACKGROUND
			// Sfrutta la portante della rete reale confermata da checkRealOnline
			if (typeof svuotaCodaLogDallaCache === "function") {
				/**
				 * @description event.waitUntil estende il ciclo di vita del fetch event,
				 * consentendo la trasmissione asincrona e la bonifica dei log protetti
				 * in cache senza causare latenza sul thread di instradamento primario.
				 */
				event.waitUntil(svuotaCodaLogDallaCache());
			}

			// ⚙️ DA QUI IN POI PROSEGUE INALTERATO IL CODICE ORIGINALE...
```

</details>

---
# ⚖️ Licenza della : <br> 📚 Wiki

> [!CAUTION]
> ⚙️📜 Il codice sorgente di 
>   ⚙️🪖 **Panzer-Core-Framework** 
>      è rilasciato sotto licenza :
>
> [ 🇪🇺 **EUPL v1.2** ](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12)
>
> 📜 I **testi e i diagrammi contenuti in questa**
> *Wiki* 📚 sono distribuiti in modalità aperta secondo le **linee guida Nazionali 🇮🇹 per il riuso della Pubblica Amministrazione. 🏛️**