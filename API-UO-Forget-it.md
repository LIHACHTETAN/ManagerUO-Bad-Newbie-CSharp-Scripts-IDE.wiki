# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Senza messaggio, cancella il nome memorizzato da runtime Objects.

## Sintassi esatta

```text
UO.Forget(name:Any) -> Unit
```

## Parametri

- `name` — Il nome del record che viene convertito in String.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Il thread chiama state.Objects.Remove. A differenza di DeleteObject, questo modulo non stampa una conferma né segnala un nome mancante. L'oggetto del mondo di gioco non viene eliminato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Senza messaggio, cancella il nome memorizzato da runtime Objects. Lo stato di `Objects` viene letto o modificato. Il thread chiama state.Objects.Remove. A differenza di DeleteObject, questo modulo non stampa una conferma né segnala un nome mancante. L'oggetto del mondo di gioco non viene eliminato.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Rimuovi nome temporaneo

```vb
# Rimuovi nome temporaneo
#
# Senza messaggio, cancella il nome memorizzato da runtime Objects.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Viene rimossa solo l'associazione del nome con serial.

    # Viene rimossa solo l'associazione del nome con serial.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene rimossa solo l'associazione del nome con serial.

### Nome mancante

```vb
# Nome mancante
#
# Senza messaggio, cancella il nome memorizzato da runtime Objects.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # È consentito un nome mancante senza messaggio.

    # È consentito un nome mancante senza messaggio.
    UO.Forget('missing-example-name')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- È consentito un nome mancante senza messaggio.

### Nome da variabile

```vb
# Nome da variabile
#
# Senza messaggio, cancella il nome memorizzato da runtime Objects.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione riguarda esattamente la riga name.

    # La cancellazione riguarda esattamente la riga name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione riguarda esattamente la riga name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
