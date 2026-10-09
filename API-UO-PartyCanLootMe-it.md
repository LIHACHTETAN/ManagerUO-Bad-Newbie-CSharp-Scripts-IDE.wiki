# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.

## Sintassi esatta

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Parametri

- `Value` — 0 si spegne; qualsiasi numero intero diverso da zero include.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled). Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.
- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.

PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled). Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled). Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PartyCanLoot`.

Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.

    # Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
    UO.PartyCanLootMe(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled).
    # Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.

    # PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled). Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.
    UO.PartyCanLootMe(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- PartyCanLoot imposta localmente Party.CanLoot e chiama RequestPartyLootState(enabled). Value diverso da zero si accende, 0 si spegne. Il server controlla ancora le regole.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cambia se i membri del gruppo possono rimuovere oggetti da un cadavere.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; attesa incorporata
    # nessuna conferma.

    # Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode viene passato come argomento separato
    UO.PartyCanLootMe(mode)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge invia una richiesta sul flusso del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
