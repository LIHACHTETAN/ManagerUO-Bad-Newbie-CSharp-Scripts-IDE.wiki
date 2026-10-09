# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Registra uno menu hook permanente: quando appare un menu del server con una firma adatta, il client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo sincrono.

## Sintassi esatta

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## Parametri

- `prompt` — sottostringa del titolo del menu del server.
- `choice` — sottostringa della firma della voce di menu.

## Restituisce

`Unit`. La chiamata registra solo hook e non segnala se il menu è stato trovato o se l'elemento è stato selezionato con successo.

## Comportamento

- Ad ogni aggiornamento del client, hook cerca un menu del server non ancora chiuso, il cui titolo contenga `prompt`. Se viene trovato un elemento la cui firma contiene `choice`, il client lo seleziona. Hook rimane registrato dopo la selezione, quindi funzionerà nei successivi menu di corrispondenza. È possibile rimuovere hooks tramite `UO.CancelMenu()`.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Registra uno menu hook permanente: quando appare un menu del server con una firma adatta, il client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo sincrono. In questa fase vengono chiamati `AddMenuHook`. Ogni volta che il client viene aggiornato, hook cerca un menu del server non ancora chiuso, il cui titolo contenga `prompt`. Se viene trovato un elemento la cui firma contiene `choice`, il client lo seleziona. Hook rimane registrato dopo la selezione, quindi funzionerà nei successivi menu idonei. È possibile rimuovere hooks tramite `UO.CancelMenu()`.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Il metodo `AddMenuHook` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `AddMenuHook`.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddMenuHook`.

Risultato del comando esterno: `Unit`. La chiamata registra solo hook e non segnala se il menu è stato trovato o se l'elemento è stato selezionato con successo.


## Esempi

### Attendi un menu con il titolo "Choose material" e seleziona la voce con il testo "Copper".

```vb
# Attendi un menu con il titolo "Choose material" e seleziona la voce con il testo "Copper".
#
# Registra uno menu hook permanente: quando appare un menu del server con una firma adatta, il
# client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo
# sincrono.
#
# `Unit`. La chiamata registra solo hook e non segnala se il menu è stato trovato o se
# l'elemento è stato selezionato con successo.

SUB Main()
    # Attendi un menu con il titolo "Choose material" e seleziona la voce con il testo "Copper".

    # Attendi un menu con il titolo "Choose material" e seleziona la voce con il testo "Copper".
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Attendi un menu con il titolo "Choose material" e seleziona la voce con il testo "Copper".

### Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; hook si applica anche ai menu abbinati successivi.

```vb
# Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; hook si
# applica anche ai menu abbinati successivi.
#
# Registra uno menu hook permanente: quando appare un menu del server con una firma adatta, il
# client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo
# sincrono.
#
# `Unit`. La chiamata registra solo hook e non segnala se il menu è stato trovato o se
# l'elemento è stato selezionato con successo.

SUB Main()
    # Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; hook si
    # applica anche ai menu abbinati successivi.

    # Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; hook si applica anche ai menu abbinati successivi.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le sottostringhe vengono confrontate senza distinzione tra maiuscole e minuscole; hook si applica anche ai menu abbinati successivi.

### Registra hook per la durata di questa attività, quindi elimina tutti gli hooks di questo client.

```vb
# Registra hook per la durata di questa attività, quindi elimina tutti gli hooks di questo
# client.
#
# Registra uno menu hook permanente: quando appare un menu del server con una firma adatta, il
# client seleziona la voce appropriata. La chiamata non apre il menu e non lo attende in modo
# sincrono.
#
# `Unit`. La chiamata registra solo hook e non segnala se il menu è stato trovato o se
# l'elemento è stato selezionato con successo.

SUB Main()
    # Registra hook per la durata di questa attività, quindi elimina tutti gli hooks di questo
    # client.
    # È possibile eseguire altre azioni di script prima che venga visualizzato il menu.

    # Registra hook per la durata di questa attività, quindi elimina tutti gli hooks di questo client.
    UO.AutoMenu('Choose material', 'Iron')
    # È possibile eseguire altre azioni di script prima che venga visualizzato il menu.
    UO.CancelMenu()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Registra hook per la durata di questa attività, quindi elimina tutti gli hooks di questo client.
- È possibile eseguire altre azioni di script prima che venga visualizzato il menu.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
