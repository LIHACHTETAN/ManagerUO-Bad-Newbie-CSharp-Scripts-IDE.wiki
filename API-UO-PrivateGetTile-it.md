# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca il primo graphic nell'intervallo specificato nella cella locale.

## Sintassi esatta

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Parametri

- `x` — Integer coordinate mondiali della mappa corrente.
- `y` — Integer coordinate mondiali della mappa corrente.
- `unknown` — Il parametro Legacy di Integer viene mantenuto nella sintassi, ma bridge non lo utilizza.
- `minTile` — Integer compresi i confini di graphic. L'ordine non cambia automaticamente; minTile>maxTile non fornisce una corrispondenza.
- `maxTile` — Integer compresi i confini di graphic. L'ordine non cambia automaticamente; minTile>maxTile non fornisce una corrispondenza.

## Restituisce

String "0xXXXX" del primo graphic adatto; "0x0000" - nessuna corrispondenza o mappa non caricata. Anche il vero graphic=0 ha questa idea.

## Comportamento

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.
- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa utilizzare GetWorldCell/ReadStaticsXY. Guard della carta mancante restituisce il precedente no-match sentinel.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. PrivateGetTile

Cerca il primo graphic nell'intervallo specificato nella cella locale.

PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.

String "0xXXXX" del primo graphic adatto; "0x0000" - nessuna corrispondenza o mappa non caricata. Anche il vero graphic=0 ha questa idea.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PrivateGetTile`.

Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa utilizzare GetWorldCell/ReadStaticsXY. Guard della carta mancante restituisce il precedente no-match sentinel.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cerca il primo graphic nell'intervallo specificato nella cella locale.
#
# String "0xXXXX" del primo graphic adatto; "0x0000" - nessuna corrispondenza o mappa non caricata.
# Anche il vero graphic=0 ha questa idea.

Sub Main()
    # Cerca il primo graphic nell'intervallo specificato nella cella locale.

    # Cerca il primo graphic nell'intervallo specificato nella cella locale.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cerca il primo graphic nell'intervallo specificato nella cella locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cerca il primo graphic nell'intervallo specificato nella cella locale.
#
# String "0xXXXX" del primo graphic adatto; "0x0000" - nessuna corrispondenza o mappa non caricata.
# Anche il vero graphic=0 ha questa idea.

Sub Main()
    # PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta
    # graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.

    # PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PrivateGetTile attraversa la catena TNext di tutti gli oggetti cella nell'ordine della mappa e confronta graphic>=minTile && graphic<=maxTile. Non filtra solo Static e non tiene conto di hue/altezza.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cerca il primo graphic nell'intervallo specificato nella cella locale.
#
# String "0xXXXX" del primo graphic adatto; "0x0000" - nessuna corrispondenza o mappa non caricata.
# Anche il vero graphic=0 ha questa idea.

Sub Main()
    # Nessuna richiesta Pathfinder/server. Per un utilizzo preciso della geometria strutturata
    # GetWorldCell/ReadStaticsXY. Guard della carta mancante restituisce il precedente no-match sentinel.

    # Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa utilizzare GetWorldCell/ReadStaticsXY. Guard della carta mancante restituisce il precedente no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessuna richiesta Pathfinder/server. Per una geometria strutturata precisa utilizzare GetWorldCell/ReadStaticsXY. Guard della carta mancante restituisce il precedente no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
