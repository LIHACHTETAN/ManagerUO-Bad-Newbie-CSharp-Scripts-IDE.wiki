# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza di ID nei record static dell'utente.

## Sintassi esatta

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Parametri

- `id` — Integer ID AddUserStatic; non graphic/type e non serial.

## Restituisce

Integer Boolean: 1 - la chiave è in state.UserStatics, 0 - mancante.

## Comportamento

- Nel dizionario runtime è selezionato solo ContainsKey. La visibilità di un oggetto sulla mappa, la creazione riuscita di un oggetto bridge e il mondo del server non vengono controllati.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UserStaticExists

Verifica la presenza di ID nei record static dell'utente.

Integer Boolean: 1 - la chiave è in state.UserStatics, 0 - mancante.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UserStaticExists`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Verifica la presenza di ID nei record static dell'utente.
#
# Integer Boolean: 1 - la chiave è in state.UserStatics, 0 - mancante.

Sub Main()
    # Verifica la presenza di ID nei record static dell'utente.

    # Verifica la presenza di ID nei record static dell'utente.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Verifica la presenza di ID nei record static dell'utente.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Verifica la presenza di ID nei record static dell'utente.
#
# Integer Boolean: 1 - la chiave è in state.UserStatics, 0 - mancante.

Sub Main()
    # Nel dizionario runtime è selezionato solo ContainsKey. Visibilità dell'oggetto sulla mappa, avvenuta con successo
    # La creazione di oggetti bridge e il mondo del server non vengono controllati.

    # Nel dizionario runtime è selezionato solo ContainsKey. La visibilità di un oggetto sulla mappa, la creazione riuscita di un oggetto bridge e il mondo del server non vengono controllati.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nel dizionario runtime è selezionato solo ContainsKey. La visibilità di un oggetto sulla mappa, la creazione riuscita di un oggetto bridge e il mondo del server non vengono controllati.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Verifica la presenza di ID nei record static dell'utente.
#
# Integer Boolean: 1 - la chiave è in state.UserStatics, 0 - mancante.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
