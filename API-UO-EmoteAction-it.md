# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia il nome della stringa dell'azione/animazione del personaggio a GameActions.EmoteAction.

## Sintassi esatta

```text
UO.EmoteAction(action:Any) -> Unit
```

## Parametri

- `action` — Nome dell'azione, ad esempio bow o salute; convertito in String. Il riconoscimento dell'azione viene eseguito da GameActions.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Questa è un'azione di carattere, non stampare una frase su una rivista. Il comando non restituisce una conferma del server e non attende l'animazione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Invia il nome della stringa dell'azione/animazione del personaggio a GameActions.EmoteAction. In questa fase vengono chiamati `EmoteAction`. Questa è un'azione di carattere, non stampare una frase su una rivista. Il comando non restituisce una conferma del server e non attende l'animazione.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

Il metodo `EmoteAction` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `EmoteAction`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Arco

```vb
# Arco
#
# Invia il nome della stringa dell'azione/animazione del personaggio a GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Viene passato il nome dell'azione bow.

    # Viene passato il nome dell'azione bow.
    UO.EmoteAction('bow')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene passato il nome dell'azione bow.

### Saluti

```vb
# Saluti
#
# Invia il nome della stringa dell'azione/animazione del personaggio a GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Viene passato il nome dell'azione salute.

    # Viene passato il nome dell'azione salute.
    UO.EmoteAction('salute')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene passato il nome dell'azione salute.

### Nome da variabile

```vb
# Nome da variabile
#
# Invia il nome della stringa dell'azione/animazione del personaggio a GameActions.EmoteAction.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La stringa action viene passata senza assegnare un oggetto destinazione.

    # La stringa action viene passata senza assegnare un oggetto destinazione.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa action viene passata senza assegnare un oggetto destinazione.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
