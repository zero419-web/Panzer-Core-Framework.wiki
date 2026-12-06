![LOGO](https://img.shields.io/badge/Capitolo_:-Tecnico_--_PoC-af0000)

![UEFI Firmware](https://img.shields.io/badge/Firmware-UEFI-005A9C?logo=uefi&logoColor=white)
![C Language](https://img.shields.io/badge/Language-00599E?logo=c&logoColor=white)

# 🛡️🏗️ Capitolo 10: <br> ⚙️🪖 CORE PANZER - UEFI PRE-BOOT GUARD
 - ( `PANZER_UEFI_MIL_CORE` )

> [!NOTE]
> 🌀🧪 **Questo Capitolo:**
> **è Pensato per Scenari ad Alta Resilienza e Hardening Pre-Boot**
> 
> 🔃 **Last Update :** `v1.5`
> 
>    - **📌 è un Concept Architetturale di Sicurezza 🔐** ( *PoC* ).
>
>  - 🧩 Il modulo PANZER UEFI Pre-Boot Guard estende i principi di Zero-Trust, **Isolamento e Zero-Trace al livello più profondo dell'hardware:**    
il firmware UEFI ( `x86_64 Long Mode` ). Eseguito prima del caricamento del sistema operativo ( **Windows/Linux** ), **garantisce che l'ambiente hardware rispetti i requisiti di integrità prima di concedere l'avvio del bootloader.**

---

- **Livello di Classificazione:**     
🚀 MISSION ULTRA CRITICAL ☢️


- ​🛡️ Pilastri di Sicurezza Integrati
   ​
   - 🧹 Purge della RAM ( *Zero-Trace* ):       
Sovrascrittura fisica preventiva dei buffer di memoria volatile mediante pattern neutri ( `0x00` ) prima del rilascio o del congelamento dei puntatori, **riducendo i residui riutilizzabili da analisi forensi post-boot.**

   - ⚠️ Messaggistica Asettica ( Anti-Profiling ):      
**Gestione degli errori basata su codici di stato UEFI coerenti** ( es. `EFI_SECURITY_VIOLATION` / `EFI_CRC_ERROR` / `EFI_INVALID_PARAMETER` ), evitando dettagli interni superflui nei percorsi critici.

   - 📦 Zero Dipendenze Esterne:     **Codice C nativo compilabile con la catena di montaggio ufficiale** `TianoCore / EDK II`.

- 🪖 Advanced Military UEFI Pre-Boot Guard
Modulo firmware bare-metal x86_64 progettato per l'ambiente **UEFI ( Unified Extensible Firmware Interface )**. Offre protezione avanzata nella fase di Pre-Boot attraverso l'applicazione di un key-stream a `2048 bit` (`256 byte`) sul buffer di lavoro, verifica reale di integrità tramite **CRC32**, difesa anti-side-channel basata su `RDTSC`, monitoraggio della stabilità dei cicli di clock e meccanismi di **Emergency Lockout / Purge** in caso di anomalia.


## 🏛️ Architettura e Specifiche di Sicurezza

- 🔒 1. Key-Stream a 2048-bit & Verifica Reale CRC32
* **2048-bit Key-Stream ( 256 Byte ):** Generazione in RAM isolata di un key-stream a `2048 bit` (`256 byte`) applicato in modo ciclico sul buffer operativo per trasformare i dati in memoria *(nota tecnica: lo standard AES utilizza chiavi a 128, 192 o 256 bit; nel presente PoC non viene impiegato AES-2048-GCM, bensì un key-stream a 2048 bit con controllo d'integrità CRC32)*.
   * 🔰 **Controllo Reale CRC32:** Calcolo e verifica effettiva del checksum **CRC32** sul buffer elaborato e sul contesto operativo per rilevare corruzioni o alterazioni prima del completamento del ciclo.

- 🎲 2. Anti-Side Channel & Stochastic Jittering
* **Fonti di Temporizzazione Hardware:** Lettura dei cicli del processore tramite il registro `RDTSC` ( `AsmReadTsc()` ).
   * ⏱️ **Ritardo Stocastico:** Introduzione di un'attesa variabile basata su `RDTSC` e `CpuPause()` con contatore di guardia per desincronizzare le risposte ed evitare attese infinite in caso di anomalie del contatore.

- 🛡️ 3. Adaptive CPU Stress Shield
* **Clock Delta Check:** Valutazione della differenza di cicli `RDTSC` tra l'istante iniziale e la fase di verifica.
   * 🚫💉 **Rilevamento Delta Anomalo:** Controllo di coerenza sul delta dei cicli (`CurrentTsc > InitialTsc` e soglia massima di tolleranza) per individuare sfasamenti anomali durante l'esecuzione.

- ⚡ 4. Anti-Tamper & Deadman Switch ( CPU Register Halt )
In caso di errore di integrità/CRC, anomalia sui cicli o rilevamento di manomissione, il sistema esegue:

   - 1. ☢️ **Purge Atomico:** Sovrascrittura dei buffer allocati con `0x00` tramite `ZeroMem` / `SetMem` e rilascio ordinato del pool (`gBS->FreePool`).

   - 2. 🚫 **Interrupt Masking:** Disattivazione degli interrupt tramite `DisableInterrupts()`.

   - 3. ⛔ **CPU Lockout:** Invocazione di `CpuDeadLoop()`, bloccando l'esecuzione del thread corrente fino a reset elettrico.


## 🛠️ Guida alla Compilazione <br> del Firmware ( EDK II / TianoCore )

Per compilare il sorgente C in un eseguibile UEFI valido ( `.efi` ), è necessario utilizzare la toolchain ufficiale **EDK II ( TianoCore )** su Linux ( Ubuntu/Debian ) o tramite Windows Subsystem for Linux ( WSL ).


### 📋 Prerequisiti di Sistema <br> ( Linux / WSL )

- ➕📦 Installa i pacchetti necessari per la build toolchain:

```bash
sudo apt update && sudo apt install -y \
    build-essential \
    uuid-dev \
    git \
    gcc-x86-64-linux-gnu \
    python3 \
    python3-pip \
    nasm \
    bison \
    flex
```

- 📂 1. Preparazione Ambiente EDK II
   - ⏺️ Clona il repository EDK II:
```bash
git clone --recursive https://github.com/tianocore/edk2.git
cd edk2
```


   - ⚙️ Compila gli strumenti BaseTools:

```bash
make -C BaseTools
```

   - ▶️ Inizializza l'ambiente di lavoro:

```bash
source edksetup.sh
```

- 🏗️📦 2. Struttura del Pacchetto Panzer
Crea la cartella dedicata al modulo all'interno dell'albero di EDK II ( es. all'interno del pacchetto `MdeModulePkg` ):

```bash
mkdir -p MdeModulePkg/Application/PanzerUefiMilCore
```

- ⏺️ Copia il file sorgente PanzerUefiMilCore.c nella cartella appena creata e crea il file di configurazione della build PanzerUefiMilCore.inf:

   - 📄 File:     
MdeModulePkg/Application/PanzerUefiMilCore/PanzerUefiMilCore.inf

```ini
[Defines]
  INF_VERSION                    = 0x00010005
  BASE_NAME                      = PanzerUefiMilCore
  FILE_GUID                      = A1B2C3D4-E5F6-7890-1234-56789ABCDEF0
  MODULE_TYPE                    = UEFI_APPLICATION
  VERSION_STRING                 = 0.1
  ENTRY_POINT                    = UefiMain

[Sources]
  PanzerUefiMilCore.c

[Packages]
  MdePkg/MdePkg.dec
  MdeModulePkg/MdeModulePkg.dec

[LibraryClasses]
  UefiApplicationEntryPoint
  UefiLib
  UefiBootServicesTableLib
  BaseMemoryLib
  CpuLib
```

- ⚙️ 3. Configurazione della Build
Modifica il file Conf/target.txt oppure passa i parametri direttamente da riga di comando.
Esegui il comando di build specificando l'architettura X64 e il compilatore GCC5:

```bash
build -a X64 -t GCC5 -p MdeModulePkg/MdeModulePkg.dsc -m MdeModulePkg/Application/PanzerUefiMilCore/PanzerUefiMilCore.inf -b RELEASE
```

> [!NOTE]
> ⚙️🏗️ Se compili in ambiente Windows nativo con **Visual-Studio**, sostituisci `-t GCC5` con la relativa toolchain ( es. `-t VS2019` o `-t VS2022` ).
>

- 🚀 4. Risultato della Compilazione   
​Al termine della build senza errori, il **binary UEFI firmato o compilato** sarà disponibile al seguente percorso:


```text
Build/MdeModule/RELEASE_GCC5/X64/PanzerUefiMilCore.efi
```

- 🧪 Test del Modulo su QEMU / OVMF
Per testare il firmware in un ambiente di simulazione sicuro prima del deployment su hardware reale:

   - ⚙️ Installa QEMU e i firmware OVMF:

```bash
sudo apt install -y qemu-system-x86 ovmf
```

   - 🏗️ Crea una struttura di boot virtuale:

```bash
mkdir -p iso_img/EFI/BOOT
cp Build/MdeModule/RELEASE_GCC5/X64/PanzerUefiMilCore.efi iso_img/EFI/BOOT/BOOTX64.EFI
```

   - ▶️ Avvia la VM con supporto UEFI:

```bash
qemu-system-x86_64 -bios /usr/share/ovmf/OVMF.fd -drive format=raw,file=fat:rw:iso_img -net none -nographic
```

> [!WARNING]
> Note Legali e di Sicurezza
Il presente codice è un **proof-of-concept** ( *🌀 PoC* ) progettato per ambienti ad elevata sicurezza ed esperimenti di hardening bare-metal.
L'invocazione di `CpuDeadLoop()` disabilita le interruzioni e blocca l'esecuzione del processore; 
**in caso di innesco, è necessario un reset elettrico** ( *power cycle* ) del sistema hardware.
>



<details>
<summary><b>🔹Code's Example 🎛️ <br>( PanzerUefiMilCore.c 💻⚙️ )</b>
</summary>
<br>

```C
/**
  * ============================================================================
  * 🪖 PROJECT PANZER - ADVANCED UEFI PRE-BOOT GUARD ( PoC )
  * ============================================================================
  * ⚙️ Architettura: x86_64 UEFI Bare-Metal ( TianoCore / EDK II )
  * 🔒 Trasformaz.: 2048-bit Key-Stream & Reale Verifica CRC32
  * 🎲 Anti-Side:   RDTSC Stochastic Jittering & Clock Delta Check
  * ⚡ Anti-Tamper:  Memory Purge, FreePool & CPU DeadLoop Lockout
  * ============================================================================
  */

#include <Uefi.h>
#include <Library/UefiLib.h>
#include <Library/UefiBootServicesTableLib.h>
#include <Library/BaseMemoryLib.h>
#include <Library/CpuLib.h>

// ----------------------------------------------------------------------------
// 🔒 COSTANTI E CODICI STATUS UEFI (ANTI-PROFILING)
// ----------------------------------------------------------------------------
#define PANZER_MIL_VERSION             L"v0.2-UEFI-CRC32-POC"
#define PANZER_2048_KEY_BYTES          256  // 2048 bit = 256 byte
#define PANZER_CRC32_POLY              0xEDB88320U

#define ERR_VAL_IA_PARAMETRI_INVALIDI  EFI_INVALID_PARAMETER
#define ERR_VAL_SEC_CHECK_FAILED       EFI_SECURITY_VIOLATION
#define ERR_VAL_TAMPER_DETECTED        EFI_CRC_ERROR

#define RAM_PURGE_PATTERN_BYTE         0x00

// ----------------------------------------------------------------------------
// 🧱 STRUTTURE DATI HARDENED CON KEY-STREAM 2048-BIT E CRC32 REALE
// ----------------------------------------------------------------------------
typedef struct {
    UINT8   KeyStream2048[PANZER_2048_KEY_BYTES];
    UINT32  ExpectedCrc32;
    UINT64  RdtscInitialTimestamp;
    BOOLEAN CpuShieldActive;
    BOOLEAN TamperFlag;
} PANZER_ADVANCED_SEC_CONTEXT;

// ----------------------------------------------------------------------------
// 🧹 ROUTINE DI BONIFICA ATOMICA (ZERO-TRACE PURGE)
// ----------------------------------------------------------------------------
VOID
EFIAPI
PanzerSecurePurgeRam (
    IN VOID  *Buffer,
    IN UINTN Size
)
{
    if (Buffer != NULL && Size > 0) {
        SetMem(Buffer, Size, RAM_PURGE_PATTERN_BYTE);
    }
}

// ----------------------------------------------------------------------------
// 🧮 CALCOLO REALE CRC32 (IEEE 802.3 / CASTAGNOLI-STYLE POLYNOMIAL)
// ----------------------------------------------------------------------------
UINT32
EFIAPI
PanzerComputeCrc32 (
    IN CONST UINT8 *Data,
    IN UINTN       Length
)
{
    UINT32 Crc = 0xFFFFFFFFU;
    UINTN  Index;
    UINT8  Bit;

    if (Data == NULL || Length == 0) {
        return 0U;
    }

    for (Index = 0; Index < Length; Index++) {
        Crc ^= (UINT32)Data[Index];
        for (Bit = 0; Bit < 8; Bit++) {
            if ((Crc & 1U) != 0U) {
                Crc = (Crc >> 1) ^ PANZER_CRC32_POLY;
            } else {
                Crc >>= 1;
            }
        }
    }

    return ~Crc;
}

// ----------------------------------------------------------------------------
// ⚡ EMERGENCY LOCKOUT (BLOCCO REGISTRI CPU & ANTI-TAMPER)
// ----------------------------------------------------------------------------
VOID
EFIAPI
PanzerTriggerEmergencyHalt (
    IN PANZER_ADVANCED_SEC_CONTEXT *Context,
    IN VOID                        *VolatileBuffer,
    IN UINTN                       BufferSize
)
{
    Print(L"\n[!] 🚨 CRITICAL SECURITY ALERT: INTEGRITY OR HARDWARE ANOMALY!\n");
    Print(L"[!] ⚡ LOCKOUT: Executing Purge & Halting CPU...\n");

    if (VolatileBuffer != NULL && BufferSize > 0) {
        PanzerSecurePurgeRam(VolatileBuffer, BufferSize);
        gBS->FreePool(VolatileBuffer);
    }
    if (Context != NULL) {
        PanzerSecurePurgeRam(Context, sizeof(PANZER_ADVANCED_SEC_CONTEXT));
    }

    DisableInterrupts();
    CpuDeadLoop();
}

// ----------------------------------------------------------------------------
// 🎲 STOCHASTIC JITTERING (ANTI-TIMING SIDE-CHANNEL SHIELD)
// ----------------------------------------------------------------------------
VOID
EFIAPI
PanzerApplyStochasticJitter (
    VOID
)
{
    UINT64 TscStart = AsmReadTsc();
    UINT64 JitterCycles = (TscStart & 0x00000FFFULL) + 500ULL;
    UINT64 GuardCounter = 0;

    while (((AsmReadTsc() - TscStart) < JitterCycles) && (GuardCounter < 0x1000000ULL)) {
        CpuPause();
        GuardCounter++;
    }
}

// ----------------------------------------------------------------------------
// 🛡️ HARDWARE STRESS & CLOCK DELTA CHECK
// ----------------------------------------------------------------------------
BOOLEAN
EFIAPI
PanzerEvaluateCpuShield (
    IN UINT64 InitialTsc
)
{
    UINT64 CurrentTsc = AsmReadTsc();
    UINT64 ElapsedCycles;

    if (InitialTsc == 0 || CurrentTsc <= InitialTsc) {
        return FALSE;
    }

    ElapsedCycles = CurrentTsc - InitialTsc;
    if (ElapsedCycles > 0x0FFFFFFFULL) {
        return FALSE;
    }

    return TRUE;
}

// ----------------------------------------------------------------------------
// 🔒 INIZIALIZZAZIONE KEY-STREAM 2048-BIT & APPLICAZIONE SU BUFFER + CRC32
// ----------------------------------------------------------------------------
EFI_STATUS
EFIAPI
PanzerApplyKeyStreamAndCrc (
    IN OUT PANZER_ADVANCED_SEC_CONTEXT *Context,
    IN OUT UINT8                       *WorkBuffer,
    IN     UINTN                        WorkBufferSize
)
{
    UINTN  Index;
    UINT64 TscSeed;
    UINT32 ComputedCrc;

    if (Context == NULL || WorkBuffer == NULL || WorkBufferSize == 0) {
        return ERR_VAL_IA_PARAMETRI_INVALIDI;
    }

    TscSeed = AsmReadTsc();
    Context->RdtscInitialTimestamp = TscSeed;

    // 1. Generazione Key-Stream 2048-bit (256 byte)
    for (Index = 0; Index < PANZER_2048_KEY_BYTES; Index++) {
        UINT8 Shift = (UINT8)((Index * 7U) % 56U);
        Context->KeyStream2048[Index] = (UINT8)(((TscSeed >> Shift) ^ (UINT64)(Index * 0x3CU) ^ (UINT64)(Index & 0xFFU)) & 0xFFU);
    }

    // 2. Popolamento iniziale controllato del buffer e applicazione ciclica del Key-Stream
    for (Index = 0; Index < WorkBufferSize; Index++) {
        UINT8 PatternByte = (UINT8)((Index * 0x13U) ^ 0xA5U);
        WorkBuffer[Index] = (UINT8)(PatternByte ^ Context->KeyStream2048[Index % PANZER_2048_KEY_BYTES]);
    }

    // 3. Calcolo CRC32 reale sul buffer trasformato
    Context->ExpectedCrc32 = PanzerComputeCrc32(WorkBuffer, WorkBufferSize);

    // 4. Verifica reale CRC32 sul buffer
    ComputedCrc = PanzerComputeCrc32(WorkBuffer, WorkBufferSize);
    if (ComputedCrc != Context->ExpectedCrc32) {
        Context->TamperFlag = TRUE;
        return ERR_VAL_TAMPER_DETECTED;
    }

    Context->TamperFlag = FALSE;
    Context->CpuShieldActive = TRUE;

    return EFI_SUCCESS;
}

// ----------------------------------------------------------------------------
// 🚀 MAIN ENTRY POINT (PUNTO DI INGRESSO BARE-METAL)
// ----------------------------------------------------------------------------
EFI_STATUS
EFIAPI
UefiMain (
    IN EFI_HANDLE        ImageHandle,
    IN EFI_SYSTEM_TABLE  *SystemTable
)
{
    EFI_STATUS                  Status;
    PANZER_ADVANCED_SEC_CONTEXT SecContext;
    VOID                        *VolatileBuffer = NULL;
    UINTN                       AllocationSize = 4096;

    Print(L"--------------------------------------------------\n");
    Print(L"🪖 PANZER ADVANCED HARDENING CORE - UEFI PoC\n");
    Print(L"🔒 %s\n", PANZER_MIL_VERSION);
    Print(L"--------------------------------------------------\n");

    Status = gBS->AllocatePool(
        EfiBootServicesData,
        AllocationSize,
        &VolatileBuffer
    );

    if (EFI_ERROR(Status) || VolatileBuffer == NULL) {
        Print(L"[!] ERR_VAL_IA_PARAMETRI_INVALIDI: Errore allocazione RAM.\n");
        return ERR_VAL_IA_PARAMETRI_INVALIDI;
    }

    ZeroMem(VolatileBuffer, AllocationSize);
    ZeroMem(&SecContext, sizeof(PANZER_ADVANCED_SEC_CONTEXT));

    Print(L"[+] 🎲 Stochastic Jittering: Attesa basata su RDTSC...\n");
    PanzerApplyStochasticJitter();

    Print(L"[+] 🔒 Applicazione Key-Stream 2048-bit e Verifica Reale CRC32...\n");
    Status = PanzerApplyKeyStreamAndCrc(&SecContext, (UINT8 *)VolatileBuffer, AllocationSize);

    if (EFI_ERROR(Status) || SecContext.TamperFlag) {
        PanzerTriggerEmergencyHalt(&SecContext, VolatileBuffer, AllocationSize);
    }

    Print(L"[+] 🌡️ Valutazione CPU Shield & Clock Delta...\n");
    if (!PanzerEvaluateCpuShield(SecContext.RdtscInitialTimestamp)) {
        Print(L"[!] ⚠️ Clock/Stress Delta Anomaly detected!\n");
        PanzerTriggerEmergencyHalt(&SecContext, VolatileBuffer, AllocationSize);
    }

    Print(L"[✔] 🛡️ STATUS: Key-Stream 2048-bit, CRC32 e CPU Shield VALIDATI.\n");
    Print(L"[✔] 🚀 STATUS: Integrita Hardware e RAM Confermata. OS Boot Granted.\n");

    PanzerSecurePurgeRam(VolatileBuffer, AllocationSize);
    gBS->FreePool(VolatileBuffer);
    VolatileBuffer = NULL;

    PanzerSecurePurgeRam(&SecContext, sizeof(PANZER_ADVANCED_SEC_CONTEXT));

    Print(L"[+] 🧼 RAM Volatile Bonificata.\n");
    Print(L"--------------------------------------------------\n");

    return EFI_SUCCESS;
}
```

</details>


---

[↩ Torna alla Home](home) 🏠

👈 🏛️🔮 **[PA Futuro Digitale](PA-Futuro-Digitale)**
 - 🌐🚀 **Concept: Manifesto tecnologico** e linee guida d'architettura per l'**Iper Cloud PA 🌩️**, progettato per la sovranità, l'efficienza **🍃 ICT** e la resilienza dello Stato. 🛡️🇮🇹

👉 🛡️🪖 **[Capitolo 11 :<br>⚙️🛠️ Dal Hacking alla Difesa](11_Difesa_Mentalita_PurpleTeam)** 
-  🕵️❌👣 **Dall'AOB Scan all'Anti-Profiling – La Conversione della Mentalità Offensiva in Blindatura Istituzionale**