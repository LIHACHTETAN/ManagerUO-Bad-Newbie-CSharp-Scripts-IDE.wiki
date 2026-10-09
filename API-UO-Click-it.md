# UO.Click

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia un singolo clic su un oggetto tramite GameActions.SingleClick.

## Sintassi esatta

```text
UO.Click(name:Any) -> Unit
```

## Parametri

- `name` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Click risolve il collegamento tramite ObjectChecked. ClickOnObject utilizza prima Arg per serial e chiama Click(int). Questa è una richiesta per la firma/informazioni dell'oggetto, non DoubleClick o l'utilizzo dell'oggetto. La risposta del server arriva in modo asincrono.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Click

Invia un singolo clic su un oggetto tramite GameActions.SingleClick. Click risolve il collegamento tramite ObjectChecked. ClickOnObject utilizza prima Arg per serial e chiama Click(int). Questa è una richiesta per la firma/informazioni dell'oggetto, non DoubleClick o l'utilizzo dell'oggetto. La risposta del server arriva in modo asincrono.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Click`.

#### 2. Click

Il metodo `Click` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Click`.

```csharp
public void Click(int id) => bridge.Click(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Click`.

#### 3. Click

Il metodo `Click` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Click`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Fare clic sul personaggio

```vb
# Fare clic sul personaggio
#
# Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un singolo clic viene inviato a self.

    # Un singolo clic viene inviato a self.
    UO.Click('self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un singolo clic viene inviato a self.

### Fare clic sull'ultimo bersaglio

```vb
# Fare clic sull'ultimo bersaglio
#
# Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Prima dell'invio viene verificata l'esistenza locale della destinazione.

    # Prima dell'invio viene verificata l'esistenza locale della destinazione.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.Click(target)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima dell'invio viene verificata l'esistenza locale della destinazione.

### Clicca sullo zaino

```vb
# Clicca sullo zaino
#
# Invia un singolo clic su un oggetto tramite GameActions.SingleClick.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un singolo clic su uno zaino non lo apre come farebbe doppio clic su di esso.

    # Un singolo clic su uno zaino non lo apre come farebbe doppio clic su di esso.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.Click(bag)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un singolo clic su uno zaino non lo apre come farebbe doppio clic su di esso.

---

[ru](API-UO-Click) · [en](API-UO-Click-en) · [uk](API-UO-Click-uk) · [de](API-UO-Click-de) · [fr](API-UO-Click-fr) · [it](API-UO-Click-it) · [es](API-UO-Click-es) · [zh-tw](API-UO-Click-zh-tw) · [ja](API-UO-Click-ja) · [ko](API-UO-Click-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
