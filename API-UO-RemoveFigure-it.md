# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina una figura sulla mappa locale tramite il suo ID.

## Sintassi esatta

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Parametri

- `FigureID` — Integer ID, restituito da AddFigure. Questo non è un articolo serial, né un articolo ID gump.

## Restituisce

Integer — il risultato di bridge.RemoveMapFigure: 1/0 basato sulla presenza di una figura distante. Il record Runtime viene eliminato indipendentemente dal risultato di bridge.

## Comportamento

- Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce il risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.
- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.
- WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Elimina una figura sulla mappa locale tramite il suo ID.

Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce il risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce il risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.

Integer — il risultato di bridge.RemoveMapFigure: 1/0 basato sulla presenza di una figura distante. Il record Runtime viene eliminato indipendentemente dal risultato di bridge.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

WorldMapGump conserva i disegni in un dizionario statico del processo. Script/chat/macro dello stesso mondo/profilo condividono GetPersistentState e il contatore ID; processi Manager distinti non condividono disegni. World.Clear/YokoScripts.Clear e il caricamento del profilo non cancellano né ripristinano il dizionario (solo UserStatics viene ripristinato). I disegni possono sopravvivere a un cambio mondo/profilo nello stesso processo, secondo worldNum; un nuovo stato può riutilizzare un ID esistente. ClearFigures cancella esplicitamente disegni e dati dello stato corrente. Il successo indica dati salvati/eliminati, non la visualizzazione.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `GetPersistentState`.

La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Elimina una figura sulla mappa locale tramite il suo ID.
#
# Integer — il risultato di bridge.RemoveMapFigure: 1/0 basato sulla presenza di una figura distante. Runtime-record
# viene cancellato indipendentemente dal risultato di bridge.

Sub Main()
    # Elimina una figura sulla mappa locale tramite il suo ID.

    # Elimina una figura sulla mappa locale tramite il suo ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Elimina una figura sulla mappa locale tramite il suo ID.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Elimina una figura sulla mappa locale tramite il suo ID.
#
# Integer — il risultato di bridge.RemoveMapFigure: 1/0 basato sulla presenza di una figura distante. Runtime-record
# viene cancellato indipendentemente dal risultato di bridge.

Sub Main()
    # Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce
    # Risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.

    # Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce il risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima chiama bridge.RemoveMapFigure, poi state.MapFigures.Remove(id), quindi restituisce il risultato bridge. ID sconosciuto non crea una forma e non attiva un'azione del server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Elimina una figura sulla mappa locale tramite il suo ID.
#
# Integer — il risultato di bridge.RemoveMapFigure: 1/0 basato sulla presenza di una figura distante. Runtime-record
# viene cancellato indipendentemente dal risultato di bridge.

Sub Main()
    # La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non lo sono
    # stanno cambiando.

    # La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
