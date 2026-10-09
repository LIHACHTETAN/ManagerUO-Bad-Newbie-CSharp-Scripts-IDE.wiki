# UO.GetParalysed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il flag di paralisi di un mobile noto al client.

## Sintassi esatta

```text
UO.GetParalysed() -> Integer
UO.GetParalysed(value:Any) -> Integer
```

## Parametri

- `value` — Serial/ID facoltativo del mobile: intero, stringa esadecimale, self, lasttarget, altro alias standard o nome AddObject. Non è graphic/type. Senza argomento viene scelto self. Un alias sconosciuto dà 0; non si apre un cursore di selezione.

## Restituisce

Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata residua; 0 non garantisce la possibilità di muoversi.

## Comportamento

- Usa Paralyzed per controllare il flag di paralisi. Le varianti Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- La lettura è locale. Non applica né cura la paralisi, non ne attende la fine e non chiede aggiornamenti al server.
- Per questa verifica, value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il risultato è un flag, non una quantità o un ID.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. RegisterCharacterGetterAliases

Legge il flag di paralisi di un mobile noto al client. Usa Paralyzed per controllare il flag di paralisi. Le varianti Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag. La lettura è locale. Non applica né cura la paralisi, non ne attende la fine e non chiede aggiornamenti al server. Per questa verifica, value = TRUE, value = 1 e IF value sono equivalenti. TRUE/FALSE si scrivono senza virgolette. Il risultato è un flag, non una quantità o un ID.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

void AddState(Func<int, int> getter, params string[] names)
            {
                AddInteger(() => getter(bridge.Self), names);
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 1))
                        metadata.Add(new NativeSubrutineDefinition(name,
                            (Func<InjectionValue, int>)(value => getter(GetObject(value)))));
                }
            }

AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 2. GetLocked

Il metodo `GetLocked` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLocked`.

Risultato del comando esterno: Integer Boolean: 1 = TRUE - mobile caricato ha il flag IsParalyzed; 0 = FALSE - nessun flag, mobile è sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.


## Esempi

### Verificare self con TRUE

```vb
# Verificare self con TRUE
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # Le parentesi vuote scelgono self. state conserva un’istantanea; TRUE è la costante numerica 1.
    # FALSE non esclude un muro, la stamina esaurita o un altro ostacolo al movimento.

    VAR state = UO.GetParalysed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le parentesi vuote scelgono self. state conserva un’istantanea; TRUE è la costante numerica 1.
- FALSE non esclude un muro, la stamina esaurita o un altro ostacolo al movimento.

### Verificare il mobile selezionato

```vb
# Verificare il mobile selezionato
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # target conserva il serial dell’ultimo bersaglio come stringa esadecimale. IsNpc verifica un
    # mobile caricato, inclusi i giocatori.
    # L’argomento sceglie quel target salvato. Non apre un cursore e non modifica lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetParalysed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target conserva il serial dell’ultimo bersaglio come stringa esadecimale. IsNpc verifica un mobile caricato, inclusi i giocatori.
- L’argomento sceglie quel target salvato. Non apre un cursore e non modifica lasttarget.

### Attendere la fine con un limite

```vb
# Attendere la fine con un limite
#
# Legge il flag di paralisi di un mobile noto al client.
#
# Integer Boolean: 1 = TRUE se un mobile caricato ha IsParalyzed; 0 = FALSE se il flag è
# assente, il mobile è sconosciuto o eliminato, oppure l’oggetto è un item. Non è la durata
# residua; 0 non garantisce la possibilità di muoversi.

SUB Main()
    # Al massimo dieci attese di 100 ms. Ogni chiamata senza argomento rilegge self.
    # Dopo il ciclo si verifica separatamente la presenza di self. Si osserva per circa un secondo
    # più l’esecuzione; la guarigione non è garantita.

    VAR attempts = 0
    WHILE UO.GetParalysed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.GetParalysed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Al massimo dieci attese di 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo si verifica separatamente la presenza di self. Si osserva per circa un secondo più l’esecuzione; la guarigione non è garantita.

---

[ru](API-UO-GetParalysed) · [en](API-UO-GetParalysed-en) · [uk](API-UO-GetParalysed-uk) · [de](API-UO-GetParalysed-de) · [fr](API-UO-GetParalysed-fr) · [it](API-UO-GetParalysed-it) · [es](API-UO-GetParalysed-es) · [zh-tw](API-UO-GetParalysed-zh-tw) · [ja](API-UO-GetParalysed-ja) · [ko](API-UO-GetParalysed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
