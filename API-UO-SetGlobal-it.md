# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Scrive un’impostazione per UO.GetGlobal. Scrivere nuovamente la stessa chiave sostituisce il valore.

## Sintassi esatta

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Parametri

- `name` — Nome nella forma breve. Maiuscole e minuscole contano: "Loot" e "loot" sono chiavi diverse, non percorsi di file.
- `GlobalRegion` — GlobalRegion è un’etichetta di regione scelta dall’utente, VarName la sua chiave. Entrambe diventano stringhe senza distinzione tra maiuscole e minuscole. 0 e 1 sono ammessi ma NON abilitano condivisione tra profili o archiviazione sul server. Non inserire il separatore U+001F nei nomi.
- `VarName` — GlobalRegion è un’etichetta di regione scelta dall’utente, VarName la sua chiave. Entrambe diventano stringhe senza distinzione tra maiuscole e minuscole. 0 e 1 sono ammessi ma NON abilitano condivisione tra profili o archiviazione sul server. Non inserire il separatore U+001F nei nomi.
- `value` — Valore da salvare. La forma breve accetta String, Integer o Decimal, ma memorizza testo. Le forme numeriche usano la cultura .NET corrente; passare CStr(number) per testo numerico portabile. Anche VarValue della forma con regione viene convertito in testo.
- `VarValue` — Valore da salvare. La forma breve accetta String, Integer o Decimal, ma memorizza testo. Le forme numeriche usano la cultura .NET corrente; passare CStr(number) per testo numerico portabile. Anche VarValue della forma con regione viene convertito in testo.

## Restituisce

Unit — nessun valore restituito. Chiamare come istruzione separata, senza assegnare il risultato o confrontarlo con TRUE.

## Comportamento

- Le forme breve e con regione usano archivi indipendenti nello stato del runtime corrente. SetGlobal("x", value) non scrive in GetGlobal(0, "x"). Le istantanee includono entrambi, ma la chiamata non scrive file: lo fa il salvataggio del profilo. Gli altri profili non ricevono i valori automaticamente. VAR/Dim globali e GList sono separati.
- "N/A" memorizzato nella forma breve e "" nella forma con regione non si distinguono da una chiave assente usando solo GetGlobal. Evitare questi marcatori nei dati oppure usare una chiave di presenza. Controllare il testo prima di convertirlo in numero.
- Valore da salvare. La forma breve accetta String, Integer o Decimal, ma memorizza testo. Le forme numeriche usano la cultura .NET corrente; passare CStr(number) per testo numerico portabile. Anche VarValue della forma con regione viene convertito in testo.
- [UO.GetGlobal](API-UO-GetGlobal-it) · [UO.SetGlobal](API-UO-SetGlobal-it) · [UO.GListGet](API-UO-GListGet-it)
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

Scrive un’impostazione per UO.GetGlobal. Scrivere nuovamente la stessa chiave sostituisce il valore.

#### 1. SetGlobal

name, value

Globals blocca il proprio dizionario. SetGlobal converte i numeri in testo e scrive la chiave esatta; GetGlobal la cerca e restituisce "N/A" se manca.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; funzione `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility converte gli argomenti con Text e unisce regione e nome tramite U+001F. GlobalVariables ignora maiuscole e minuscole. La scrittura sostituisce il valore; una chiave assente restituisce una stringa vuota.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copia entrambi i dizionari in un’istantanea. Restore chiama Globals.Replace per i nomi brevi e sostituisce GlobalVariables per le regioni. Le differenze di maiuscole nei nomi brevi restano; questo codice non scrive direttamente file.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; funzione `Capture`.

"N/A" memorizzato nella forma breve e "" nella forma con regione non si distinguono da una chiave assente usando solo GetGlobal. Evitare questi marcatori nei dati oppure usare una chiave di presenza. Controllare il testo prima di convertirlo in numero.


## Esempi

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Scrive un’impostazione per UO.GetGlobal. Scrivere nuovamente la stessa chiave sostituisce il
# valore.
#
# Unit — nessun valore restituito. Chiamare come istruzione separata, senza assegnare il
# risultato o confrontarlo con TRUE.

SUB Main()
    # Ritardo: manual.delay è il nome; 350/600 sono millisecondi. IsNumeric verifica prima di Val.
    # WAIT sospende solo questo script e non modifica la velocità di rete.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ritardo: manual.delay è il nome; 350/600 sono millisecondi. IsNumeric verifica prima di Val. WAIT sospende solo questo script e non modifica la velocità di rete.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Scrive un’impostazione per UO.GetGlobal. Scrivere nuovamente la stessa chiave sostituisce il
# valore.
#
# Unit — nessun valore restituito. Chiamare come istruzione separata, senza assegnare il
# risultato o confrontarlo con TRUE.

SUB Main()
    # Modalità: manual e gather sono regioni diverse, mode è la chiave. MANUAL/MODE trova
    # manual/mode. Solo hide richiede Hiding; SetGlobal non esegue azioni di gioco.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modalità: manual e gather sono regioni diverse, mode è la chiave. MANUAL/MODE trova manual/mode. Solo hide richiede Hiding; SetGlobal non esegue azioni di gioco.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Scrive un’impostazione per UO.GetGlobal. Scrivere nuovamente la stessa chiave sostituisce il
# valore.
#
# Unit — nessun valore restituito. Chiamare come istruzione separata, senza assegnare il
# risultato o confrontarlo con TRUE.

SUB Main()
    # ReadDelay(name, fallback) è riportata per intero: usa 350 ms se il valore manca, non è
    # numerico o è fuori da 50–5000. Il ciclo attende tre volte, non all’infinito.

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadDelay(name, fallback) è riportata per intero: usa 350 ms se il valore manca, non è numerico o è fuori da 50–5000. Il ciclo attende tre volte, non all’infinito.

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
