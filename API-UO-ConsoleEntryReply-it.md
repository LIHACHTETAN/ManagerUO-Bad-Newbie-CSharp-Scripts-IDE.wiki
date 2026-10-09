# UO.ConsoleEntryReply

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risponde con testo al server attivo prompt tramite MessageManager.SendServerPromptResponse.

## Sintassi esatta

```text
UO.ConsoleEntryReply(Text:Any) -> Unit
```

## Parametri

- `Text` — Il valore da convertire in una stringa. Una stringa vuota viene inviata come risposta vuota.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Entrambe le squadre vengono inviate a ReplyServerPrompt. Il tipo di pacchetto ASCII/Unicode viene selezionato in base allo stato salvato server prompt; Il nome del comando non impone una codifica separata. Se non c'è prompt attivo, il gestore non invia risposta.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Risponde con testo al server attivo prompt tramite MessageManager.SendServerPromptResponse. In questa fase vengono chiamati `ReplyServerPrompt`. Entrambe le squadre si dirigono verso ReplyServerPrompt. Il tipo di pacchetto ASCII/Unicode viene selezionato in base allo stato salvato server prompt; Il nome del comando non impone una codifica separata. Se non c'è prompt attivo, il manager non invia risposta.

```csharp
case "consoleentryreply":
                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ReplyServerPrompt

Il metodo `ReplyServerPrompt` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ReplyServerPrompt(string text) => Invoke(() => _world.MessageManager.SendServerPromptResponse(text ?? string.Empty));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ReplyServerPrompt`.

#### 3. SendServerPromptResponse

Il metodo `SendServerPromptResponse` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void SendServerPromptResponse(string text)
        {
            if (PromptData.Prompt == ConsolePrompt.ASCII)
            {
                NetClient.Socket.Send_ASCIIPromptResponse(_world, text, text.Length < 1);
            }
            else if (PromptData.Prompt == ConsolePrompt.Unicode)
            {
                NetClient.Socket.Send_UnicodePromptResponse(_world, text, Settings.GlobalSettings.Language, text.Length < 1);
            }

            PromptData = default;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/MessageManager.cs`; funzione `SendServerPromptResponse`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Rispondi a prompt

```vb
# Rispondi a prompt
#
# Risponde con testo al server attivo prompt tramite MessageManager.SendServerPromptResponse.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # L'invio si riferisce alla richiesta di input del server corrente.

    # L'invio si riferisce alla richiesta di input del server corrente.
    UO.ConsoleEntryReply('reply')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'invio si riferisce alla richiesta di input del server corrente.

### Risposta vuota

```vb
# Risposta vuota
#
# Risponde con testo al server attivo prompt tramite MessageManager.SendServerPromptResponse.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il testo vuoto viene inviato al manager come risposta vuota.

    # Il testo vuoto viene inviato al manager come risposta vuota.
    UO.ConsoleEntryReply('')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il testo vuoto viene inviato al manager come risposta vuota.

### Risposta da variabile

```vb
# Risposta da variabile
#
# Risponde con testo al server attivo prompt tramite MessageManager.SendServerPromptResponse.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il nome della variabile non influisce sul formato selezionato server prompt.

    # Il nome della variabile non influisce sul formato selezionato server prompt.
    VAR reply = 'New item name'
    UO.ConsoleEntryReply(reply)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome della variabile non influisce sul formato selezionato server prompt.

---

[ru](API-UO-ConsoleEntryReply) · [en](API-UO-ConsoleEntryReply-en) · [uk](API-UO-ConsoleEntryReply-uk) · [de](API-UO-ConsoleEntryReply-de) · [fr](API-UO-ConsoleEntryReply-fr) · [it](API-UO-ConsoleEntryReply-it) · [es](API-UO-ConsoleEntryReply-es) · [zh-tw](API-UO-ConsoleEntryReply-zh-tw) · [ja](API-UO-ConsoleEntryReply-ja) · [ko](API-UO-ConsoleEntryReply-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
