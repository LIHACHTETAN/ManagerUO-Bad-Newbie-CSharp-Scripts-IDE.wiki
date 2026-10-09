# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge il valore passato all'elenco legacy `AddRecall` dello stato BASIC runtime. Nell'attuale implementazione, la chiamata non utilizza il libro e non attiva il teletrasporto.

## Sintassi esatta

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Parametri

- `bookSerial` — un valore identificativo che uno script compatibile salva come voce dell'elenco legacy. Runtime serializza il valore passato in una stringa.

## Restituisce

`Unit`. La chiamata non restituisce esito e non conferma la presenza del libro.

## Comportamento

- Il valore viene aggiunto alla lista `AddRecall` dello stato attuale runtime. In ClassicUO, questo compatibility-list non invia comandi di gioco e non ha uno getter pubblico documentato da leggere.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Aggiunge il valore passato all'elenco legacy `AddRecall` dello stato BASIC runtime. Nell'attuale implementazione, la chiamata non utilizza il libro e non attiva il teletrasporto. Il valore viene aggiunto all'elenco `AddRecall` dello stato corrente runtime. In ClassicUO, questo compatibility-list non invia comandi di gioco e non dispone di uno getter pubblico documentato da leggere.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: `Unit`. La chiamata non restituisce esito e non conferma la presenza del libro.


## Esempi

### Salva il valore come dati compatibility, non eseguire Recall.

```vb
# Salva il valore come dati compatibility, non eseguire Recall.
#
# Aggiunge il valore passato all'elenco legacy `AddRecall` dello stato BASIC runtime.
# Nell'attuale implementazione, la chiamata non utilizza il libro e non attiva il teletrasporto.
#
# `Unit`. La chiamata non restituisce esito e non conferma la presenza del libro.

SUB Main()
    # Salva il valore come dati compatibility, non eseguire Recall.

    # Salva il valore come dati compatibility, non eseguire Recall.
    UO.AddRecall('0x40012345')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva il valore come dati compatibility, non eseguire Recall.

### Passa l'identificatore tramite una variabile stringa.

```vb
# Passa l'identificatore tramite una variabile stringa.
#
# Aggiunge il valore passato all'elenco legacy `AddRecall` dello stato BASIC runtime.
# Nell'attuale implementazione, la chiamata non utilizza il libro e non attiva il teletrasporto.
#
# `Unit`. La chiamata non restituisce esito e non conferma la presenza del libro.

SUB Main()
    # Passa l'identificatore tramite una variabile stringa.

    # Passa l'identificatore tramite una variabile stringa.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa l'identificatore tramite una variabile stringa.

### Ogni chiamata aggiunge una voce separata a AddRecall dell'attuale runtime.

```vb
# Ogni chiamata aggiunge una voce separata a AddRecall dell'attuale runtime.
#
# Aggiunge il valore passato all'elenco legacy `AddRecall` dello stato BASIC runtime.
# Nell'attuale implementazione, la chiamata non utilizza il libro e non attiva il teletrasporto.
#
# `Unit`. La chiamata non restituisce esito e non conferma la presenza del libro.

SUB Main()
    # Ogni chiamata aggiunge una voce separata a AddRecall dell'attuale runtime.

    # Ogni chiamata aggiunge una voce separata a AddRecall dell'attuale runtime.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddRecall dell'attuale runtime.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
