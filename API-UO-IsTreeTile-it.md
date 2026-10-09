# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

## Sintassi esatta

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## Parametri

- `x` — Integer X celle della carta corrente; coordinata mondiale, non un pixel dello schermo.
- `y` — Integer Y celle della carta corrente; coordinata mondiale, non un pixel dello schermo.

## Restituisce

Integer Boolean: 1 — è stato trovato un oggetto corrispondente alla condizione; 0 - non esiste un oggetto simile o la cella/carta è inaccessibile.

## Comportamento

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi, riconosciuto da StaticFilters.IsTree.
- Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. IsTreeTile

Controlla le caratteristiche di una cella rispetto ai dati della mappa locale.

AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi, riconosciuto da StaticFilters.IsTree.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi, riconosciuto da StaticFilters.IsTree.

Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsTreeTile`.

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
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi,
    # riconosciuto StaticFilters.IsTree.

    # AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi, riconosciuto da StaticFilters.IsTree.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- AnyTileAt bypassa la catena TNext della cella caricata. Condizione IsTreeTile: Static/Multi, riconosciuto da StaticFilters.IsTree.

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
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo descrive tiledata/filtri locali. Non promette la disponibilità di una risorsa estratta, la capacità di attraversare il paese, un raggio d'azione o l'autorizzazione del server per l'estrazione mineraria.

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
