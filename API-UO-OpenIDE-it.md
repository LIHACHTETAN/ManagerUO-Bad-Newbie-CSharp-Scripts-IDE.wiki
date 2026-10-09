# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Apre l'editor grafico Basic IDE.

## Sintassi esatta

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Parametri

- `filePath` — Percorso facoltativo. Spazio vuoto/bianco: apre l'editor senza selezionare un file; il relativo viene risolto da _manager.AutoloadPath, l'assoluto viene preservato.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.OpenIDE prepara requested path, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.
- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. OpenIDE

Apre l'editor grafico Basic IDE.

Bridge.OpenIDE prepara requested path, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE prepara requested path, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `OpenIDE`.

L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Apre l'editor grafico Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Apre l'editor grafico Basic IDE.

    # Apre l'editor grafico Basic IDE.
    UO.OpenIDE()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Apre l'editor grafico Basic IDE.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Apre l'editor grafico Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.OpenIDE prepara requested path, poi Invoke chiama
    # YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

    # Bridge.OpenIDE prepara requested path, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.
    UO.OpenIDE("Example.bas")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.OpenIDE prepara requested path, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Apre l'editor grafico Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione di un file dipende da
    # esistenza del percorso e della logica dell'editor.

    # L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
