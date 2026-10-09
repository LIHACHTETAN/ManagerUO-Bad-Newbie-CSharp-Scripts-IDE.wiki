# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Posiziona il personaggio come wait-target e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.

## Sintassi esatta

```text
UO.BandageSelf() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

`Unit`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del bendaggio.

## Comportamento

- Runtime imposta il bersaglio su `Self`, quindi cerca nello zaino l'oggetto di tipo `0x0E21` più simile a qualsiasi hue e lo utilizza. Se la benda non viene trovata, la ricerca segnala l'accaduto al log di sistema; il risultato della ricerca non viene restituito allo script chiamante. La possibilità e il risultato del trattamento dipendono dallo stato del server del personaggio.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BandageSelf

Posiziona il personaggio come wait-target e usa una benda di tipo `0x0E21` selezionata dallo zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server. Runtime imposta il bersaglio su `Self`, quindi cerca nello zaino l'oggetto di tipo `0x0E21` più simile a qualsiasi hue e lo utilizza. Se la benda non viene trovata, la ricerca segnala l'accaduto al log di sistema; il risultato della ricerca non viene restituito allo script chiamante. La possibilità e il risultato del trattamento dipendono dallo stato del server del personaggio.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `BandageSelf`.

Risultato del comando esterno: `Unit`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del bendaggio.


## Esempi

### Usa la benda trovata nello zaino su te stesso una volta.

```vb
# Usa la benda trovata nello zaino su te stesso una volta.
#
# Posiziona il personaggio come wait-target e usa una benda di tipo `0x0E21` selezionata dallo
# zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.
#
# `Unit`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del
# bendaggio.

SUB Main()
    # Usa la benda trovata nello zaino su te stesso una volta.

    # Usa la benda trovata nello zaino su te stesso una volta.
    UO.BandageSelf()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Usa la benda trovata nello zaino su te stesso una volta.

### Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del trattamento.

```vb
# Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del
# trattamento.
#
# Posiziona il personaggio come wait-target e usa una benda di tipo `0x0E21` selezionata dallo
# zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.
#
# `Unit`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del
# bendaggio.

SUB Main()
    # Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del
    # trattamento.

    # Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del trattamento.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima controlla la connessione, quindi invia l'azione; la chiamata non attende la fine del trattamento.

### La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.

```vb
# La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.
#
# Posiziona il personaggio come wait-target e usa una benda di tipo `0x0E21` selezionata dallo
# zaino. L'operazione viene inviata dal client ed eseguita in modo asincrono dal server.
#
# `Unit`. Il metodo non restituisce lo stato del trattamento e non attende il completamento del
# bendaggio.

SUB ApplyBandage()
    # La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.
    UO.BandageSelf()
END SUB

SUB Main()
    # La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.

    ApplyBandage()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La procedura riporta solo l'utilizzo della benda e non riporta il successo del trattamento.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
