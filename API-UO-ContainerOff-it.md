# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Reimposta il contenitore di ricezione designato runtime.

## Sintassi esatta

```text
UO.ContainerOff() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Chiama UnsetReceivingContainer e scrive State.ReceivingContainer=0. Le seguenti operazioni Grab senza un'assegnazione esplicita utilizzano lo zaino, se disponibile. Gli elementi non si spostano e la finestra del contenitore non si chiude.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. UnsetReceivingContainer

Reimposta il contenitore di ricezione designato runtime. In questa fase vengono chiamati `UnsetReceivingContainer`. Chiama UnsetReceivingContainer e scrive State.ReceivingContainer=0. Le seguenti operazioni Grab senza assegnazione esplicita utilizzano lo zaino, se disponibile. Gli elementi non si spostano e la finestra del contenitore non si chiude.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

Il metodo `UnsetReceivingContainer` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `ReceivingContainer` viene letto o modificato.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnsetReceivingContainer`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Reimposta l'assegnazione

```vb
# Reimposta l'assegnazione
#
# Reimposta il contenitore di ricezione designato runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Lo stato ReceivingContainer diventa 0.

    # Lo stato ReceivingContainer diventa 0.
    UO.ContainerOff()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo stato ReceivingContainer diventa 0.

### Reimposta dopo l'assegnazione

```vb
# Reimposta dopo l'assegnazione
#
# Reimposta il contenitore di ricezione designato runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # L'incarico è stato cancellato; l'azione non sposta il contenuto.

    # L'incarico è stato cancellato; l'azione non sposta il contenuto.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'incarico è stato cancellato; l'azione non sposta il contenuto.

### Ripristina

```vb
# Ripristina
#
# Reimposta il contenitore di ricezione designato runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Lo stato nullo consente il ripristino ripetuto.

    # Lo stato nullo consente il ripristino ripetuto.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo stato nullo consente il ripristino ripetuto.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
