# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge una voce di stringa all'elenco legacy `AddDir` dello stato BASIC runtime. Nell'implementazione attuale, questo non è un comando di movimento o un cambiamento nella direzione del personaggio.

## Sintassi esatta

```text
UO.AddDir(directions:Any) -> Unit
```

## Parametri

- `directions` — una stringa memorizzata nell'elenco legacy. Il significato e il formato del valore dipendono dallo script compatibile che lo utilizza.

## Restituisce

`Unit`. L'iscrizione aggiunta non costituisce conferma del movimento.

## Comportamento

- Il valore viene aggiunto alla lista `AddDir` dello stato attuale runtime. La chiamata stessa non trasmette un pacchetto di movimento, non sposta il carattere e non ha uno getter pubblico documentato per leggere questo elenco.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Aggiunge una voce di stringa all'elenco legacy `AddDir` dello stato BASIC runtime. Nell'implementazione attuale, questo non è un comando di movimento o un cambiamento nella direzione del personaggio. Il valore viene aggiunto all'elenco `AddDir` dello stato corrente runtime. La chiamata stessa non trasmette un pacchetto di movimento, non sposta il carattere e non ha uno getter pubblico documentato per leggere questo elenco.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: `Unit`. L'iscrizione aggiunta non costituisce conferma del movimento.


## Esempi

### Salva la direzione come voce legacy compatibile senza spostare il carattere.

```vb
# Salva la direzione come voce legacy compatibile senza spostare il carattere.
#
# Aggiunge una voce di stringa all'elenco legacy `AddDir` dello stato BASIC runtime.
# Nell'implementazione attuale, questo non è un comando di movimento o un cambiamento nella
# direzione del personaggio.
#
# `Unit`. L'iscrizione aggiunta non costituisce conferma del movimento.

SUB Main()
    # Salva la direzione come voce legacy compatibile senza spostare il carattere.

    # Salva la direzione come voce legacy compatibile senza spostare il carattere.
    UO.AddDir('E')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva la direzione come voce legacy compatibile senza spostare il carattere.

### Passa il valore dalla variabile alla lista legacy AddDir.

```vb
# Passa il valore dalla variabile alla lista legacy AddDir.
#
# Aggiunge una voce di stringa all'elenco legacy `AddDir` dello stato BASIC runtime.
# Nell'implementazione attuale, questo non è un comando di movimento o un cambiamento nella
# direzione del personaggio.
#
# `Unit`. L'iscrizione aggiunta non costituisce conferma del movimento.

SUB Main()
    # Passa il valore dalla variabile alla lista legacy AddDir.

    # Passa il valore dalla variabile alla lista legacy AddDir.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa il valore dalla variabile alla lista legacy AddDir.

### Ogni chiamata aggiunge un'altra voce di stringa allo stato runtime.

```vb
# Ogni chiamata aggiunge un'altra voce di stringa allo stato runtime.
#
# Aggiunge una voce di stringa all'elenco legacy `AddDir` dello stato BASIC runtime.
# Nell'implementazione attuale, questo non è un comando di movimento o un cambiamento nella
# direzione del personaggio.
#
# `Unit`. L'iscrizione aggiunta non costituisce conferma del movimento.

SUB AddLegacyDirection(entry AS String)
    # Ogni chiamata aggiunge un'altra voce di stringa allo stato runtime.
    UO.AddDir(entry)
END SUB

SUB Main()
    # Ogni chiamata aggiunge un'altra voce di stringa allo stato runtime.
    # Anche la procedura ausiliaria non invia un comando di movimento.

    # Anche la procedura ausiliaria non invia un comando di movimento.
    AddLegacyDirection('W')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni chiamata aggiunge un'altra voce di stringa allo stato runtime.
- Anche la procedura ausiliaria non invia un comando di movimento.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
