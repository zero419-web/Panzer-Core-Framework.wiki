![LOGO](https://img.shields.io/badge/Capitolo_:-Legislativo-1f4e79)

# 📄 Capitolo 1 : <br> Introduzione al 🪖 Core Panzer v7.x+

<details open>
<summary>ℹ️ <strong>Documenti Semplificati ( RTD 🎬 / Dipendenti PA 👨‍💼👩‍💼 )</strong></summary>

- 👉 [DOC Sintetico 🇮🇹 📄](https://github.com/zero419-web/Panzer-Core-Framework/blob/main/Panzer_Simple_DOC_for_PA/Panzer-Core-Framework_Doc_Sintetico_per_PA.pdf)

- 👉 [DOC Sintetico EN 🇬🇧 📄](https://github.com/zero419-web/Panzer-Core-Framework/blob/main/Panzer_Simple_DOC_for_PA/Panzer-Core-Framework_Doc_Sintetic_of_PA_ENG.pdf)

</details>

## 🎯 Obiettivo del Progetto :

- ⚙️🌐 La stragrande maggioranza delle applicazioni web della **Pubblica Amministrazione 🏛️** fallisce o restituisce errori bloccanti 🚨 non appena la connessione internet dell'ufficio subisce un micro-taglio 📉, un rallentamento 🐢 o fenomeni di captive portal ( 🤥 *Lie-Fi* 🛜 ).

- ⚙️🪖 Il framework **Panzer v7.x+** ( *con Service Worker `v7.9.66+` ⚙️, SDK `v2.4.0.0` / VaultManager `v1.2.3` 🔑, App `v2.4.7.0` 📊 con derivazione `DEV-ID` 🫆, `deepFreeze` ricorsivo ❄️🛡️ e intestazioni JSDoc con emoji 📚✨, Visore Sandbox `v1.6.3.0` 🔒👁️ con `PDF.js 6.2.108` 📄 confinato nell'`iframe`, watermark `64×64` 💧🫆 con ECC `RS(28, 22)` su `GF(256)` + `CRC32` e kill-switch DOM 🚨🛑, e verifica forense offline 🔍🧪 tramite `PANZER_ANALISI_FORENSE_DEMO.html` `v3.8`* ), nasce per dimostrare che è possibile programmare interfacce pubbliche resilienti 🛡️ che **non crashano mai 🚫💥**, spostando il baricentro dell'applicazione e delle routine di sicurezza direttamente sul client ( *edge computing* 💻⚡ ), azzerando il debito tecnologico 🛠️ e blindando l'integrità del dato 💾 contro ogni profilo di minaccia 🗡️🏴‍☠️.

---
## 💡 PWA e Service Worker, Spiegati in Parole Semplici :

- ❌👨‍🔧 **Per i non addetti ai lavori, per i Responsabili della Transizione Digitale ( RTD 🎬 ) o per il personale amministrativo dell'Ente 🏛️**, ecco cosa significano queste tecnologie nella pratica quotidiana dello sportello pubblico 🏢:

<details>
<summary><b>🔹 📱💻 Cos'è una PWA ( Progressive Web App 📲 ) :</b></summary>
<br>È un'applicazione web di ultima generazione 🚀 che si comporta esattamente come un programma installato nativamente 💻 sul PC dell'ufficio o sullo smartphone 📱 del cittadino. Non richiede installazioni complesse da parte dell'amministratore di sistema 🛠️, non grava sulle risorse hardware 🧠 ed è progettata secondo una filosofia "offline-first" 📴 per funzionare anche quando la rete del Comune 🏛️ salta completamente ❌🌐.
</details>

<details>
<summary><b>🔹 ⚙️🚷 Cos'è il Service Worker ( SW ⚙️ ) e l'Erogazione Polimorfa 🎭 :</b></summary>
<br>È un "operatore invisibile" 🕵️‍♂️ che lavora in background nel browser 🌐 del dipendente, agendo come un vero e proprio Proxy di rete isolato 🛡️🔀. Con il framework <b>🪖 Panzer v7.x+</b>, questo assistente esegue un'<b>Erogazione Polimorfa 🔀🎭</b> basata su profili hardware 📡 (con filtro online selettivo per i file essenziali di pagina/codice quando il caveau è chiuso 🔒🌐 tramite <code>CONFIG.VAULT_CLOSED_CODE_EXTENSIONS_ONLINE_ONLY</code>): misura istante per istante ⏱️ la qualità della connessione, commuta istantaneamente sul cassetto blindato locale 🗄️ (<b>Stale-While-Revalidate 🔄</b>) in caso di degrado 📉, può presentare la schermata di sblocco dedicata tematizzata via <code>UI_THEME</code> / <code>SET_UI_THEME</code> (<code>generateUnlockPage</code> <code>v2.5</code>, con verifica preliminare della sessione prima di rivelare il form PIN/Passkey e backoff offline in <code>initVaultCheck</code>) per PIN o Passkey 🔐🪖 (con helper centralizzati, rate-limit anti-hammering <code>PRF_MIN_INTERVAL_MS = 500 ms</code>, gestione <code>prfLocked</code> e tracciamento separato non distruttivo dei tentativi biometrici <code>MAX_PRF_ATTEMPTS = 9</code>) e applica il protocollo di sicurezza <b>"🕳️ Black-Hole"</b> per la sterilizzazione forense di ogni eccezione operativa 🚨.
</details>

<details>
<summary><b>🔹 🔬🧬 Cos'è la SW Forensics `v5.7`, il DNA Check e l'Integrità del Magazzino 🗄️ :</b></summary>
<br>È il sistema di controllo interno del Service Worker ⚙️ che analizza scientificamente 🔬 ogni file ricevuto dalla rete 📡 o estratto dalla cache prima di memorizzarlo 🗄️ o mostrarlo all'utente 🖥️. <br> Come un reparto di scientifica digitale 🕵️‍♂️, ne verifica la dimensione minima ⚖️ (con sbarramenti fino al limite <code>MAX_OUTPUT_BYTES</code> sui PDF 📄, politica configurabile in <code>CONFIG.minSizeMap.pdf</code> e ramo firme digitali <code>PAdES / CAdES / P7M</code>, oltre a scansione streaming multi-chunk su catene di filtri ordinate <code>ASCIIHexDecode</code>, <code>ASCII85Decode</code>, <code>RunLengthDecode</code>, <code>LZWDecode</code> con <code>/EarlyChange</code> e <code>FlateDecode</code> <code>deflate</code>/<code>deflate-raw</code> tramite <code>createPdfFilterStream</code>, <code>readStreamFilters</code> e <code>scanPdfStreamStreaming</code> a blocchi da 1 MB con overlap di 64 caratteri e politica fail-soft su PDF legittimi), la firma binaria reale (<i>Magic Numbers Hex</i> 🔢 di testa e coda con override dimensionale su firma <code>%PDF-</code> valida), la normalizzazione MIME <code>svg+xml</code> → <code>svg</code> e l'assenza di elementi/handler rischiosi negli SVG o di firme eseguibili nei file immagine/poliglotti, associando inoltre alle risorse del Magazzino locale (<code>userCache</code> 📦🔓) un'impronta d'integrità vincolata a contesto e salt (<code>X-PWA-Hash</code> 🧬). <br> Se un file è corrotto 💥, tronco ✂️ o alterato da reti 🛜 Wi-Fi pubbliche difettose, il Service Worker lo blocca o lo elimina d'ufficio 🛑 per impedire il malfunzionamento dell'interfaccia, consentendo comunque la consultazione protetta dei documenti tramite il <b>Visore Sandbox isolato 🔒👁️</b> con <b>PDF.js 📄</b> confinato nell'<code>iframe</code>, watermark forense <code>64×64</code> 💧🫆 con ECC <code>RS(28, 22)</code> su <code>GF(256)</code> + <code>CRC32</code> e kill-switch DOM 🚨🛑.
</details>

***

### 🛡️ Specifiche Tecniche e Conformità PA 🏛️ ( 📜 CAD / AgID ) :

<details>
<summary><b>🔹 📐🛠️ Architettura e Sviluppo Puro :</b></summary>
<br>Sviluppato interamente in <b>Vanilla JavaScript 🍦⚡</b> ( Codice nativo al 100%, nessun framework pesante di terze parti come React, Angular o Vue 🚫📦 ). Questo garantisce il totale controllo del ciclo di vita del software ⚙️, l'assenza totale di dipendenze esterne vulnerabili 🛡️ e la massima longevità del codice ( Zero Vendor Lock-in 🇮🇹🚫🔒 ).
</details>

<details>
<summary><b>🔹 🛡️🔐 Massimi Standard di Sicurezza dei Dati ( CAD ) :</b></summary>
<br>In linea con i requisiti del Codice dell'Amministrazione Digitale 📜, l'architettura integra il meccanismo di <b>🔑 Key Wrapping 🔑🎁 (PBKDF2 + WebAuthn PRF 🔐🧬 / HKDF-SHA256 + AES-GCM)</b>, la derivazione forense del <b><code>DEV-ID</code> 🫆</b> via HMAC-SHA256 e la persistenza di sessione con scadenza temporale TTL, timer attivo <code>sessionExpiryTimer</code>, epoca atomica di blocco <code>vaultLockEpoch</code> e controllo contro l'arretramento dell'orologio di sistema (<code>sessionKeyStore</code> ⏳🔑 con tolleranza anti-rollback, 10 minuti): sul Service Worker la Master Key non è solo non esportabile in RAM 🧠, ma viene cifrata a riposo su IndexedDB 🗄️ tramite un pacchetto protetto (<code>wrapped_master_key</code>) derivato dai byte del PIN dell'operatore (<code>900.000</code> iterazioni PBKDF2 con fallback <code>100.000</code>, <code>SHA-256</code>, lockout unificato via <code>registerPinFailure</code>, controllo di non banalità del PIN <code>validateNonTrivialPin</code> su 16–32 caratteri e blocco anti-sovrascrittura se già configurato) e tramite credenziale Passkey (<code>prf_wrapped_master_key</code> derivato via HKDF-SHA256 e salt casuale, con separazione esplicita degli errori PIN/PRF, coda mutex FIFO <code>enqueuePinOperation</code>, helper/rate-limit anti-hammering e contatore biometrico non distruttivo <code>MAX_PRF_ATTEMPTS = 9</code>). Lato client, i flussi di sessione, il controllo all'avvio/refresh, il blocco in background a 60s 🔒⏱️, gli avvisi dedicati di chiusura Caveau 🔔 e inattività / limite massimo di consultazione del visore 👁️⏳, il timer di inattività e i fallback multilivello sono gestiti dal modulo <i>PanzerVaultManager</i> (con configurazione protetta tramite <code>deepFreeze</code> ricorsivo ❄️🛡️ e funzioni documentate con JSDoc ed emoji 📚✨). Al termine di ogni elaborazione e nella gestione della sessione, i buffer binari e i byte grezzi vengono bonificati forzatamente ( <code>Uint8Array.fill(0)</code> 🧹 ) con slicing esatto delle viste ✂️ per azzerare il rischio di ispezione della memoria 🕵️❌, affiancando la consultazione isolata dei file nel <b>Visore Sandbox 🔒👁️</b> con bonifica DOM nativa senza <code>innerHTML</code> e la verifica forense offline 🔍🧪 tramite <code>PANZER_ANALISI_FORENSE_DEMO.html</code> <code>v3.8</code>.
<br>
<b>NOVITÀ 🪖 v7.x+ :</b> Il sistema consolida il protocollo di sterilizzazione degli errori ( 🕳️ Black-Hole ), che annulla l'esposizione di stack trace, impedendo attacchi di <i>🏴‍☠️ side-channel profiling</i>, affianca il DNA Check 🔬🧬 (inclusa la decompressione streaming multi-chunk PDF <code>v5.6</code> con catene di filtri ordinate via <code>createPdfFilterStream</code> e <code>scanPdfStreamStreaming</code>, la politica configurabile in <code>CONFIG.minSizeMap.pdf</code> e il supporto alle firme <code>PAdES / CAdES / P7M</code>) anche sul plaintext decifrato estratto dal Bunker 📦🛡️, sigilla le risorse non cifrate del Magazzino (<code>userCache</code> 📦🔓) con impronta <code>X-PWA-Hash</code> legata a contesto e salt, applica il filtro online selettivo a caveau chiuso 🔒🌐 e le verifiche anti-CSRF su <code>fetch</code>, impedisce che un cambio indietro dell'orologio di sistema estenda indebitamente la sessione salvata, verifica la robustezza del PIN ed espone pagine autonome tematizzate runtime via <code>UI_THEME</code> / <code>SET_UI_THEME</code> (<code>generateUnlockPage</code> <code>v2.5</code> con verifica sessione prima del form e <code>generateErrorPage</code> <code>v2.5</code> con segnalazione email a nonce monouso, alimentate da <code>UNLOCK_PAGE_THEME</code>, <code>ERROR_PAGE_THEME</code> e blocker themes sigillati con <code>deepFreeze</code> in <code>app.js</code> <code>v2.4.7.0</code> / <code>SDK</code> <code>v2.4.0.0</code>) quando serve sbloccare il caveau o gestire il fallback offline.
</details>

<details>
<summary><b>🔹 🇪🇺📜 Licenza di Riuso : EUPL v1.2 ( European Union Public Licence )</b></summary>
<br>Il software è rilasciato in conformità all'<b>Art. 69 del CAD 📜</b> ( Riuso delle soluzioni tecnologiche tra Pubbliche Amministrazioni 🏛️ ). <br> La licenza 🇪🇺 EUPL v1.2 garantisce la condivisione gratuita 💰 del codice tra Enti Locali, obbligando a mantenere la modalità aperta per le modifiche future 🔄 e proteggendo i diritti d'autore della stesura originaria ©️.
</details>

<details>
<summary><b>🔹 📖 Indicizzazione e Catalogo Developers Italia :</b></summary>
<br>Il codice è nativamente predisposto per il censimento automatico nel Catalogo Nazionale dei programmi riutilizzabili di AgID 🏛️🔍. L'architettura include i metadati standardizzati descritti nel file <code>publiccode.yml</code> 📜, permettendo a qualsiasi Comune o Ente Pubblico di importare e riadattare l'engine per le proprie esigenze sul territorio 🇮🇹.
</details>

---
[↩ Torna alla Home](home) 🏠

👉 ⚙️ **[Capitolo 2:<br>Architettura e Funzionamento<br>( *Bunker Mode* 🛡️📦) ](2-funzionamento)**
 - 🔀🎛️ Flussi logici di intercettazione, crittografia AES-GCM (PIN & WebAuthn PRF) del Vault e logica dei timeout di rete.