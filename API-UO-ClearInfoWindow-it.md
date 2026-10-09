# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella le righe della finestra di testo del client.

## Sintassi esatta

```text
UO.ClearInfoWindow() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- TextClear cancella il buffer; se la finestra era aperta, la aggiorna con contenuto vuoto. La finestra non si chiude necessariamente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Cancella le righe della finestra di testo del client. In questa fase vengono chiamati `TextClear`. TextClear cancella il buffer; se la finestra era aperta, la aggiorna con contenuto vuoto. La finestra non si chiude necessariamente.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TextClear

Il metodo `TextClear` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextClear`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Cancella le righe della finestra di testo del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Cancella le righe della finestra di testo del client.

    # Cancella le righe della finestra di testo del client.
    UO.ClearInfoWindow()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella le righe della finestra di testo del client.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Cancella le righe della finestra di testo del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Cancella una riga della finestra di testo aggiunta in precedenza.

    # Cancella una riga della finestra di testo aggiunta in precedenza.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella una riga della finestra di testo aggiunta in precedenza.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Cancella le righe della finestra di testo del client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
