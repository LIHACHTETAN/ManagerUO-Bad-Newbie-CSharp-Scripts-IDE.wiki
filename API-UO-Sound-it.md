# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Riproduce l'audio di ID dalle risorse client.

## Sintassi esatta

```text
UO.Sound(soundId:Any) -> Unit
```

## Parametri

- `soundId` — Integer ID risorse sonore UO; non il percorso per WAV e non duration.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.
- Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Riproduce l'audio di ID dalle risorse client.

ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.

Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PlaySound`.

#### 3. RequireGameView

Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequireGameView`.

Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Riproduce l'audio di ID dalle risorse client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Riproduce l'audio di ID dalle risorse client.

    # Riproduce l'audio di ID dalle risorse client.
    UO.Sound(0x0040)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Riproduce l'audio di ID dalle risorse client.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Riproduce l'audio di ID dalle risorse client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama bridge.PlaySound, dove
    # RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.

    # ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama bridge.PlaySound, dove RequireGameView("PlaySound").Audio.PlaySound(sound) viene eseguito nel thread del gioco.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Riproduce l'audio di ID dalle risorse client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata;
    # Questo comando Unit non restituisce un risultato di riproduzione. Per l'utilizzo di un file locale
    # PlayWav.

    # Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede una finestra grafica aperta con audio. Un errore GUI mancante può terminare la chiamata; Questo comando Unit non restituisce un risultato di riproduzione. Per un file locale utilizzare PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
