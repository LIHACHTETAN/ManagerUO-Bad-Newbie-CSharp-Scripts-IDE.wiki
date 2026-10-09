# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un oggetto tramite il cursore.

## Sintassi esatta

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Parametri

- `name` — nome non vuoto con il quale l'oggetto sarà disponibile in runtime.
- `objectRawId` — serial o un nome di oggetto già salvato. L'overload con un argomento non accetta questo parametro, ma richiede invece la selezione di un oggetto.

## Restituisce

`Unit`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non restituisce serial.

## Comportamento

- Dati due argomenti, runtime risolve `objectRawId` e memorizza serial sotto `name`. Con un argomento, il client richiede la selezione di un oggetto: viene selezionato l'elemento o mobile, ma non la cella della mappa. Prima della selezione viene cancellata la precedente associazione con lo stesso nome; cancellando/perdendo il cursore non lo si ripristina.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. AddObject

Salva un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un oggetto tramite il cursore. Dati due argomenti, runtime risolve `objectRawId` e memorizza serial sotto `name`. Con un argomento, il client richiede la selezione di un oggetto: viene selezionato l'elemento o mobile, ma non la cella della mappa. Prima della selezione viene cancellata la precedente associazione con lo stesso nome; cancellando/perdendo il cursore non lo si ripristina.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AddObject`.

#### 2. AddObject

Il metodo `AddObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Set`.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AddObject`.

#### 3. AddObject

Il metodo `AddObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `AddObject`.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AddObject`.

#### 4. AddObject

Il metodo `AddObject` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `Objects` viene letto o modificato.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddObject`.

Risultato del comando esterno: `Unit`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non restituisce serial.


## Esempi

### Salva serial di un oggetto conosciuto con un nome conveniente.

```vb
# Salva serial di un oggetto conosciuto con un nome conveniente.
#
# Salva un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma
# a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un
# oggetto tramite il cursore.
#
# `Unit`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non
# restituisce serial.

SUB Main()
    # Salva serial di un oggetto conosciuto con un nome conveniente.

    # Salva serial di un oggetto conosciuto con un nome conveniente.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva serial di un oggetto conosciuto con un nome conveniente.

### Richiedere la selezione di un articolo oppure mobile con il cursore e denominarlo target.

```vb
# Richiedere la selezione di un articolo oppure mobile con il cursore e denominarlo target.
#
# Salva un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma
# a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un
# oggetto tramite il cursore.
#
# `Unit`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non
# restituisce serial.

SUB Main()
    # Richiedere la selezione di un articolo oppure mobile con il cursore e denominarlo target.

    # Richiedere la selezione di un articolo oppure mobile con il cursore e denominarlo target.
    UO.AddObject('target')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiedere la selezione di un articolo oppure mobile con il cursore e denominarlo target.

### Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.

```vb
# Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.
#
# Salva un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma
# a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un
# oggetto tramite il cursore.
#
# `Unit`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non
# restituisce serial.

SUB Main()
    # Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.

    # Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
