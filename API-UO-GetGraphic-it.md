# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.

## Sintassi esatta

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Parametri

- `id` — Serial di un oggetto specifico o un alias risolvibile, come "self", "backpack", "lasttarget" o il nome memorizzato AddObject. Graphic/type non viene trasmesso qui. La forma senza argomenti utilizza self.

## Restituisce

String della forma "0x0EED" - oggetto grafico type/body. Questo non è uno ID/serial unico. Per un oggetto sconosciuto, bridge restituisce graphic 0, che è formattato come "0x0000". Il comando non restituisce true/false.

## Comportamento

- Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server.
- Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetGraphics

Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale. Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server. Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGraphics`.

#### 2. GetGraphics

Il metodo `GetGraphics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGraphics`.

#### 3. GetGraphics

Il metodo `GetGraphics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetGraphics`.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGraphics`.

#### 4. GetGraphics

Il metodo `GetGraphics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGraphics`.

Risultato del comando esterno: String della forma "0x0EED" - grafico type/body dell'oggetto. Questo non è uno ID/serial unico. Per un oggetto sconosciuto, bridge restituisce graphic 0, che è formattato come "0x0000". Il comando non restituisce true/false.


## Esempi

### Controlla type dell'oggetto trovato

```vb
# Controlla type dell'oggetto trovato
#
# Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.
#
# String della forma "0x0EED" - oggetto grafico type/body. Questo non è uno ID/serial unico. Per
# un oggetto sconosciuto, bridge restituisce graphic 0, che è formattato come "0x0000". Il
# comando non restituisce true/false.

SUB Main()
    # FindType riceve oro type e restituisce serial.
    # GetGraphic(serial) restituisce il testo "0x0EED"; le variabili item e graphic hanno
    # significati diversi.

    # FindType riceve oro type e restituisce serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType riceve oro type e restituisce serial.
- GetGraphic(serial) restituisce il testo "0x0EED"; le variabili item e graphic hanno significati diversi.

### Leggi body il tuo personaggio

```vb
# Leggi body il tuo personaggio
#
# Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.
#
# String della forma "0x0EED" - oggetto grafico type/body. Questo non è uno ID/serial unico. Per
# un oggetto sconosciuto, bridge restituisce graphic 0, che è formattato come "0x0000". Il
# comando non restituisce true/false.

SUB Main()
    # La forma senza argomento utilizza self.
    # body è il codice di aspetto del personaggio, non il suo serial.

    # La forma senza argomento utilizza self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma senza argomento utilizza self.
- body è il codice di aspetto del personaggio, non il suo serial.

### Passa la lettura graphic alla nuova ricerca

```vb
# Passa la lettura graphic alla nuova ricerca
#
# Legge graphic di un elemento o body di un carattere e lo restituisce in testo esadecimale.
#
# String della forma "0x0EED" - oggetto grafico type/body. Questo non è uno ID/serial unico. Per
# un oggetto sconosciuto, bridge restituisce graphic 0, che è formattato come "0x0000". Il
# comando non restituisce true/false.

SUB Main()
    # lastobject - campione; graphic è la stringa hex, che FindType accetta come type.
    # -1 consente qualsiasi colore, backpack specifica l'area di ricerca. sameType è ancora serial.

    # lastobject - campione; graphic è la stringa hex, che FindType accetta come type.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lastobject - campione; graphic è la stringa hex, che FindType accetta come type.
- -1 consente qualsiasi colore, backpack specifica l'area di ricerca. sameType è ancora serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
