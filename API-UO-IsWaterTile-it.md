# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

## Sintassi esatta

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Parametri

- `x` — Integer X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — Integer Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

## Restituisce

Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto simile o la cella/carta è inaccessibile.

## Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet o un oggetto con un static graphic valido e il flag IsWet.
- Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. IsWaterTile

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet o un oggetto con un static graphic valido e il flag IsWet.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet o un oggetto con un static graphic valido e il flag IsWet.

Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsWaterTile`.

#### 3. AnyTileAt

Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto simile o la cella/carta è inaccessibile.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AnyTileAt`.

Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
#
# Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere o
# cellulare/carta non disponibile.

Sub Main()
    # Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

    # Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
#
# Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere o
# cellulare/carta non disponibile.

Sub Main()
    # AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet
    # oppure un oggetto con static graphic valido e flag IsWet.

    # AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet o un oggetto con un static graphic valido e il flag IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsWaterTile: Land con TileData.IsWet o un oggetto con un static graphic valido e il flag IsWet.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.
#
# Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto del genere o
# cellulare/carta non disponibile.

Sub Main()
    # Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta,
    # passabilità, portata o autorizzazione del server per il mining.

    # Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
