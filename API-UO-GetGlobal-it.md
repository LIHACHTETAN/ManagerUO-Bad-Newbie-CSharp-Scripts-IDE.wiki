# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un’impostazione dello script identificata da un nome, come un ritardo o una modalità. Questo archivio API è distinto dalle variabili BASIC.

## Sintassi esatta

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Parametri

- `name` — Nome nella forma breve. Maiuscole e minuscole contano: "Loot" e "loot" sono chiavi diverse, non percorsi di file.
- `GlobalRegion` — GlobalRegion è un’etichetta di regione scelta dall’utente, VarName la sua chiave. Entrambe diventano stringhe senza distinzione tra maiuscole e minuscole. 0 e 1 sono ammessi ma NON abilitano condivisione tra profili o archiviazione sul server. Non inserire il separatore U+001F nei nomi.
- `VarName` — GlobalRegion è un’etichetta di regione scelta dall’utente, VarName la sua chiave. Entrambe diventano stringhe senza distinzione tra maiuscole e minuscole. 0 e 1 sono ammessi ma NON abilitano condivisione tra profili o archiviazione sul server. Non inserire il separatore U+001F nei nomi.

## Restituisce

Sempre String: GetGlobal(name) restituisce testo o "N/A" se manca la chiave. GetGlobal(GlobalRegion, VarName) restituisce realmente testo o "", pur essendo registrata come Any. Non è Boolean né un numero ripristinato automaticamente.

## Comportamento

- Le forme breve e con regione usano archivi indipendenti nello stato del runtime corrente. SetGlobal("x", value) non scrive in GetGlobal(0, "x"). Le istantanee includono entrambi, ma la chiamata non scrive file: lo fa il salvataggio del profilo. Gli altri profili non ricevono i valori automaticamente. VAR/Dim globali e GList sono separati.
- "N/A" memorizzato nella forma breve e "" nella forma con regione non si distinguono da una chiave assente usando solo GetGlobal. Evitare questi marcatori nei dati oppure usare una chiave di presenza. Controllare il testo prima di convertirlo in numero.
- Valore da salvare. La forma breve accetta String, Integer o Decimal, ma memorizza testo. Le forme numeriche usano la cultura .NET corrente; passare CStr(number) per testo numerico portabile. Anche VarValue della forma con regione viene convertito in testo.
- [UO.GetGlobal](API-UO-GetGlobal-it) · [UO.SetGlobal](API-UO-SetGlobal-it) · [UO.GListGet](API-UO-GListGet-it)

### Funzioni interne: dalla chiamata al risultato

Legge un’impostazione dello script identificata da un nome, come un ritardo o una modalità. Questo archivio API è distinto dalle variabili BASIC.

#### 1. GetGlobal

name

Globals blocca il proprio dizionario. SetGlobal converte i numeri in testo e scrive la chiave esatta; GetGlobal la cerca e restituisce "N/A" se manca.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; funzione `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility converte gli argomenti con Text e unisce regione e nome tramite U+001F. GlobalVariables ignora maiuscole e minuscole. La scrittura sostituisce il valore; una chiave assente restituisce una stringa vuota.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copia entrambi i dizionari in un’istantanea. Restore chiama Globals.Replace per i nomi brevi e sostituisce GlobalVariables per le regioni. Le differenze di maiuscole nei nomi brevi restano; questo codice non scrive direttamente file.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; funzione `Capture`.

"N/A" memorizzato nella forma breve e "" nella forma con regione non si distinguono da una chiave assente usando solo GetGlobal. Evitare questi marcatori nei dati oppure usare una chiave di presenza. Controllare il testo prima di convertirlo in numero.


## Esempi

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Legge un’impostazione dello script identificata da un nome, come un ritardo o una modalità.
# Questo archivio API è distinto dalle variabili BASIC.
#
# Sempre String: GetGlobal(name) restituisce testo o "N/A" se manca la chiave.
# GetGlobal(GlobalRegion, VarName) restituisce realmente testo o "", pur essendo registrata come
# Any. Non è Boolean né un numero ripristinato automaticamente.

SUB Main()
    # Ritardo: manual.delay è il nome; 350/600 sono millisecondi. IsNumeric verifica prima di Val.
    # WAIT sospende solo questo script e non modifica la velocità di rete.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ritardo: manual.delay è il nome; 350/600 sono millisecondi. IsNumeric verifica prima di Val. WAIT sospende solo questo script e non modifica la velocità di rete.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Legge un’impostazione dello script identificata da un nome, come un ritardo o una modalità.
# Questo archivio API è distinto dalle variabili BASIC.
#
# Sempre String: GetGlobal(name) restituisce testo o "N/A" se manca la chiave.
# GetGlobal(GlobalRegion, VarName) restituisce realmente testo o "", pur essendo registrata come
# Any. Non è Boolean né un numero ripristinato automaticamente.

SUB Main()
    # Modalità: manual e gather sono regioni diverse, mode è la chiave. MANUAL/MODE trova
    # manual/mode. Solo hide richiede Hiding; SetGlobal non esegue azioni di gioco.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modalità: manual e gather sono regioni diverse, mode è la chiave. MANUAL/MODE trova manual/mode. Solo hide richiede Hiding; SetGlobal non esegue azioni di gioco.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Legge un’impostazione dello script identificata da un nome, come un ritardo o una modalità.
# Questo archivio API è distinto dalle variabili BASIC.
#
# Sempre String: GetGlobal(name) restituisce testo o "N/A" se manca la chiave.
# GetGlobal(GlobalRegion, VarName) restituisce realmente testo o "", pur essendo registrata come
# Any. Non è Boolean né un numero ripristinato automaticamente.

SUB Main()
    # ReadDelay(name, fallback) è riportata per intero: usa 350 ms se il valore manca, non è
    # numerico o è fuori da 50–5000. Il ciclo attende tre volte, non all’infinito.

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

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
