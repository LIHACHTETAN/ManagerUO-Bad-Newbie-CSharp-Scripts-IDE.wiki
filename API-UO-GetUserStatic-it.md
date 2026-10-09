# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un record static dell'utente salvato.

## Sintassi esatta

```text
UO.GetUserStatic(id:Any) -> String
```

## Parametri

- `id` — Integer ID, ricevuto AddUserStatic; non lo graphic/type e non lo serial del mondo.

## Restituisce

String: record serializzato salvato; sconosciuto ID fornisce una stringa vuota.

## Comportamento

- state.UserStatics.TryGetValue restituisce la stringa senza analizzarla. Notazione geometrica - "graphic|x|y|z|hue|map"; le vecchie voci di testo potrebbero contenere testo diverso.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetUserStatic

Legge un record static dell'utente salvato.

String: record serializzato salvato; sconosciuto ID fornisce una stringa vuota.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetUserStatic`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge un record static dell'utente salvato.
#
# String: record serializzato salvato; sconosciuto ID fornisce una stringa vuota.

Sub Main()
    # Legge un record static dell'utente salvato.

    # Legge un record static dell'utente salvato.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge un record static dell'utente salvato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge un record static dell'utente salvato.
#
# String: record serializzato salvato; sconosciuto ID fornisce una stringa vuota.

Sub Main()
    # state.UserStatics.TryGetValue restituisce la stringa senza analizzarla. Notazione geometrica -
    # "graphic|x|y|z|hue|map"; le vecchie voci di testo potrebbero contenere testo diverso.

    # state.UserStatics.TryGetValue restituisce la stringa senza analizzarla. Notazione geometrica - "graphic|x|y|z|hue|map"; le vecchie voci di testo potrebbero contenere testo diverso.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- state.UserStatics.TryGetValue restituisce la stringa senza analizzarla. Notazione geometrica - "graphic|x|y|z|hue|map"; le vecchie voci di testo potrebbero contenere testo diverso.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge un record static dell'utente salvato.
#
# String: record serializzato salvato; sconosciuto ID fornisce una stringa vuota.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
