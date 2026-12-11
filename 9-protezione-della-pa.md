![LOGO](https://img.shields.io/badge/Capitolo_:-Legislativo-1f4e79)

# 🏛️🚨 Capitolo 8 : Protezione PA

<details>
<summary>ℹ️ <strong>Disciplinare Tecnico di Tutela dell'Ente con linee guida per Affidamenti Esterni</strong></summary>

📜 Disciplinare Tecnico di Tutela dell'Ente con linee guida per Affidamenti Esterni.

🏛️ **La PA Commissiona e Impone i seguenti Standard di Sicurezza :**
     
- Di **Elevato livello prestazionale** conforme agli Standard **Istituzionali e Difensivi** 🪖🎖️

* 🧼💻 **REQ-01 ( Bonifica RAM 🧽 & Integrità Plaintext ) :** Bonifica verificabile dei buffer sensibili in memoria volatile compatibilmente con il runtime utilizzato e validazione dell'integrità e del formato dei dati decifrati prima del rendering in un contesto isolato (sandbox).

* 🚨🛡️ **REQ-02 ( Integrità Crittografica, Key Wrapping & Session TTL ) :** Cifratura a riposo (es. AES-GCM 256-bit) con derivazione chiavi resistente al brute-force conforme a OWASP/NIST SP 800-132 (es. PBKDF2-SHA256 ≥ 600.000 iterazioni o Argon2id) e/o autenticazione hardware phishing-resistant (es. WebAuthn PRF / FIDO2), blocco automatico in background (es. ≤ 60s), gestione del ciclo di vita della sessione con TTL e difesa contro l'arretramento dell'orologio di sistema (anti-rollback), oltre a bonifica/wipe locale in caso di manomissione o ripetuti tentativi falliti.

* 📶🌀 **REQ-03 ( Resilienza, Hardening IPC & Telemetria 📵📊 ) :** Operatività offline-first, verifica reale della connettività, protezione dall'alterazione della cache, validazione rigorosa degli input IPC (anti-SSRF e anti-path traversal), chunking deterministico calibrato sulle tolleranze di sistema e telemetria asincrona non bloccante con coda locale cifrata.

* 🌳⚙️ **REQ-04 ( Governance Supply Chain & Immutabilità ) :** Sigillatura delle configurazioni critiche (`Object.freeze` / `deepFreeze`) e governance della supply chain con obbligo di SBOM, assenza di CVE critiche/alte, validazione preventiva dell'Ente e criterio preferenziale *Zero/Low-Dependency* sul nucleo di sicurezza (senza divieto assoluto di librerie/framework conformi). ⛓️⛓️‍💥

</details>

### 🌀📌 Questo Capitolo :

- 🔒🪶📜 Costituisce il vincolo contrattuale e il capitolato tecnico prestazionale che l'Amministrazione impone a qualsiasi **operatore economico o fornitore esterno software**, sia per l'estensione del presente ecosistema sia per lo sviluppo di applicativi connessi, nel rispetto dei principi di concorrenza, equivalenza e risultato di cui al D.Lgs. 36/2023.
   - Garantendo la sovranità tecnologica, la portabilità/interoperabilità e prevenendo il *vendor lock-in* ingiustificato.

---

## 👨‍⚖️📌 1. Ratio Giuridico-Amministrativa :

- 📖 Ai sensi dell'**Articolo 68 del CAD** (D.Lgs. 82/2005 - Analisi comparativa e riuso), dell'**Articolo 69 del CAD** (Riuso delle soluzioni e software open source), del **D.Lgs. 36/2023** (principi del risultato, dell'accesso al mercato, art. 79 e Allegato II.5 sulle specifiche tecniche equivalenti) e in coerenza con i requisiti di sicurezza e resilienza imposti dalla normativa nazionale di recepimento della **Direttiva (UE) 2022/2555 (NIS 2)** e dalle linee guida **ACN / AgID**, l'Ente definisce i requisiti minimi di sicurezza informatica e tutela del dato.    

- 🏢 **L'affidamento di servizi o forniture software a soggetti terzi non esonera l'Amministrazione dai propri doveri istituzionali e dalle responsabilità civili, amministrative e di trattamento in materia di protezione dei dati personali (Artt. 5, 24, 25, 28 e 32 GDPR; D.Lgs. 196/2003).**     
Pertanto, il presente capitolo funge da **🚧 Sbarramento Tecnico d'Ufficio 🏛️**: le soluzioni proposte devono garantire livelli di sicurezza, isolabilità, tracciabilità e bonifica dati **almeno equivalenti o superiori** rispetto all'architettura open source di riferimento non vincolante in riuso PA **Panzer-Core-Framework** (ai sensi degli artt. 68-69 CAD), assunta esclusivamente come benchmark di comparazione e riscontro di fattibilità tecnica, ferma restando la facoltà dell'operatore economico di offrire soluzioni proprie **equivalenti o superiori** ai sensi dell'art. 79 e dell'Allegato II.5 del D.Lgs. 36/2023 🪖

---

## 🛠️ 2. Requisiti Prestazionali di Collaudo ( *Standard Istituzionali e Difensivi* 🎖️ ) :

- 🧑‍💻🧩 Ogni **Software o Modulo** integrativo **sviluppato da terzi per l'Ente** deve soddisfare, a livello di codice sorgente e architettura applicativa, i seguenti **requisiti prestazionali di collaudo, sicurezza, integrità e compliance.** I requisiti `REQ-01`–`REQ-04` operano come **requisiti prestazionali di collaudo**: l'eventuale non conformità riscontrata in sede di verifica o esecuzione — salvo comprovata equivalenza tecnica e di sicurezza preventivamente validata dall'Ente — non determina alcuna esclusione automatica al di fuori delle ipotesi tassative di legge, ma comporta un formale rilievo di non conformità con assegnazione di un **congruo termine per l'adeguamento correttivo (*remediation*)** prima dell'applicazione di penali o altri rimedi contrattuali previsti dal codice civile e dal D.Lgs. 36/2023, fino alla risoluzione per grave inadempimento nei soli casi e presupposti di legge.

### 🧼 REQ-01 : Bonifica della Memoria Volatile & Integrità Plaintext in Sandbox ( Anti-Scraping 🚫🕵️ )

- ⚠️ **Specifica :** È vietato mantenere volontariamente o per omissione tecnica tracce non bonificate di plaintext, credenziali, token, buffer binari o chiavi di cifratura all'interno della memoria volatile accessibile dopo il completamento della transazione o dell'operazione, così come è vietato servire o trattare risorse decifrate senza preventiva verifica d'integrità e del formato atteso.

- 🚨 **Obbligo prestazionale di collaudo :** Il fornitore deve implementare procedure verificabili di bonifica dei buffer sensibili in memoria volatile compatibilmente con le garanzie e i limiti del runtime utilizzato (es. azzeramento esplicito dei byte nei buffer/array tipizzati, gestione delle viste/copie di memoria e rilascio dei riferimenti nei blocchi `finally` e `catch` lato client, oppure sovrascrittura con byte nulli lato server), applicare la bonifica anche alla chiusura dei componenti di visualizzazione isolati, eseguire il rendering documentale in un contesto isolato (sandbox, es. `iframe` con opportune restrizioni e assenza di sink HTML non sicuri) e sottoporre i dati decifrati a controllo d'integrità e validazione del formato/magic-byte prima del rendering o dell'erogazione.

### 🚨 REQ-02 : Cifratura a Riposo, Key Wrapping, Anti-Tampering & Session TTL ( 🚫💉 Protezione Chiavi e Sessione )

- ⚠️ **Specifica :** Qualsiasi modulo che tratti dati sensibili o gestisca chiavi crittografiche deve garantire protezione a riposo tramite cifratura robusta e key wrapping, gestione rigorosa del ciclo di vita della sessione con TTL (inclusa la protezione contro l'arretramento dell'orologio di sistema) e rilevazione/contenimento di manomissioni a runtime o ripetuti tentativi di accesso non autorizzati.

- 🚨 **Obbligo prestazionale di collaudo :** Il fornitore deve proteggere i dati e le chiavi a riposo tramite cifratura robusta (es. AES-GCM 256-bit) con derivazione chiavi resistente al brute-force conforme a OWASP/NIST SP 800-132 (es. PBKDF2-SHA256 con almeno 600.000 iterazioni o Argon2id, con controlli di robustezza sulle credenziali/PIN e protezione anti-sovrascrittura del caveau già configurato) e/o autenticazione hardware phishing-resistant (es. WebAuthn PRF / FIDO2), gestendo la persistenza di sessione con scadenza temporale (TTL), difesa anti-rollback temporale e bonifica dei byte sensibili, attivando il blocco automatico in background (es. entro ≤ 60 secondi) e su inattività operativa (inclusi avvisi/stato di blocco del contenitore cifrato e del visore), ed eseguendo bonifica in memoria e wipe locale sicuro in caso di anomalie/manomissioni rilevate o ripetuti tentativi falliti.

### 📶 REQ-03 : Resilienza di Rete, Hardening IPC, Chunking Deterministico e Telemetria Asincrona ( Anti-Lie-Fi, Anti-SSRF & Asynchronous Logging )

- ⚠️ **Specifica :** L'applicativo deve operare in modalità offline-first e gestire in modo deterministico e sicuro le condizioni di connettività degradata, intermittente o assente, prevenendo alterazioni della cache, percorsi non autorizzati/traversal o blocchi non gestiti. L'attività di tracciamento e l'invio della telemetria non devono degradare indebitamente le prestazioni percepite dall'utente né introdurre blocchi sincroni impropri nel flusso principale o nella gestione delle richieste di rete.

- 🚨 **Obbligo prestazionale di collaudo :** Il software deve garantire l'operatività offline-first con verifica reale della connettività, protezione dall'alterazione della cache (tramite impronte d'integrità/validazione del contenuto e gestione sicura degli errori), validazione rigorosa degli ingressi IPC (verifica dell'origine, whitelist dei comandi, normalizzazione/validazione dei percorsi anti-SSRF e anti-path traversal, limiti dimensionali/strutturali sull'elaborazione degli asset/nodi) e un sistema di telemetria asincrona con coda locale cifrata. Se il server centrale di telemetria è temporaneamente irraggiungibile, il software deve conservare i log in modo protetto in un archivio locale cifrato (nel rispetto dei principi di minimizzazione e retention GDPR), svuotando la coda in modo asincrono e frazionato in blocchi (chunking) calibrati sulle tolleranze di sistema non appena viene ripristinata una connettività reale.

### 🌳 REQ-04 : Governance della Supply Chain, Immutabilità & Isolamento della Telemetria ( Supply Chain Security, State Freeze & Criterio Preferenziale Zero/Low-Dependency )

- ⚠️ **Specifica :** Per garantire integrità delle configurazioni critiche, manutenibilità nel tempo e riduzione strutturale dei rischi legati alla catena di approvvigionamento software (*Supply Chain Vulnerabilities*).

- 🚨 **Obbligo prestazionale di collaudo :** Il software deve sigillare le configurazioni e le strutture critiche in memoria (`Object.freeze` / `deepFreeze` o equivalenti meccanismi d'immutabilità del runtime) e applicare una rigorosa **governance della supply chain**: è consentito l'impiego di framework o librerie open source purché attivamente supportati, privi di vulnerabilità note (nessuna CVE critica o alta non mitigata), corredati da **SBOM (Software Bill of Materials)** aggiornato e preventivamente validati dal referente tecnico dell'Ente (con divieto di script di tracciamento non autorizzati e con l'architettura *Zero/Low-Dependency* sul nucleo di sicurezza come criterio preferenziale per l'Ente, non come divieto assoluto).

---

## 📊 3. Protocollo di Verifica ( Regole Probatorie e Controllo di Conformità ) :

- 🚚 Al momento della **consegna o messa a disposizione del software** da parte dell'**🏢 operatore economico affidatario**, 👨‍💻🏛️ **il referente/istruttore informatico dell'Ente** procederà alla verifica di conformità e al collaudo tecnico secondo le seguenti modalità :

```mermaid
sequenceDiagram
    autonumber
    participant Ditta as 🏢 Fornitore
    participant Ist as 👨‍💻🏛️ Istruttore (Ente)
    participant Dev as 🧪 Sandbox di Verifica
    Ditta->>Ist: 📦 Consegna Codice, SBOM e Applicativo
    Ist->>Dev: Verifica Cifratura/Wrapping, Session TTL/Anti-Rollback, IPC, SBOM & Heap Snapshot
    alt Rilevato Plaintext non bonificato / Violazione Wrapping, IPC o SBOM 🔴
        Ist->>Ditta: ❌ NON CONFORME (Rilievo REQ-01/02/03/04 + Remediation)
    else Memoria bonificata e Controlli Attivi 🟢
        Ist->>Dev: Stress-Test Network (Offline/Degraded) & Anti-Tampering
        alt Crash, Bypass o anomalia gestione dati 🔴
            Ist->>Ditta: ❌ NON CONFORME (Rilievo REQ-02/03/04 + Remediation)
        else Coda cifrata e Contenitore dati gestiti correttamente 🟢
            Ist-->>Ditta: ✔️ VERIFICA SUPERATA
        end
    end
```

## ⚖️ Clausola di Verifica, Remediation e Ripartizione degli Oneri :

- 👨🚚 L'**operatore economico affidatario** è tenuto a fornire evidenza documentale e tecnica (inclusa la **SBOM** e la documentazione di sicurezza/equivalenza) della conformità dei propri sviluppi ai requisiti prestazionali del capitolato. **Qualora 🧑‍💻🏛️ il referente tecnico dell'Ente rilevi mediante ispezione in ambiente di collaudo (analisi Heap Snapshot, archivi locali cifrati, canali IPC, dipendenze/SBOM o registri di diagnostica) una non conformità** rispetto ai requisiti prestazionali `REQ-01`–`REQ-04`, l'appaltatore non potrà limitarsi ad addurre genericamente i vincoli del proprio framework senza comprovare un'equivalenza tecnica effettiva e sicura. L'Ente assegnerà un termine congruo per la *remediation* correttiva prima di applicare eventuali penali o rimedi contrattuali; l'architettura open source di riferimento **Panzer-Core-Framework** (in riuso ai sensi degli artt. 68-69 CAD) costituisce un riscontro concreto di fattibilità tecnica del modello, ferma restando l'ammissibilità di soluzioni equivalenti o superiori ai sensi dell'art. 79 e dell'Allegato II.5 del D.Lgs. 36/2023 🪖

## 📑 4. Formula di Sbarramento Amministrativo ( Inclusione nei Bandi ) :

- 🏛️ L'Amministrazione può inserire nei documenti di gara e nel capitolato tecnico la seguente clausola tipo (adattandola ai riferimenti specifici della procedura):

   - ⛽⚙️ "Le prestazioni oggetto del presente affidamento dovranno garantire requisiti prestazionali di sicurezza, integrità dei dati, governance della supply chain e resilienza **almeno equivalenti** agli standard adottati dall'architettura open source di riferimento non vincolante in riuso **Panzer-Core-Framework** (artt. 68-69 CAD) — inclusi cifratura a riposo e protezione/wrapping delle chiavi, gestione del ciclo di vita della sessione con TTL e difesa anti-rollback temporale, controllo d'integrità dei dati decifrati in sandbox, validazione rigorosa degli ingressi IPC, gestione resiliente della rete con telemetria asincrona e coda cifrata, bonifica della memoria volatile 🧼 e fornitura di SBOM senza vulnerabilità critiche/alte non mitigate — ovvero soddisfare i medesimi requisiti funzionali e di sicurezza mediante soluzioni equivalenti comprovate ai sensi dell'art. 79 e dell'Allegato II.5 del D.Lgs. 36/2023 (ferma restando la preferenza per architetture *Zero/Low-Dependency* sul nucleo di sicurezza, senza esclusione automatica di framework/librerie conformi e validate). Eventuali non conformità riscontrate in collaudo sono soggette a *remediation* nei termini assegnati dall'Ente prima dell'applicazione di penali o rimedi contrattuali, nel rispetto dei principi di *Privacy by Design* e *Security by Design* (Artt. 25 e 32 GDPR)."

---

# 🚨🛡️ NOTA DI SICUREZZA :<br>Controllo Centralizzato della Telemetria Forense

<details>
<summary>📦🚨 <strong>PROTOCOLLO DI BLINDATURA IN PRODUZIONE ( OVERRIDE NATIVO E CENTRALIZZAZIONE FLUSSI DIAGNOSTICI )</strong></summary>

🔝 Al fine di favorire la conformità ai principi di sicurezza logica 🔐 **Zero-Trust** e ridurre il rischio di esposizione involontaria di informazioni sensibili, manipolazione non autorizzata dei flussi o fuga di dati tramite la **📊🛠️ console del browser o i registri di log** in ambiente di produzione, il presente Disciplinare Tecnico prevede la centralizzazione e la protezione dei 🔀📊 flussi diagnostici (`log`, `info`, `warn`, `error`).

**Per prevenire modifiche non controllate** sul sorgente validato e preservare l'integrità operativa del **Codice** 🧠,    
**l'Ente o l'azienda affidataria devono configurare e attivare, in fase di rilascio in esercizio**, gli appositi meccanismi di inibizione o instradamento controllato dei canali di output.    
Tale impostazione **consente al referente informatico 🧑‍💻 dell'Amministrazione o ai soggetti ispettivi** competenti (🏛️ **AgID / ACN**, ecc...)  
di eseguire le verifiche diagnostiche in ambiente di collaudo/staging e, successivamente, **applicare la configurazione di blindatura** per l'esercizio ordinario.

</details>

<details>
<summary><b>⚙️🧑‍💻 Logica di inibizione e trasmissione ( es. Override: js codex ) per Software e Service Worker PA ( Vanilla JavaScript ):</b></summary>
<br>

<details>
<summary>ℹ️ <strong>Pseudocodice illustrativo non vincolante</strong></summary>

**Pseudocodice illustrativo non vincolante:** lo snippet seguente è un esempio architetturale dimostrativo a scopo illustrativo/didattico e non costituisce specifica esecutiva vincolante; l'implementazione definitiva deve essere adattata all'architettura dell'Ente e validata in collaudo.

</details>

```javascript
/**
 * @function eseguiOverrideCanaliPA
 * @description ⚙️🔨🏛️ Modello illustrativo di riferimento per la disattivazione dei canali 
 * di output standard sui DevTools del browser e reindirizzamento dei flussi critici.
 * Assicura che l'applicazione in ambiente di produzione non esponga dati di transito in locale.
 */
function eseguiOverrideCanaliPA() {
    // 🛡️ Salvataggio dei puntatori originali per gestione anomalie forensi
    console.error._orig = console.error;
    console.warn._orig = console.warn;

    // ⚠️ Inibizione perentoria dei flussi informativi ordinari per prevenire data leakage
    console.log = function() {};
    console.info = function() {};
    console.debug = function() {};
    
    /**
     * @method console.warn
     * @description Intercettore globale per le anomalie di runtime. Eleva l'avviso 
     * e lo instrada automaticamente verso il sottosistema di persistenza remota o locale.
     */
    console.warn = function(...args) {
        console.warn._orig.apply(console, ["[⚠️ TELEMETRIA PA - ATTENZIONE]", ...args]);
        
        const messaggioWarn = args.join(" ");
        if (typeof spedisciLogCentralePA === "function") {
            spedisciLogCentralePA({
                timestamp: Date.now(),
                livello: "WARN_SECURITY_INSPECTION",
                payload: messaggioWarn
            });
        }
    };

    /**
     * @method console.error
     * @description Intercettore globale per i crash di sistema e violazioni di integrità.
     * Forza il log blindato e l'invio immediato a tutela della tracciabilità forense.
     */
    console.error = function(...args) {
        console.error._orig.apply(console, ["[🚨 TELEMETRIA PA - ERRORE FATALE]", ...args]);
        
        const messaggioErrore = args.join(" ");
        if (typeof spedisciLogCentralePA === "function") {
            spedisciLogCentralePA({
                timestamp: Date.now(),
                livello: "FATAL_SECURITY",
                payload: messaggioErrore
            });
        }
    };
}

/**
 * @function spedisciLogCentralePA
 * @description 🏛️📊 Infrastruttura di trasmissione asincrona dei dati di audit.
 * Esempio illustrativo di riferimento per l'Ente o l'Appaltatore per garantire 
 * l'immutabilità dei registri su server di monitoraggio centralizzato.
 * @param {Object} logPayload - Contenitore strutturato dei metadati dell'evento.
 * @param {Object} syncAbortController - Integrazione segnali di abort per gestione profili rete degradati e sincronizzazione thread.
 */
async function spedisciLogCentralePA(logPayload, syncAbortController = null) {
    const ENDPOINT_TELEMETRIA = "https://sicurezza.comune.local/api/v1/telemetry";

    // 🛡️ ADATTAMENTO DINAMICO: Il timeout segue il profilo di rete rilevato
    const profile = getNetworkProfile(self.navigator);
    const dynamicTimeout = (profile.timeout * 1000);
    
    const controller = new AbortController();
    const timeoutId = setTimeout(() => controller.abort(), dynamicTimeout);

    // 🔗 UNIONE SEGNALI: Sincronizzazione con eventuale controller esterno di thread
    const fetchSignal = syncAbortController 
        ? AbortSignal.any([syncAbortController.signal, controller.signal])
        : controller.signal;

    try {
        const risposta = await fetch(ENDPOINT_TELEMETRIA, {
            method: "POST",
            headers: {
                "Content-Type": "application/json",
                "X-PA-Audit-Origin": "PA-ZeroTrust-Client",
                // OBBLIGATORIO: Sostituire in produzione con autenticazione dinamica (token effimero, HMAC o mTLS)
            "X-PA-Security-Token":"<DYNAMIC_AUTH_TOKEN>"

            },
            body: JSON.stringify(logPayload),
            signal: fetchSignal
        });

        if (!risposta.ok) {
            // 🚨 CRITICO: Usa il descrittore ORIGINARIO per evitare il loop ricorsivo se il server è giù
            console.error._orig.apply(console, ["[🚨 PA AUDIT - LOOP BREAK]", "Mancata persistenza del log sul server centrale. Codice Stato:", risposta.status ]);
        }
    } catch (errore) {
        // 🛑 Gestione delle anomalie di rete o del superamento del timeout ⏱️
        if (errore.name === "AbortError") {          
            console.warn._orig.apply(console, ["[⚠️ PA AUDIT - TIMEOUT]", "L'infrastruttura ricevente dell'Ente non ha garantito i tempi di risposta minimi (Timeout 3000ms)." ]);
        } else {            
            console.error._orig.apply(console, ["[🚨 PA AUDIT - NETWORK FAILURE]", "Impossibile raggiungere l'endpoint di telemetria:", errore.message ]);
        }
    } finally {
        clearTimeout(timeoutId);
    }
}
```

</details>

***

## 🛠️ **LINEE GUIDA PER L'INNESTO DEL PROTOCOLLO NEI COMPONENTI DI RETE ( Es. Service-Worker )**

- 🔛 Al fine di **istruire correttamente i programmatori dell'Ente o i fornitori esterni** su come agganciare questa **telemetria in modo non bloccante**, viene riportato di seguito **l'esempio pratico di integrazione** all'interno del ciclo di intercettazione di rete dell'applicazione.

- 🔍 ESEMPIO DI CODICE ANTE-INNESTO ( Struttura Standard )

   - Nello sviluppo di applicativi resilienti capaci di operare offline, l'intercettore di rete analizza lo stato della connettività prima di decidere la strategia di instradamento degli asset. La struttura originaria si presenta solitamente così:

```javascript
// 🌐 SEZIONE: FLUSSO DI INSTRADAMENTO RETE ATTIVA (ONLINE GATEWAY)
// L'applicativo esegue i controlli di rete e, se online, interroga i server remoti.
const isOnline = await checkRealOnline();
if (isOnline) {
    // [Logica standard preesistente dell'applicativo per il recupero dei dati da remoto]
    // ...
}
```

- 🪖 B. ESEMPIO DI CODICE POST-INNESTO ( Struttura Modificata secondo le Buone Pratiche PA )
   - Per integrare la telemetria protetta senza alterare le performance e senza bloccare il caricamento utente, la routine di svuotamento dei log accumulati in locale va inserita immediatamente dentro la condizione di rete confermata, delegando l'operazione in background tramite il controllo del thread ( event.waitUntil se ci si trova in un contesto di Service Worker ):

```javascript
// 🌐 SEZIONE: FLUSSO DI INSTRADAMENTO RETE ATTIVA (ONLINE GATEWAY)
// L'applicativo esegue i controlli di rete e, se online, interroga i server remoti.
const isOnline = await checkRealOnline('fetch');
if (isOnline) {

    // 🏛️ INNESTO FORMALE COMPLIANT PA: SCARICO ASINCRONO DELLA CODA LOG
    // Sfrutta la portante della connettività autentica appena verificata per trasmettere i dati all'Ente
    if (typeof svuotaCodaLogDallaCache === "function") {
        /**
         * @description event.waitUntil impedisce lo spegnimento precoce del thread,
         * delegando la sottomissione seriale dei log protetti all'endpoint dell'Ente
         * in totale background, senza generare latenze o blocchi sul flusso principale.
         */
        event.waitUntil(svuotaCodaLogDallaCache());
    }

    // ⚙️ DA QUI IN POI IL CODICE ORIGINALE DEL SOFTWARE PROSEGUE INALTERATO
    // [Gli algoritmi proprietari o preesistenti riprendono la normale esecuzione]
    // ...
}
```

---

[↩ Torna alla Home](home) 🏠

👈 🧞 **[Capitolo 7:<br>Estensione Architetturale Zero-Trust 🔐](8-architettura-di-transito)**
 - 🌀🧪 Concept architetturale e framework di sicurezza per le **Pubbliche Amministrazioni** 🏛️ intenzionate ad adottare il modello.

👉 🚀☢️ **[Capitolo 9:<br>La Difesa Oltre il Confine 🛰️](PoC-oltre-il-confine)**
 - 🌀🧪 Concept: Sistema di difesa attiva progettato per operare in modalità *Out-of-Sandbox* 🔝🫙 per la **salvaguardia dell'integrità del framework:**   
**Panzer-Core-Framework 🪖**