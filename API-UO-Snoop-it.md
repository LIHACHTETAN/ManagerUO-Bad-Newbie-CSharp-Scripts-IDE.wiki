# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.

## Sintassi esatta

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Parametri

- `container` — Opzionale serial/alias. L'impostazione predefinita è bridge.LastTarget. Il comando non verifica la presenza di IsContainer o di affiliazione.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questa è una normale richiesta double-click e non un algoritmo client separato per la competenza Snooping.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.

ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questa è una normale richiesta double-click e non un algoritmo client separato per la competenza Snooping.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questa è una normale richiesta double-click e non un algoritmo client separato per la competenza Snooping.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.

    # Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
    UO.Snoop()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questo è normale
    # double-click è una richiesta, non un algoritmo client separato per la competenza Snooping.

    # ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questa è una normale richiesta double-click e non un algoritmo client separato per la competenza Snooping.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama bridge.UseObject(Arg(0,bridge.LastTarget)). Questa è una normale richiesta double-click e non un algoritmo client separato per la competenza Snooping.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Utilizza un contenitore/oggetto, in genere richiedendone l'apertura.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
