# UO.SetBadLocation

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge X/Y all'elenco delle celle vietate per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ, PMove e richieste GetPathArray/GetPathArray3D.

## Sintassi esatta

```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

## Parametri

- `X` — Mondo X escluso cell.
- `Y` — Mondo Y escluso cell.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.

## Comportamento

- La chiave è composta da X/Y, senza tessera e Z. Le coordinate devono essere numeri interi compresi tra 0..65535; uscire dall'intervallo provoca un errore di script.
- I divieti si applicano a runtime dello script chiamante. La nuova rotta o richiesta ne riceve uno snapshot. Un percorso già in esecuzione salva la sua istantanea, incluso il ricalcolo interno. Dopo aver modificato l'elenco, iniziare un nuovo percorso.
- Questo non è un cambiamento della mappa: il normale movimento manuale e gli altri percorsi di runtime non ricevono questo divieto. Puoi lasciare la casella originale, anche se è contrassegnata come vietata.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Aggiunge X/Y all'elenco delle celle vietate per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ, PMove e richieste GetPathArray/GetPathArray3D.

Moduli registrati:
```text
UO.SetBadLocation(X:Any, Y:Any) -> Unit
```

La chiave è composta da X/Y, senza tessera e Z. Le coordinate devono essere numeri interi compresi tra 0..65535; uscire dall'intervallo provoca un errore di script.

Frammento testato C#:
```csharp
case "setbadlocation":
                {
                    int x = Arg(0), y = Arg(1);
                    if (x < 0 || x > ushort.MaxValue || y < 0 || y > ushort.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadLocation requires world X/Y in 0..65535.");
                    state.BadLocations.Add(x + "," + y);
                    return InjectionValue.Unit;
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non il numero di passi.


## Esempi

### Escludere la cella adiacente dal calcolo

```vb
# Escludere la cella adiacente dal calcolo
#
# Aggiunge X/Y all'elenco delle celle vietate per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ,
# PMove e richiede GetPathArray/GetPathArray3D.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # X/Y - cella a est del carattere.
    # Se è possibile un attraversamento, viene restituito un altro percorso completo; il personaggio non si muove.

    UO.SetBadLocation(UO.GetX() + 1, UO.GetY())
    VAR path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- X/Y - cella a est del carattere.
- Se è possibile un attraversamento, viene restituito un altro percorso completo; il personaggio non si muove.

### Aggiungi due celle

```vb
# Aggiungi due celle
#
# Aggiunge X/Y all'elenco delle celle vietate per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ,
# PMove e richiede GetPathArray/GetPathArray3D.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # Ogni chiamata aggiunge una coppia X/Y.
    # La ripetizione di una coppia non crea un secondo divieto separato; Z non è un parametro.

    UO.SetBadLocation(1445, 1690)
    UO.SetBadLocation(1445, 1691)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni chiamata aggiunge una coppia X/Y.
- La ripetizione di una coppia non crea un secondo divieto separato; Z non è un parametro.

### Cancella i divieti delle applicazioni prima del nuovo percorso

```vb
# Cancella i divieti delle applicazioni prima del nuovo percorso
#
# Aggiunge X/Y all'elenco delle celle vietate per i seguenti percorsi MoveXY, NewMoveXY, MoveXYZ,
# PMove e richiede GetPathArray/GetPathArray3D.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; questo non è true/false e non è un numero
# passi.

SUB Main()
    # ClearBadLocationList cancella tutte le coppie salvate.
    # Gli ostacoli naturali sulla mappa vengono comunque presi in considerazione.

    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClearBadLocationList cancella tutte le coppie salvate.
- Gli ostacoli naturali sulla mappa vengono comunque presi in considerazione.

---

[ru](API-UO-SetBadLocation) · [en](API-UO-SetBadLocation-en) · [uk](API-UO-SetBadLocation-uk) · [de](API-UO-SetBadLocation-de) · [fr](API-UO-SetBadLocation-fr) · [it](API-UO-SetBadLocation-it) · [es](API-UO-SetBadLocation-es) · [zh-tw](API-UO-SetBadLocation-zh-tw) · [ja](API-UO-SetBadLocation-ja) · [ko](API-UO-SetBadLocation-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
