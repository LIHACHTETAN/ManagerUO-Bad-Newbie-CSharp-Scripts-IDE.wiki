# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Memorizza il nome dell'oggetto senza una query interattiva target.

## Sintassi esatta

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Parametri

- `name` — Il nome del record è runtime Objects, che si converte in String.
- `object` — serial/collegamento opzionale. Senza di esso, GetLastObject viene salvato.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- State.Objects.Set sostituisce la voce del nome. La forma con un argomento utilizza l'ultimo oggetto utilizzato anziché LastTarget. La presenza di un oggetto nel mondo non viene verificata separatamente da questo ramo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Memorizza il nome dell'oggetto senza una query interattiva target. In questa fase vengono chiamati `GetLastObject`. Lo stato di `Objects` viene letto o modificato. State.Objects.Set sostituisce la voce del nome. La forma con un argomento utilizza l'ultimo oggetto utilizzato anziché LastTarget. La presenza di un oggetto nel mondo non viene verificata separatamente da questo ramo.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

Il metodo `GetLastObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastObject`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Salva l'ultimo oggetto

```vb
# Salva l'ultimo oggetto
#
# Memorizza il nome dell'oggetto senza una query interattiva target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il nome è dato all'attuale LastObject.

    # Il nome è dato all'attuale LastObject.
    UO.EasyObject('last-used')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome è dato all'attuale LastObject.

### Salva te stesso

```vb
# Salva te stesso
#
# Memorizza il nome dell'oggetto senza una query interattiva target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La forma a due argomenti preserva lo serial passato.

    # La forma a due argomenti preserva lo serial passato.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma a due argomenti preserva lo serial passato.

### Elimina la voce temporanea

```vb
# Elimina la voce temporanea
#
# Memorizza il nome dell'oggetto senza una query interattiva target.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Forget cancella solo l'associazione del nome salvata.

    # Forget cancella solo l'associazione del nome salvata.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Forget cancella solo l'associazione del nome salvata.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
