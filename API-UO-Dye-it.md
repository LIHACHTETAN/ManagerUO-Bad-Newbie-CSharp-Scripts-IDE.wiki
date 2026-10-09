# UO.Dye

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Utilizza l'oggetto colorante trasferito; con il secondo argomento preimposta l'oggetto wait-target.

## Sintassi esatta

```text
UO.Dye(dyeObject:Any) -> Unit
UO.Dye(dyeObject:Any, target:Any) -> Unit
```

## Parametri

- `dyeObject` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.
- `target` — Oggetto opzionale/serial del prossimo target. Senza il secondo argomento non viene fissato un nuovo obiettivo.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- La forma a due argomenti chiama prima WaitTargetObject(target), poi UseObject(dyeObject). La forma con un argomento utilizza solo l'oggetto. Questo sta inviando azioni; colore, colorazione giusta e totale sono determinati dal server.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Utilizza l'oggetto colorante trasferito; con il secondo argomento preimposta l'oggetto wait-target. In questa fase vengono chiamati `WaitTargetObject`, `UseObject`, `GetLastObject`. La forma a due argomenti chiama prima WaitTargetObject(target), poi UseObject(dyeObject). La forma con un argomento utilizza solo l'oggetto. Questo sta inviando azioni; colore, colorazione giusta e totale sono determinati dal server.

```csharp
case "dye":
                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));
                    bridge.UseObject(Arg(0, bridge.GetLastObject()));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `QueueTarget`.

```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 3. WaitTargetObject

Il metodo `WaitTargetObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `QueueTarget`.

```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 4. UseObject

Il metodo `UseObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void UseObject(int id) => Invoke(() => GameActions.DoubleClick(_world, (uint)id));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

#### 5. GetLastObject

Il metodo `GetLastObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastObject`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Usa un oggetto da colorare

```vb
# Usa un oggetto da colorare
#
# Utilizza l'oggetto colorante trasferito; con il secondo argomento preimposta l'oggetto
# wait-target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Una chiamata con un argomento non specifica una destinazione.

    # Una chiamata con un argomento non specifica una destinazione.
    VAR dye = UO.LastObject()
    IF UO.Exists(dye) THEN
        UO.Dye(dye)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una chiamata con un argomento non specifica una destinazione.

### Colora il bersaglio selezionato

```vb
# Colora il bersaglio selezionato
#
# Utilizza l'oggetto colorante trasferito; con il secondo argomento preimposta l'oggetto
# wait-target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Target viene posizionato prima del doppio clic su dye.

    # Target viene posizionato prima del doppio clic su dye.
    VAR dye = UO.LastObject()
    VAR target = UO.LastTarget()
    IF UO.Exists(dye) AND UO.Exists(target) THEN
        UO.Dye(dye,target)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Target viene posizionato prima del doppio clic su dye.

### Nomi salvati

```vb
# Nomi salvati
#
# Utilizza l'oggetto colorante trasferito; con il secondo argomento preimposta l'oggetto
# wait-target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # L'esempio utilizza i nomi dye e cloth salvati in precedenza.

    # L'esempio utilizza i nomi dye e cloth salvati in precedenza.
    IF UO.Exists('dye') AND UO.Exists('cloth') THEN
        UO.Dye('dye','cloth')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'esempio utilizza i nomi dye e cloth salvati in precedenza.

---

[ru](API-UO-Dye) · [en](API-UO-Dye-en) · [uk](API-UO-Dye-uk) · [de](API-UO-Dye-de) · [fr](API-UO-Dye-fr) · [it](API-UO-Dye-it) · [es](API-UO-Dye-es) · [zh-tw](API-UO-Dye-zh-tw) · [ja](API-UO-Dye-ja) · [ko](API-UO-Dye-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
