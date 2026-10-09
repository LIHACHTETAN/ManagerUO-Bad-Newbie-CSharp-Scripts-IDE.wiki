# UO.Time

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l’ora locale del PC come HHMMSS per selezionare fasce orarie, non misurare durate.

## Sintassi esatta

```text
UO.Time() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0. Zero è un’ora valida, non errore o indicatore FALSE.

## Comportamento

- Nessun parametro o forma con argomenti. Le parentesi vuote leggono soltanto l’orologio: nessuna attesa, avvio di timer o invio di pacchetti.
- RealTimeSource.Now legge DateTime.Now: data/ora locale del PC, non UTC, ora dello shard o del gioco. Fuso, ora legale e modifiche manuali hanno effetto. Ogni chiamata cattura un istante distinto.
- Nessuno zero iniziale conservato e nessun millisecondo. 13:00:00 meno 12:59:59 dà numericamente 4041, anche se è passato un secondo. A mezzanotte il valore torna zero.
- Non sottrarre codici di calendario per misurare ritardi. Usare due letture Timer() della stessa esecuzione. L’orologio di calendario può arretrare.

### Funzioni interne: dalla chiamata al risultato

Fasi interne C# effettive. Le funzioni ausiliarie degli esempi sono definite per intero e non sono comandi aggiuntivi del runtime.

#### 1. Time

Time legge timeSource.Now una volta e calcola Hour * 10000 + Minute * 100 + Second.

Integer HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0. Zero è un’ora valida, non errore o indicatore FALSE.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Time`.

RealTimeSource.Now legge DateTime.Now: data/ora locale del PC, non UTC, ora dello shard o del gioco. Fuso, ora legale e modifiche manuali hanno effetto. Ogni chiamata cattura un istante distinto. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Nessuno zero iniziale conservato e nessun millisecondo. 13:00:00 meno 12:59:59 dà numericamente 4041, anche se è passato un secondo. A mezzanotte il valore torna zero.


## Esempi

### Mostrare i campi dell’ora separati

```vb
# Mostrare i campi dell’ora separati
#
# Legge l’ora locale del PC come HHMMSS per selezionare fasce orarie, non misurare durate.
#
# Integer HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0.
# Zero è un’ora valida, non errore o indicatore FALSE.

SUB Main()
    # stamp viene letto una volta. Int(stamp/10000) dà le ore; Int(stamp/100) MOD 100 i minuti; MOD
    # 100 i secondi. La visualizzazione semplice non aggiunge zeri iniziali.

    VAR stamp = UO.Time()
    VAR hour = Int(stamp / 10000)
    VAR minute = Int(stamp / 100) MOD 100
    VAR second = stamp MOD 100
    UO.Print(CStr(hour) + ":" + CStr(minute) + ":" + CStr(second))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- stamp viene letto una volta. Int(stamp/10000) dà le ore; Int(stamp/100) MOD 100 i minuti; MOD 100 i secondi. La visualizzazione semplice non aggiunge zeri iniziali.

### Consentire una sessione solo di sera

```vb
# Consentire una sessione solo di sera
#
# Legge l’ora locale del PC come HHMMSS per selezionare fasce orarie, non misurare durate.
#
# Integer HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0.
# Zero è un’ora valida, non errore o indicatore FALSE.

SUB Main()
    # 180000 significa 18:00:00 incluso; 220000 significa 22:00:00 escluso. Una lettura decide se
    # Main continua. Non registra un calendario né avvia automaticamente una sessione.

    VAR stamp = UO.Time()
    IF stamp >= 180000 AND stamp < 220000 THEN
        UO.Print("Evening batch permitted by local schedule")
    ELSE
        UO.Print("Outside the local schedule")
        RETURN
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 180000 significa 18:00:00 incluso; 220000 significa 22:00:00 escluso. Una lettura decide se Main continua. Non registra un calendario né avvia automaticamente una sessione.

### Gestire una fascia che attraversa mezzanotte

```vb
# Gestire una fascia che attraversa mezzanotte
#
# Legge l’ora locale del PC come HHMMSS per selezionare fasce orarie, non misurare durate.
#
# Integer HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0.
# Zero è un’ora valida, non errore o indicatore FALSE.

# manual-check: calendar-window
SUB Main()
    # ClockInWindow(stamp,first,last) riceve HHMMSS validi. 230000..20000 significa dalle 23:00
    # incluse alle 02:00 escluse; OR gestisce mezzanotte. Limiti uguali indicano una fascia vuota.
    # Main termina nel periodo tranquillo; la funzione è interamente inclusa.

    IF ClockInWindow(UO.Time(), 230000, 20000) THEN
        UO.Print("Local quiet period; do not start a new batch")
        RETURN
    END IF
    UO.Print("Outside the local quiet period")
END SUB

FUNCTION ClockInWindow(stamp, first, last)
    IF first = last THEN
        RETURN FALSE
    END IF
    IF first < last THEN
        RETURN stamp >= first AND stamp < last
    END IF
    RETURN stamp >= first OR stamp < last
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClockInWindow(stamp,first,last) riceve HHMMSS validi. 230000..20000 significa dalle 23:00 incluse alle 02:00 escluse; OR gestisce mezzanotte. Limiti uguali indicano una fascia vuota. Main termina nel periodo tranquillo; la funzione è interamente inclusa.

---

[ru](API-UO-Time) · [en](API-UO-Time-en) · [uk](API-UO-Time-uk) · [de](API-UO-Time-de) · [fr](API-UO-Time-fr) · [it](API-UO-Time-it) · [es](API-UO-Time-es) · [zh-tw](API-UO-Time-zh-tw) · [ja](API-UO-Time-ja) · [ko](API-UO-Time-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
