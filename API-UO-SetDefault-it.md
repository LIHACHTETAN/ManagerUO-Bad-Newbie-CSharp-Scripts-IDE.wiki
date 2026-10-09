# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva il nome alias serial nello stato runtime.

## Sintassi esatta

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Parametri

- `name` — Il nome alias come testo, maiuscole e minuscole viene elaborato dal dizionario Objects.
- `object` — Serial/alias tramite Arg/GetObject. Nome e serial vanno in quest'ordine.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama state.Objects.Set(Text(0),Arg(1)). Non esiste una scelta interattiva; l'esistenza di serial non è verificata.
- Si tratta della registrazione del nome dell'oggetto, non del ripristino del profilo o della modifica di tutte le impostazioni su defaults. Alle chiamate successive, alias viene riattivato.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Salva il nome alias serial nello stato runtime.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Si tratta della registrazione del nome dell'oggetto, non del ripristino del profilo o della modifica di tutte le impostazioni su defaults. Alle chiamate successive, alias viene riattivato.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Salva il nome alias serial nello stato runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salva il nome alias serial nello stato runtime.

    # Salva il nome alias serial nello stato runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva il nome alias serial nello stato runtime.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Salva il nome alias serial nello stato runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama state.Objects.Set(Text(0),Arg(1)). Selezione interattiva
    # no; l'esistenza di serial non viene verificata.

    # ExecuteLegacyManualAlias chiama state.Objects.Set(Text(0),Arg(1)). Non esiste una scelta interattiva; l'esistenza di serial non è verificata.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama state.Objects.Set(Text(0),Arg(1)). Non esiste una scelta interattiva; l'esistenza di serial non è verificata.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Salva il nome alias serial nello stato runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Si tratta della registrazione del nome dell'oggetto, non del ripristino del profilo o della modifica di tutte le impostazioni su defaults. Quando
    # le chiamate successive a alias vengono nuovamente abilitate.

    # Si tratta della registrazione del nome dell'oggetto, non del ripristino del profilo o della modifica di tutte le impostazioni su defaults. Alle chiamate successive, alias viene riattivato.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Si tratta della registrazione del nome dell'oggetto, non del ripristino del profilo o della modifica di tutte le impostazioni su defaults. Alle chiamate successive, alias viene riattivato.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
