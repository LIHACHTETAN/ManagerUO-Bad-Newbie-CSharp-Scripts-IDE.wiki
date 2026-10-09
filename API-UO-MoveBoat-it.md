# UO.MoveBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la direzione e la velocità della barca.

## Sintassi esatta

```text
UO.MoveBoat(Direction:Any, Speed:Any) -> Unit
```

## Parametri

- `Direction` — Integer, i bit 3 di ordine inferiore impostano la direzione 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` — Integer, limitato a 0..255 e ridotto a byte; 0 - richiesta di arresto. Codice del protocollo, non velocità in celle/secondo.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.
- Non muove il personaggio lungo Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede la direzione e la velocità della barca.

Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. MoveBoat

Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MoveBoat`.

Non muove il personaggio lungo Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la direzione e la velocità della barca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la direzione e la velocità della barca.

    # Richiede la direzione e la velocità della barca.
    UO.MoveBoat(0, 1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la direzione e la velocità della barca.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la direzione e la velocità della barca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7),
    # clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

    # Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.
    UO.MoveBoat(2, 1)
    UO.Wait(500)
    UO.StopBoat()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.MoveBoat chiama BoatMovingManager.MoveRequest((Direction)(direction&7), clamp(speed,0,255)). La barca attuale e i diritti di controllo sono determinati dal client/server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la direzione e la velocità della barca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non muove il personaggio lungo Pathfinder, non attende un passo e non restituisce le coordinate della barca. Server
    # può respingere la richiesta.

    # Non muove il personaggio lungo Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.
    UO.MoveBoat(0, 0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non muove il personaggio lungo Pathfinder, non attende un passo e non restituisce le coordinate della barca. Il server può rifiutare la richiesta.

---

[ru](API-UO-MoveBoat) · [en](API-UO-MoveBoat-en) · [uk](API-UO-MoveBoat-uk) · [de](API-UO-MoveBoat-de) · [fr](API-UO-MoveBoat-fr) · [it](API-UO-MoveBoat-it) · [es](API-UO-MoveBoat-es) · [zh-tw](API-UO-MoveBoat-zh-tw) · [ja](API-UO-MoveBoat-ja) · [ko](API-UO-MoveBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
