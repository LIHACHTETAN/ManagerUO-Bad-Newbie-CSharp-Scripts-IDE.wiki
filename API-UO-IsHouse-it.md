# UO.IsHouse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla l'attributo multi di un oggetto caricato: una casa, una nave o un'altra struttura a più tessere.

## Sintassi esatta

```text
UO.IsHouse(ObjID:Any) -> Integer
```

## Parametri

- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target.

## Restituisce

Integer 1 è un oggetto con il tratto IsMulti. Integer 0 è un oggetto normale, mobile è un oggetto sconosciuto o remoto. Il nome non limita il risultato alle case: una nave può dare anche 1. La squadra non torna titolare, di regione o di zona.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla l'attributo multi di un oggetto caricato: una casa, una nave o un'altra struttura a più tessere.

Moduli registrati:
```text
UO.IsHouse(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsHouse

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsHouse`.

Integer 1 è un oggetto con il tratto IsMulti. Integer 0 è un oggetto normale, mobile è un oggetto sconosciuto o remoto. Il nome non limita il risultato alle case: una nave può dare anche 1. La squadra non torna titolare, di regione o di zona.


## Esempi

### Controlla il disegno selezionato

```vb
# Controlla il disegno selezionato
#
# Controlla l'attributo multi di un oggetto caricato: casa, nave o altro multi-tile
# disegni.
#
# Integer 1 è un oggetto con il tratto IsMulti. Integer 0 - oggetto comune, mobile, sconosciuto o
# oggetto remoto. Il nome non limita il risultato alle case: una nave può dare anche 1.
# La squadra non torna titolare, di regione o di zona.

SUB Main()
    # target dovrebbe contenere serial dell'oggetto multi, non graphic di un muro separato.
    # 1 significa classe multi; Ciò non è la prova che la struttura sia un edificio residenziale.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsHouse(target) THEN
        UO.Print('Loaded multi structure')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target dovrebbe contenere serial dell'oggetto multi, non graphic di un muro separato.
- 1 significa classe multi; Ciò non è la prova che la struttura sia un edificio residenziale.

### Separa multi da un oggetto normale

```vb
# Separa multi da un oggetto normale
#
# Controlla l'attributo multi di un oggetto caricato: casa, nave o altro multi-tile
# disegni.
#
# Integer 1 è un oggetto con il tratto IsMulti. Integer 0 - oggetto comune, mobile, sconosciuto o
# oggetto remoto. Il nome non limita il risultato alle case: una nave può dare anche 1.
# La squadra non torna titolare, di regione o di zona.

SUB Main()
    # Innanzitutto viene verificata la presenza, quindi mobile viene escluso.
    # Uno zero senza Exists potrebbe significare nessun oggetto, piuttosto che un oggetto ordinario.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        IF UO.IsNpc(target) = 0 THEN
            IF UO.IsHouse(target) THEN
                UO.Print('Multi')
            ELSE
                UO.Print('Ordinary item')
            END IF
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Innanzitutto viene verificata la presenza, quindi mobile viene escluso.
- Uno zero senza Exists potrebbe significare nessun oggetto, piuttosto che un oggetto ordinario.

### Non confondere la posizione del personaggio con l'oggetto della casa

```vb
# Non confondere la posizione del personaggio con l'oggetto della casa
#
# Controlla l'attributo multi di un oggetto caricato: casa, nave o altro multi-tile
# disegni.
#
# Integer 1 è un oggetto con il tratto IsMulti. Integer 0 - oggetto comune, mobile, sconosciuto o
# oggetto remoto. Il nome non limita il risultato alle case: una nave può dare anche 1.
# La squadra non torna titolare, di regione o di zona.

SUB Main()
    # self - mobile, quindi il primo risultato è uguale a 0 anche all'interno della casa.
    # Per testare un progetto, superare il proprio serial; la squadra non cerca casa nei dintorni
    # carattere.

    VAR selfIsMulti = UO.IsHouse('self')
    VAR selectedIsMulti = UO.IsHouse('lasttarget')
    UO.Print('Self: ' + STR(selfIsMulti))
    UO.Print('Selected object: ' + STR(selectedIsMulti))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- self - mobile, quindi il primo risultato è uguale a 0 anche all'interno della casa.
- Per testare un progetto, superare il proprio serial; la squadra non sta cercando una casa attorno al personaggio.

---

[ru](API-UO-IsHouse) · [en](API-UO-IsHouse-en) · [uk](API-UO-IsHouse-uk) · [de](API-UO-IsHouse-de) · [fr](API-UO-IsHouse-fr) · [it](API-UO-IsHouse-it) · [es](API-UO-IsHouse-es) · [zh-tw](API-UO-IsHouse-zh-tw) · [ja](API-UO-IsHouse-ja) · [ko](API-UO-IsHouse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
