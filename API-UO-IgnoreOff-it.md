# UO.IgnoreOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove uno serial dal normale elenco da ignorare.

## Sintassi esatta

```text
UO.IgnoreOff(ObjID:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.Unignore rimuove ID da State.IgnoredSerials. Gli altri filtri serial e quelli denominati AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.
- Modifica locale del filtro di ricerca; i pacchetti non vengono inviati.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Rimuove uno serial dal normale elenco da ignorare.

Bridge.Unignore rimuove ID da State.IgnoredSerials. Gli altri filtri serial e quelli denominati AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Unignore

Bridge.Unignore rimuove ID da State.IgnoredSerials. Gli altri filtri serial e quelli denominati AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Unignore`.

Modifica locale del filtro di ricerca; i pacchetti non vengono inviati.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Rimuove uno serial dal normale elenco da ignorare.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Rimuove uno serial dal normale elenco da ignorare.

    # Rimuove uno serial dal normale elenco da ignorare.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuove uno serial dal normale elenco da ignorare.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Rimuove uno serial dal normale elenco da ignorare.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.Unignore rimuove ID da State.IgnoredSerials. Altri serial e filtri denominati
    # AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.

    # Bridge.Unignore rimuove ID da State.IgnoredSerials. Gli altri filtri serial e quelli denominati AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.Unignore rimuove ID da State.IgnoredSerials. Gli altri filtri serial e quelli denominati AddIgnoreList non vengono cancellati; gli oggetti non vengono rimossi dal mondo.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Rimuove uno serial dal normale elenco da ignorare.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica locale del filtro di ricerca; i pacchetti non vengono inviati.

    # Modifica locale del filtro di ricerca; i pacchetti non vengono inviati.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists controlla solo il caricamento di oggetti locali
    If UO.Exists(id) Then
        UO.IgnoreOff(id)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica locale del filtro di ricerca; i pacchetti non vengono inviati.

---

[ru](API-UO-IgnoreOff) · [en](API-UO-IgnoreOff-en) · [uk](API-UO-IgnoreOff-uk) · [de](API-UO-IgnoreOff-de) · [fr](API-UO-IgnoreOff-fr) · [it](API-UO-IgnoreOff-it) · [es](API-UO-IgnoreOff-es) · [zh-tw](API-UO-IgnoreOff-zh-tw) · [ja](API-UO-IgnoreOff-ja) · [ko](API-UO-IgnoreOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
