# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o salva la maschera dei parametri locali LOS runtime.

## Sintassi esatta

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Parametri

- `value` — Integer opzionale; nessun argomento di sola lettura. In questo thread, l'intervallo e i singoli bit non vengono controllati. Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.

## Restituisce

Integer - state.LosOptions dopo l'eventuale registrazione. Si tratta di un codice/maschera di parametro, non di Boolean e non frutto di un controllo di visibilità.

## Comportamento

- ExecuteClientApiCompatibility assegna state.LosOptions se gli viene fornito un argomento e restituisce lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.
- L'impostazione appartiene a runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.
- Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.
- Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.
- CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge o salva la maschera dei parametri locali LOS runtime.

Integer - state.LosOptions dopo l'eventuale registrazione. Si tratta di un codice/maschera di parametro, non di Boolean e non frutto di un controllo di visibilità.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.

Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Un raggio di lunghezza non zero legge solo _world.Map/World.Map caricata: CheckWorldStep richiede WorldNum == _world.MapIndex e un Player.Pathfinder vivo. Nessun altro facet viene caricato/interrogato; mappa/giocatore/pathfinder assente o passo indisponibile: 0. X/Y uguali saltano il ciclo: X/Y in 0..65535, WorldNum in 0..255 e abs(Zfrom-Zto)<=20 danno 1 anche senza mappa o con un altro numero. Non prova geometria/raggiungibilità. È un controllo locale, non la decisione LOS del server.

CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CheckWorldStep`.

#### 4. CheckLosCell

Il byte basso (value & 0xFF) sceglie l’algoritmo 1..4; altri valori usano 3 in CheckLosCell. 1/2 bloccano Wall e Impassable, 3 anche NoShoot, mentre 4 abilita NoShoot solo con 0x200 e salta ostacoli Window solo con 0x400. Il bit 0x100 controlla anche entrambe le celle laterali di ogni passo diagonale, per qualsiasi algoritmo. value=0 disattiva i controlli aggiuntivi CheckLosCell/diagonali, ma restano BadLocations e CheckWorldStep. 4+0x100+0x200+0x400 sceglie custom con tutti i tre bit; il setter conserva l’Integer originale, non un algoritmo normalizzato.

CheckLosCell scorre Land/Static/Multi/Item caricati nella cella. Impassable Land blocca con abs(rayZ-land.Z)<=20. I flag Static/Multi/Item valgono in tile.Z-2 .. tile.Z+max(1,Height)+2; Window consentito in custom viene saltato prima di Wall/Impassable/NoShoot. Il raggio X/Y usa Bresenham, massimo 4096 passi; Z segue le superfici CheckWorldStep, non l’interpolazione verso Zto, con tolleranza finale 20.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CheckLosCell`.

L'impostazione appartiene a runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge o salva la maschera dei parametri locali LOS runtime.
#
# Integer - state.LosOptions dopo l'eventuale registrazione. Questo è un codice/maschera di parametro, non Boolean e non
# risultato del controllo di visibilità.

Sub Main()
    # Legge o salva la maschera dei parametri locali LOS runtime.

    # Legge o salva la maschera dei parametri locali LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge o salva la maschera dei parametri locali LOS runtime.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge o salva la maschera dei parametri locali LOS runtime.
#
# Integer - state.LosOptions dopo l'eventuale registrazione. Questo è un codice/maschera di parametro, non Boolean e non
# risultato del controllo di visibilità.

Sub Main()
    # ExecuteClientApiCompatibility assegna state.LosOptions dato un argomento e restituisce
    # questo è lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.

    # ExecuteClientApiCompatibility assegna state.LosOptions se gli viene fornito un argomento e restituisce lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility assegna state.LosOptions se gli viene fornito un argomento e restituisce lo stesso campo. La chiamata non esegue CheckLOS e non controlla i muri.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge o salva la maschera dei parametri locali LOS runtime.
#
# Integer - state.LosOptions dopo l'eventuale registrazione. Questo è un codice/maschera di parametro, non Boolean e non
# risultato del controllo di visibilità.

Sub Main()
    # L'impostazione appartiene a runtime. Non garantisce la visibilità del server e non è un metodo
    # muoversi attraverso gli ostacoli.

    # L'impostazione appartiene a runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'impostazione appartiene a runtime. Non garantisce la visibilità del server e non è un modo per superare gli ostacoli.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
