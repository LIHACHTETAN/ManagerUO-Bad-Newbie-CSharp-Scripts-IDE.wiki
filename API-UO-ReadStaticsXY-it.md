# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge i record flat static della carta corrente nella cella.

## Sintassi esatta

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parametri

- `X` — Integer Coordinate mondiali della cella.
- `Y` — Integer Coordinate mondiali della cella.
- `WorldNum` — Integer numero della carta attuale. Un'altra mappa non viene caricata e fornisce un array vuoto.

## Restituisce

Array Integer, triplette [graphic, Z, hue, graphic, Z, hue, ...]. Nessuna scheda/mancata corrispondenza WorldNum è un array vuoto.

## Comportamento

- Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso. Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.
- Numero di record = GetArrayLength(result)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge i record flat static della carta corrente nella cella.

Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso. Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso. Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.

Array Integer, triplette [graphic, Z, hue, graphic, Z, hue, ...]. Nessuna scheda/mancata corrispondenza WorldNum è un array vuoto.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetStaticTiles`.

Numero di record = GetArrayLength(result)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge i record flat static della carta corrente nella cella.
#
# Array Integer, triplette [graphic, Z, hue, graphic, Z, hue, ...]. Carta mancante/non corrispondente
# WorldNum è un array vuoto.

Sub Main()
    # Legge i record flat static della carta corrente nella cella.

    # Legge i record flat static della carta corrente nella cella.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge i record flat static della carta corrente nella cella.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge i record flat static della carta corrente nella cella.
#
# Array Integer, triplette [graphic, Z, hue, graphic, Z, hue, ...]. Carta mancante/non corrispondente
# WorldNum è un array vuoto.

Sub Main()
    # Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso.
    # Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.

    # Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso. Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.GetStaticTiles include Static, Multi e Item dalla catena TNext della cella; Land è escluso. Non si tratta di un record Pascal o di un array di record di tre elementi nidificati.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge i record flat static della carta corrente nella cella.
#
# Array Integer, triplette [graphic, Z, hue, graphic, Z, hue, ...]. Carta mancante/non corrispondente
# WorldNum è un array vuoto.

Sub Main()
    # Numero di record = GetArrayLength(result)/3. Vengono letti solo i dati scaricati; no
    # richieste di geometria sconosciuta al server.

    # Numero di record = GetArrayLength(result)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Numero di record = GetArrayLength(result)/3. Vengono letti solo i dati scaricati; non ci sono richieste di geometria sconosciuta al server.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
