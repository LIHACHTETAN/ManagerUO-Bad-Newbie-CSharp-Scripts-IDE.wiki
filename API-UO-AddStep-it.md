# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge il valore passato all'elenco legacy `AddStep` dello stato BASIC runtime. Nell'implementazione attuale, la chiamata non sposta il carattere né cambia direzione.

## Sintassi esatta

```text
UO.AddStep(directions:Any) -> Unit
```

## Parametri

- `directions` — un valore che runtime converte in testo e aggiunge all'elenco compatibility `AddStep`. La direzione in sé non è interpretabile.

## Restituisce

`Unit`. La chiamata non restituisce un valore e non conferma lo spostamento.

## Comportamento

- Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato corrente runtime. Questa voce legacy non invia un comando di movimento e non ha uno getter pubblico nell'implementazione corrente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Aggiunge il valore passato all'elenco legacy `AddStep` dello stato BASIC runtime. Nell'implementazione attuale, la chiamata non sposta il carattere né cambia direzione. Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato corrente runtime. Questa voce legacy non invia un comando di movimento e non ha uno getter pubblico nell'implementazione corrente.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: `Unit`. La chiamata non restituisce un valore e non conferma lo spostamento.


## Esempi

### Scrivere il valore nell'elenco legacy; il personaggio non si muove.

```vb
# Scrivere il valore nell'elenco legacy; il personaggio non si muove.
#
# Aggiunge il valore passato all'elenco legacy `AddStep` dello stato BASIC runtime.
# Nell'implementazione attuale, la chiamata non sposta il carattere né cambia direzione.
#
# `Unit`. La chiamata non restituisce un valore e non conferma lo spostamento.

SUB Main()
    # Scrivere il valore nell'elenco legacy; il personaggio non si muove.

    # Scrivere il valore nell'elenco legacy; il personaggio non si muove.
    UO.AddStep(2)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Scrivere il valore nell'elenco legacy; il personaggio non si muove.

### Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.

```vb
# Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.
#
# Aggiunge il valore passato all'elenco legacy `AddStep` dello stato BASIC runtime.
# Nell'implementazione attuale, la chiamata non sposta il carattere né cambia direzione.
#
# `Unit`. La chiamata non restituisce un valore e non conferma lo spostamento.

SUB Main()
    # Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.

    # Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.

### Ogni chiamata aggiunge una voce separata a AddStep dell'attuale runtime.

```vb
# Ogni chiamata aggiunge una voce separata a AddStep dell'attuale runtime.
#
# Aggiunge il valore passato all'elenco legacy `AddStep` dello stato BASIC runtime.
# Nell'implementazione attuale, la chiamata non sposta il carattere né cambia direzione.
#
# `Unit`. La chiamata non restituisce un valore e non conferma lo spostamento.

SUB Main()
    # Ogni chiamata aggiunge una voce separata a AddStep dell'attuale runtime.

    # Ogni chiamata aggiunge una voce separata a AddStep dell'attuale runtime.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddStep dell'attuale runtime.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
