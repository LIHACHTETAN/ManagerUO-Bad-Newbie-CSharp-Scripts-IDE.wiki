# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sintetizza un doppio clic del mouse: pulsante destro.

## Sintassi esatta

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```

## Parametri

- `x` — Integer X nei pixel della finestra ClassicUO, non una coordinata mondiale.
- `y` — Integer Y nei pixel della finestra ClassicUO, non una coordinata mondiale.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton down/up due volte. Non c'è pausa tra i doppi clic.
- Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. RDblClick

Sintetizza un doppio clic del mouse: pulsante destro.

Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton down/up due volte. Non c'è pausa tra i doppi clic.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RDblClick`.

#### 2. RDblClick

Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton down/up due volte. Non c'è pausa tra i doppi clic.

Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RDblClick`.

#### 3. WarpMouse

Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WarpMouse`.

#### 4. RequireGameInput

Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequireGameInput`.

Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Sintetizza un doppio clic del mouse: pulsante destro.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Sintetizza un doppio clic del mouse: pulsante destro.

    # Sintetizza un doppio clic del mouse: pulsante destro.
    UO.RDblClick(100, 100)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sintetizza un doppio clic del mouse: pulsante destro.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Sintetizza un doppio clic del mouse: pulsante destro.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi due
    # volte MouseButton down/up. Non c'è pausa tra i doppi clic.

    # Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton down/up due volte. Non c'è pausa tra i doppi clic.
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge chiama WarpMouse(x,y), aggiorna Mouse.Position e SDL_WarpMouseInWindow, quindi MouseButton down/up due volte. Non c'è pausa tra i doppi clic.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Sintetizza un doppio clic del mouse: pulsante destro.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia
    # InvalidOperationException. user32 mouse_event è disponibile su Windows. Pulsante/oggetto sotto il punto
    # dipende dall'interfaccia corrente.

    # Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - pixel della finestra, imposta un punto adatto
    UO.RDblClick(x, y)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede una finestra grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia InvalidOperationException. user32 mouse_event è disponibile su Windows. Il pulsante/oggetto sotto il punto dipende dall'interfaccia corrente.

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
