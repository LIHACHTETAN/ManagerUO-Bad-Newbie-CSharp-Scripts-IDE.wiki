# UO.Date

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la data locale del PC come YYMMDD per etichettare una sessione giornaliera o rilevare il cambio di data.

## Sintassi esatta

```text
UO.Date() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer YYMMDD: 2026-09-30 -> 260930. Nessun separatore o zero iniziale conservato. Non durata, timestamp Unix o TRUE/FALSE.

## Comportamento

- Nessun parametro o forma con argomenti. Le parentesi vuote leggono soltanto l’orologio: nessuna attesa, avvio di timer o invio di pacchetti.
- RealTimeSource.Now legge DateTime.Now: data/ora locale del PC, non UTC, ora dello shard o del gioco. Fuso, ora legale e modifiche manuali hanno effetto. Ogni chiamata cattura un istante distinto.
- Rimangono solo due cifre dell’anno: 2000-01-01 e 2100-01-01 danno 101. I secoli non sono distinguibili. Chiamate separate a Date e Time possono attraversare la mezzanotte.
- Non sottrarre codici di calendario per misurare ritardi. Usare due letture Timer() della stessa esecuzione. L’orologio di calendario può arretrare.

### Funzioni interne: dalla chiamata al risultato

Fasi interne C# effettive. Le funzioni ausiliarie degli esempi sono definite per intero e non sono comandi aggiuntivi del runtime.

#### 1. Date

Date legge timeSource.Now una volta e calcola (Year % 100) * 10000 + Month * 100 + Day.

Integer YYMMDD: 2026-09-30 -> 260930. Nessun separatore o zero iniziale conservato. Non durata, timestamp Unix o TRUE/FALSE.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Date`.

RealTimeSource.Now legge DateTime.Now: data/ora locale del PC, non UTC, ora dello shard o del gioco. Fuso, ora legale e modifiche manuali hanno effetto. Ogni chiamata cattura un istante distinto. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. Rimangono solo due cifre dell’anno: 2000-01-01 e 2100-01-01 danno 101. I secoli non sono distinguibili. Chiamate separate a Date e Time possono attraversare la mezzanotte.


## Esempi

### Etichettare una raccolta giornaliera

```vb
# Etichettare una raccolta giornaliera
#
# Legge la data locale del PC come YYMMDD per etichettare una sessione giornaliera o rilevare il
# cambio di data.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Nessun separatore o zero iniziale conservato. Non
# durata, timestamp Unix o TRUE/FALSE.

SUB Main()
    # La chiamata senza argomenti è salvata una volta; sessionLabel è una stringa come
    # harvest-260930. Print mostra solo l’etichetta: non crea file e non avvia la raccolta.

    VAR dateStamp = UO.Date()
    VAR sessionLabel = "harvest-" + CStr(dateStamp)
    UO.Print(sessionLabel)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti è salvata una volta; sessionLabel è una stringa come harvest-260930. Print mostra solo l’etichetta: non crea file e non avvia la raccolta.

### Terminare la sessione al cambio di giorno locale

```vb
# Terminare la sessione al cambio di giorno locale
#
# Legge la data locale del PC come YYMMDD per etichettare una sessione giornaliera o rilevare il
# cambio di data.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Nessun separatore o zero iniziale conservato. Non
# durata, timestamp Unix o TRUE/FALSE.

SUB Main()
    # originalDate conserva la data iniziale. Timer limita l’osservazione a 60 secondi; WAIT(1000)
    # controlla circa ogni secondo. Il cambio termina Main. Nessuna attesa infinita della mezzanotte
    # o affermazione sul giorno server.

    VAR originalDate = UO.Date()
    VAR started = Timer()
    WHILE Timer() - started < 60.0
        IF UO.Date() <> originalDate THEN
            UO.Print("Local date changed; end this batch")
            RETURN
        END IF
        WAIT(1000)
    WEND
    UO.Print("No date change observed within one minute")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- originalDate conserva la data iniziale. Timer limita l’osservazione a 60 secondi; WAIT(1000) controlla circa ogni secondo. Il cambio termina Main. Nessuna attesa infinita della mezzanotte o affermazione sul giorno server.

### Estrarre anno, mese e giorno

```vb
# Estrarre anno, mese e giorno
#
# Legge la data locale del PC come YYMMDD per etichettare una sessione giornaliera o rilevare il
# cambio di data.
#
# Integer YYMMDD: 2026-09-30 -> 260930. Nessun separatore o zero iniziale conservato. Non
# durata, timestamp Unix o TRUE/FALSE.

# manual-check: calendar-date
SUB Main()
    # MonthPart(stamp) è fornita per intero: divisione arrotondata in basso e MOD 100 estraggono il
    # mese. day contiene le ultime due cifre; shortYear non è l’anno completo. 260930 dà 26, 9, 30.

    VAR stamp = UO.Date()
    VAR month = MonthPart(stamp)
    VAR day = stamp MOD 100
    VAR shortYear = Int(stamp / 10000)
    UO.Print(CStr(shortYear) + "/" + CStr(month) + "/" + CStr(day))
END SUB

FUNCTION MonthPart(stamp)
    RETURN Int(stamp / 100) MOD 100
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- MonthPart(stamp) è fornita per intero: divisione arrotondata in basso e MOD 100 estraggono il mese. day contiene le ultime due cifre; shortYear non è l’anno completo. 260930 dà 26, 9, 30.

---

[ru](API-UO-Date) · [en](API-UO-Date-en) · [uk](API-UO-Date-uk) · [de](API-UO-Date-de) · [fr](API-UO-Date-fr) · [it](API-UO-Date-it) · [es](API-UO-Date-es) · [zh-tw](API-UO-Date-zh-tw) · [ja](API-UO-Date-ja) · [ko](API-UO-Date-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
