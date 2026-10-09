# UO.FilterSpeech

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Abilita o disabilita il filtro vocale del client.

## Sintassi esatta

```text
UO.FilterSpeech() -> Unit
UO.FilterSpeech(enabled:Any) -> Unit
```

## Parametri

- `enabled` — Valore facoltativo: senza argomento il filtro è abilitato; 0 si spegne, Integer diverso da zero si accende.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Scrive il flag normalizzato su runtime state e lo passa al manager. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Abilita o disabilita il filtro vocale del client. In questa fase vengono chiamati `SetSpeechFilter`. Lo stato di `SpeechFilter` viene letto o modificato. Scrive il flag normalizzato su runtime state e lo passa al manager. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

```csharp
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SetSpeechFilter

Il metodo `SetSpeechFilter` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `SetSpeechFilter`.

```csharp
public void SetSpeechFilter(int enabled) => Invoke(() => _manager.SetSpeechFilter(enabled != 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetSpeechFilter`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Abilita senza argomento

```vb
# Abilita senza argomento
#
# Abilita o disabilita il filtro vocale del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un numero zero di argomenti significa includere, non leggere.

    # Un numero zero di argomenti significa includere, non leggere.
    UO.FilterSpeech()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un numero zero di argomenti significa includere, non leggere.

### Spegni

```vb
# Spegni
#
# Abilita o disabilita il filtro vocale del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # 0 esplicito disattiva il filtro client.

    # 0 esplicito disattiva il filtro client.
    UO.FilterSpeech(0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 esplicito disattiva il filtro client.

### Accendi e poi spegni

```vb
# Accendi e poi spegni
#
# Abilita o disabilita il filtro vocale del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il filtro si accende e ritorna chiaramente allo stato spento.

    # Il filtro si accende e ritorna chiaramente allo stato spento.
    UO.FilterSpeech(1)
    UO.FilterSpeech(0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il filtro si accende e ritorna chiaramente allo stato spento.

---

[ru](API-UO-FilterSpeech) · [en](API-UO-FilterSpeech-en) · [uk](API-UO-FilterSpeech-uk) · [de](API-UO-FilterSpeech-de) · [fr](API-UO-FilterSpeech-fr) · [it](API-UO-FilterSpeech-it) · [es](API-UO-FilterSpeech-es) · [zh-tw](API-UO-FilterSpeech-zh-tw) · [ja](API-UO-FilterSpeech-ja) · [ko](API-UO-FilterSpeech-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
