# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge state.UserStatics.

## Sintassi esatta

```text
UO.GetUserStatics() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Righe Array [id, serializedText], ordinate per id. Ciascuno id - Integer, serializedText - String; un dizionario vuoto fornisce un array vuoto.

## Comportamento

- Legge state.UserStatics. La notazione geometrica viene memorizzata come "graphic|x|y|z|hue|map"; le voci di testo AddUserStatic precedenti potrebbero avere un formato diverso. Queste sono voci di utenti locali, non tutte le mappe statiche.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetUserStatics

Legge state.UserStatics.

Righe Array [id, serializedText], ordinate per id. Ciascuno id - Integer, serializedText - String; un dizionario vuoto fornisce un array vuoto.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetUserStatics`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge state.UserStatics.
#
# Righe Array [id, serializedText], ordinate per id. Ciascuno id - Integer, serializedText -
# String; un dizionario vuoto fornisce un array vuoto.

Sub Main()
    # Legge state.UserStatics.

    # Legge state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge state.UserStatics.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge state.UserStatics.
#
# Righe Array [id, serializedText], ordinate per id. Ciascuno id - Integer, serializedText -
# String; un dizionario vuoto fornisce un array vuoto.

Sub Main()
    # Legge state.UserStatics. La notazione geometrica viene memorizzata come "graphic|x|y|z|hue|map"; vecchio
    # Le voci di testo AddUserStatic potrebbero avere un formato diverso. Questi sono gli utenti locali
    # record, non tutte le mappe statiche.

    # Legge state.UserStatics. La notazione geometrica viene memorizzata come "graphic|x|y|z|hue|map"; le voci di testo AddUserStatic precedenti potrebbero avere un formato diverso. Queste sono voci di utenti locali, non tutte le mappe statiche.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge state.UserStatics. La notazione geometrica viene memorizzata come "graphic|x|y|z|hue|map"; le voci di testo AddUserStatic precedenti potrebbero avere un formato diverso. Queste sono voci di utenti locali, non tutte le mappe statiche.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge state.UserStatics.
#
# Righe Array [id, serializedText], ordinate per id. Ciascuno id - Integer, serializedText -
# String; un dizionario vuoto fornisce un array vuoto.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
