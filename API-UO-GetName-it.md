# UO.GetName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome di un oggetto o di un personaggio noto al client.

## Sintassi esatta

```text
UO.GetName() -> String
UO.GetName(ObjID:Any) -> Any
UO.GetName(id:Integer) -> String
UO.GetName(id:String) -> String
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.
- `ObjID` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.

## Restituisce

String è il nome dell'oggetto. Un oggetto sconosciuto o un nome non ancora ottenuto risultano nella stringa vuota "". Questo non è serial, non type o un elenco completo delle proprietà di tooltip.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetName

Legge il nome di un oggetto o di un personaggio noto al client. In questa fase vengono chiamati `GetName`, `GetGraphics`, `GetColor`, `GetLayer`, `ContainerOf`. Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server. Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di una particolare azione.

```csharp
return GetName("self");

            return "UNKNOWN";
        }

        public string GetName() => GetName("self");
        public string GetName(string id) => GetName(GetObject(id));
        public string GetName(int id) => bridge.GetName(id);

        public string GetGraphics() => GetGraphics(bridge.Self);
        public string GetGraphics(string id) => GetGraphics(GetObject(id));
        public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";

        public string GetColor() => GetColor(new InjectionValue(bridge.Self));
        public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
        public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
        public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));

        public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetName`.

#### 2. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetName() => GetName("self");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetName`.

#### 3. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetName(string id) => GetName(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetName`.

#### 4. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetName`.

```csharp
public string GetName(int id) => bridge.GetName(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetName`.

#### 5. ExecuteClientApiCompatibility

Il metodo `ExecuteClientApiCompatibility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetName`.

```csharp
case "getname":
                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 6. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

#### 7. GetGraphics

Il metodo `GetGraphics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGraphics`.

#### 8. GetColor

Il metodo `GetColor` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetColor`.

#### 9. GetLayer

Il metodo `GetLayer` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLayer`.

#### 10. ContainerOf

Il metodo `ContainerOf` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ContainerOf`.

Risultato del comando esterno: String - nome oggetto. Un oggetto sconosciuto o un nome non ancora ottenuto risultano nella stringa vuota "". Questo non è serial, non type o un elenco completo delle proprietà di tooltip.


## Esempi

### Stampa il nome del personaggio

```vb
# Stampa il nome del personaggio
#
# Legge il nome di un oggetto o di un personaggio noto al client.
#
# String è il nome dell'oggetto. Un oggetto sconosciuto o un nome non ancora ottenuto risultano
# nella stringa vuota "". Questo non è serial, non type o un elenco completo delle proprietà di
# tooltip.

SUB Main()
    # Senza argomenti, viene utilizzato self.
    # Il risultato è il testo del nome, può essere visualizzato direttamente.

    # Senza argomenti, viene utilizzato self.
    VAR name = UO.GetName()
    UO.Print(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza argomenti, viene utilizzato self.
- Il risultato è il testo del nome, può essere visualizzato direttamente.

### Elabora il nome di destinazione sconosciuto

```vb
# Elabora il nome di destinazione sconosciuto
#
# Legge il nome di un oggetto o di un personaggio noto al client.
#
# String è il nome dell'oggetto. Un oggetto sconosciuto o un nome non ancora ottenuto risultano
# nella stringa vuota "". Questo non è serial, non type o un elenco completo delle proprietà di
# tooltip.

SUB Main()
    # lasttarget: alias dell'oggetto. GetName non apre un nuovo target.
    # Un nome vuoto non dimostra l'assenza di un oggetto: in primo luogo, le informazioni su serial
    # potrebbero essere arrivate senza nome.

    # lasttarget: alias dell'oggetto. GetName non apre un nuovo target.
    VAR name = UO.GetName('lasttarget')
    IF name = '' THEN
        UO.Print('Name is not available')
    ELSE
        UO.Print('Target: ' + name)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget: alias dell'oggetto. GetName non apre un nuovo target.
- Un nome vuoto non dimostra l'assenza di un oggetto: in primo luogo, le informazioni su serial potrebbero essere arrivate senza nome.

### Confronta i nomi senza distinzione tra maiuscole e minuscole

```vb
# Confronta i nomi senza distinzione tra maiuscole e minuscole
#
# Legge il nome di un oggetto o di un personaggio noto al client.
#
# String è il nome dell'oggetto. Un oggetto sconosciuto o un nome non ancora ottenuto risultano
# nella stringa vuota "". Questo non è serial, non type o un elenco completo delle proprietà di
# tooltip.

SUB Main()
    # LCASE converte la stringa in minuscolo per il confronto.
    # Il nome viene impostato dal server e può essere localizzato. Per selezionare per tipo grafico,
    # utilizzare FindType/GetGraphic.

    # LCASE converte la stringa in minuscolo per il confronto.
    VAR name = UO.GetName('lastobject')
    IF LCASE(name) = 'gold' THEN
        UO.Print('Known name matches')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- LCASE converte la stringa in minuscolo per il confronto.
- Il nome viene impostato dal server e può essere localizzato. Per selezionare per tipo grafico, utilizzare FindType/GetGraphic.

---

[ru](API-UO-GetName) · [en](API-UO-GetName-en) · [uk](API-UO-GetName-uk) · [de](API-UO-GetName-de) · [fr](API-UO-GetName-fr) · [it](API-UO-GetName-it) · [es](API-UO-GetName-es) · [zh-tw](API-UO-GetName-zh-tw) · [ja](API-UO-GetName-ja) · [ko](API-UO-GetName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
