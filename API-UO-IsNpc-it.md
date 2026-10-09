# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se l'oggetto è mobile: NPC, un mostro o un personaggio giocante che include self.

## Sintassi esatta

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. Solo IsNpc ha anche una forma senza argomenti registrati: viene utilizzato self.

## Restituisce

Integer 1 - caricato, non eliminato mobile. Integer 0 è un oggetto sconosciuto a serial o un oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": anche il tuo personaggio e gli altri giocatori danno 1.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- IsNpc e IsNPC hanno lo stesso nome, senza distinzione tra maiuscole e minuscole. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. IsNpc

Controlla se l'oggetto è mobile: NPC, un mostro o un personaggio giocante che include self.

Moduli registrati:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsNpc`.

#### 2. IsNpc

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsNpc`.

#### 3. IsNpc

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

IsNpc e IsNPC hanno lo stesso nome, senza distinzione tra maiuscole e minuscole. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

Frammento testato C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsNpc`.

#### 4. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

IsNpc e IsNPC hanno lo stesso nome, senza distinzione tra maiuscole e minuscole. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

Frammento testato C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 5. IsNpc

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

IsNpc e IsNPC hanno lo stesso nome, senza distinzione tra maiuscole e minuscole. Questo risultato non può distinguere in modo affidabile il giocatore da NPC; le regole per questa distinzione dipendono dal server.

Frammento testato C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsNpc`.

Integer 1 - caricato, non eliminato mobile. Integer 0 è un oggetto sconosciuto a serial o un oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": anche il tuo personaggio e gli altri giocatori danno 1.


## Esempi

### Controlla il tuo carattere

```vb
# Controlla il tuo carattere
#
# Controlla se l'oggetto è mobile: NPC, un mostro o un personaggio giocante che include self.
#
# Integer 1 - caricato, non eliminato mobile. Integer 0 - oggetto sconosciuto a serial o
# oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": proprio personaggio
# e anche altri giocatori danno 1.

SUB Main()
    # Le parentesi vuote selezionano self. mobile è il carattere 1/0, non serial.
    # Questa squadra non esclude il suo carattere.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le parentesi vuote selezionano self. mobile è il carattere 1/0, non serial.
- Questa squadra non esclude il suo carattere.

### Distinguere tra mobile, un oggetto e un bersaglio sconosciuto

```vb
# Distinguere tra mobile, un oggetto e un bersaglio sconosciuto
#
# Controlla se l'oggetto è mobile: NPC, un mostro o un personaggio giocante che include self.
#
# Integer 1 - caricato, non eliminato mobile. Integer 0 - oggetto sconosciuto a serial o
# oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": proprio personaggio
# e anche altri giocatori danno 1.

SUB Main()
    # lasttarget deve essere selezionato in anticipo. Exists separa prima l'oggetto sconosciuto.
    # Il secondo controllo ottiene serial target. Non classifica il giocatore come nemico.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget deve essere selezionato in anticipo. Exists separa prima l'oggetto sconosciuto.
- Il secondo controllo ottiene serial target. Non classifica il giocatore come nemico.

### Leggi i risultati solo da mobile

```vb
# Leggi i risultati solo da mobile
#
# Controlla se l'oggetto è mobile: NPC, un mostro o un personaggio giocante che include self.
#
# Integer 1 - caricato, non eliminato mobile. Integer 0 - oggetto sconosciuto a serial o
# oggetto remoto. Il nome IsNPC non significa "solo personaggio non giocante": proprio personaggio
# e anche altri giocatori danno 1.

SUB Main()
    # Innanzitutto viene controllato il tipo di oggetto, poi vengono letti i campi HP noti al client.
    # I risultati di altre persone possono essere normalizzati dal server. IsNpc non richiede lo stato completo.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Innanzitutto viene controllato il tipo di oggetto, poi vengono letti i campi HP noti al client.
- I risultati di altre persone possono essere normalizzati dal server. IsNpc non richiede lo stato completo.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
