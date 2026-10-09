# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Raccoglie un record compatto di proprietà uno ID.

## Sintassi esatta

```text
UO.GetMobile(ID:Any) -> Any
```

## Parametri

- `ID` — Serial/ID di un oggetto specifico: Integer, stringa decimale/hex o alias stabilito self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Restituisce

Array dai campi 9: [0] Integer serial, [1] Nome String, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direzione 0..7. Per lo sconosciuto ID, l'array ha anche campi 9: lo ID passato viene salvato, il nome è vuoto, le proprietà numeriche non disponibili sono uguali a 0. Questo non è uno Pascal record TMobile completo.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- Avere nove campi non conferma l'esistenza del personaggio; utilizzare Exists. Il comando in sé non verifica che ID appartenga a Mobile. Potrebbero essere restituiti il ​​nome/le coordinate dell'elemento e le proprietà di zero caratteri.
- HP/MaxHP di un altro carattere dipendono dalla scala inviata dal server. Z: altezza, non uno strato di attrezzatura.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Raccoglie un record compatto di proprietà uno ID. In questa fase vengono chiamati `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir`. Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server. Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire. Avere nove campi non conferma l'esistenza del personaggio; utilizzare Exists. Il team stesso non controlla che ID appartenga a Mobile. Potrebbero essere restituiti il ​​nome/le coordinate dell'elemento e le proprietà di zero caratteri. HP/MaxHP di un altro carattere dipendono dalla scala inviata dal server. Z: altezza, non uno strato di attrezzatura.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

#### 3. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 4. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 5. GetZ

Il metodo `GetZ` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

#### 6. GetHP

Il metodo `GetHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetHP`.

#### 7. GetMaxHP

Il metodo `GetMaxHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMaxHP`.

#### 8. GetNotoriety

Il metodo `GetNotoriety` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetNotoriety`.

#### 9. GetDir

Il metodo `GetDir` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDir`.

Risultato del comando esterno: Array dai campi 9: [0] Integer serial, [1] String nome, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direzione 0..7. Per lo sconosciuto ID, l'array ha anche campi 9: lo ID passato viene salvato, il nome è vuoto, le proprietà numeriche non disponibili sono uguali a 0. Questo non è uno Pascal record TMobile completo.


## Esempi

### Leggi il nome e la salute del tuo personaggio

```vb
# Leggi il nome e la salute del tuo personaggio
#
# Raccoglie un record compatto di proprietà uno ID.
#
# Array dai campi 9: [0] Integer serial, [1] Nome String, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direzione
# 0..7. Per lo sconosciuto ID, l'array ha anche campi 9: lo ID passato viene salvato, il nome è
# vuoto, le proprietà numeriche non disponibili sono uguali a 0. Questo non è uno Pascal record
# TMobile completo.

SUB Main()
    # ID=self. [1] è il nome, [5]/[6] è lo HP attuale e massimo, non Mana.
    # L'array ha nove campi fissi. Nome vuoto e 0/0 sono possibili prima di entrare nel mondo.

    # ID=self. [1] è il nome, [5]/[6] è lo HP attuale e massimo, non Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ID=self. [1] è il nome, [5]/[6] è lo HP attuale e massimo, non Mana.
- L'array ha nove campi fissi. Nome vuoto e 0/0 sono possibili prima di entrare nel mondo.

### Leggi le coordinate del personaggio selezionato

```vb
# Leggi le coordinate del personaggio selezionato
#
# Raccoglie un record compatto di proprietà uno ID.
#
# Array dai campi 9: [0] Integer serial, [1] Nome String, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direzione
# 0..7. Per lo sconosciuto ID, l'array ha anche campi 9: lo ID passato viene salvato, il nome è
# vuoto, le proprietà numeriche non disponibili sono uguali a 0. Questo non è uno Pascal record
# TMobile completo.

SUB Main()
    # lasttarget dovrebbe puntare a un carattere. [2]/[3]/[4] - X/Y/Z del mondo.
    # Innanzitutto viene verificata la presenza dell'oggetto. Se target è un oggetto nella borsa, le
    # coordinate si riferiscono al suo gump.

    # lasttarget dovrebbe puntare a un carattere. [2]/[3]/[4] - X/Y/Z del mondo.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget dovrebbe puntare a un carattere. [2]/[3]/[4] - X/Y/Z del mondo.
- Innanzitutto viene verificata la presenza dell'oggetto. Se target è un oggetto nella borsa, le coordinate si riferiscono al suo gump.

### Controlla lo stato dello Mobile selezionato

```vb
# Controlla lo stato dello Mobile selezionato
#
# Raccoglie un record compatto di proprietà uno ID.
#
# Array dai campi 9: [0] Integer serial, [1] Nome String, [2] Integer X, [3] Integer Y, [4]
# Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer direzione
# 0..7. Per lo sconosciuto ID, l'array ha anche campi 9: lo ID passato viene salvato, il nome è
# vuoto, le proprietà numeriche non disponibili sono uguali a 0. Questo non è uno Pascal record
# TMobile completo.

SUB Main()
    # [7] è il valore di notoriety, [8] è la direzione di 0..7. Nessun campo è type.
    # Il comando legge i dati conosciuti, non dirige il personaggio né cambia la modalità di
    # combattimento.

    # [7] è il valore di notoriety, [8] è la direzione di 0..7. Nessun campo è type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- [7] è il valore di notoriety, [8] è la direzione di 0..7. Nessun campo è type.
- Il comando legge i dati conosciuti, non dirige il personaggio né cambia la modalità di combattimento.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
