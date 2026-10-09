# UO.Timer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il tempo trascorso del runtime in decimi di secondo per ritardi locali e marcature delle azioni.

## Sintassi esatta

```text
UO.Timer() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer 0..2147483647; un’unità = 100 ms. 399 ms producono 3. Una lettura temporale, non Boolean o recupero residuo.

## Comportamento

- Nessun parametro o forma con argomenti. Le parentesi vuote leggono soltanto l’orologio: nessuna attesa, avvio di timer o invio di pacchetti.
- L’origine appartiene a questa istanza del runtime. Una nuova procedura avviata può avere un nuovo orologio. Non confrontare esecuzioni diverse né salvare i valori come date assolute. Il tempo reale avanza durante WAIT e la pausa dello script.
- UO.Timer(): decimi di secondo; Now(): millisecondi; Timer(): secondi Decimal. Usare la stessa funzione per entrambe le letture. La semantica differisce dalle funzioni omonime di Visual Basic.
- Le frazioni di decimo sono troncate. Dopo circa 2485.5 giorni il valore resta a 2147483647 senza traboccare.
- È il proprio ritardo, non il recupero server di un’abilità o magia né una conferma di successo. Non aggira limiti server su movimento o script.

### Funzioni interne: dalla chiamata al risultato

Fasi interne C# effettive. Le funzioni ausiliarie degli esempi sono definite per intero e non sono comandi aggiuntivi del runtime.

#### 1. Timer

floor(max(0, min(2147483647, millisecondi / 100))).

Integer 0..2147483647; un’unità = 100 ms. 399 ms producono 3. Una lettura temporale, non Boolean o recupero residuo.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

Il costruttore RealTimeSource avvia una Stopwatch. get_SinceStart restituisce il tempo monotono trascorso, indipendente dalle modifiche all’orologio di calendario del PC. `external/InjectionScript/src/InjectionScript/Runtime/RealTimeSource.cs`. L’origine appartiene a questa istanza del runtime. Una nuova procedura avviata può avere un nuovo orologio. Non confrontare esecuzioni diverse né salvare i valori come date assolute. Il tempo reale avanza durante WAIT e la pausa dello script.


## Esempi

### Misurare la durata di un’operazione

```vb
# Misurare la durata di un’operazione
#
# Legge il tempo trascorso del runtime in decimi di secondo per ritardi locali e marcature delle
# azioni.
#
# Integer 0..2147483647; un’unità = 100 ms. 399 ms producono 3. Una lettura temporale, non
# Boolean o recupero residuo.

SUB Main()
    # WAIT(250) richiede 250 ms; il ritardo reale può essere maggiore. Dividere la differenza delle
    # letture per 10.0 per ottenere secondi. UO.Timer ha risoluzione di 100 ms.

    VAR started = UO.Timer()
    WAIT(250)
    VAR elapsed = UO.Timer() - started
    VAR seconds = elapsed / 10.0
    UO.Print("Elapsed seconds: " + CStr(seconds))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT(250) richiede 250 ms; il ritardo reale può essere maggiore. Dividere la differenza delle letture per 10.0 per ottenere secondi. UO.Timer ha risoluzione di 100 ms.

### Attendere al massimo circa tre secondi un cursore già richiesto

```vb
# Attendere al massimo circa tre secondi un cursore già richiesto
#
# Legge il tempo trascorso del runtime in decimi di secondo per ritardi locali e marcature delle
# azioni.
#
# Integer 0..2147483647; un’unità = 100 ms. 399 ms producono 3. Una lettura temporale, non
# Boolean o recupero residuo.

SUB Main()
    # Il limite 30 usa le unità di questa funzione. WAIT(50) cede l’esecuzione tra controlli.
    # UO.Targeting controlla il cursore; l’esempio non lancia magie né seleziona un bersaglio. Se il
    # cursore non appare, il ciclo termina.
    # Il controllo aggiuntivo del limite termina l’attesa anche quando il contatore Integer è
    # saturo. Lo stato finale del cursore viene riletto e può cambiare tra le letture.

    VAR started = UO.Timer()
    WHILE UO.Timer() - started < 30 AND NOT UO.Targeting()
        IF UO.Timer() >= 2147483647 THEN
            EXIT WHILE
        END IF
        WAIT(50)
    WEND
    IF UO.Targeting() THEN
        UO.Print("Target cursor available")
    ELSE
        UO.Print("Target wait ended")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il limite 30 usa le unità di questa funzione. WAIT(50) cede l’esecuzione tra controlli. UO.Targeting controlla il cursore; l’esempio non lancia magie né seleziona un bersaglio. Se il cursore non appare, il ciclo termina.
- Il controllo aggiuntivo del limite termina l’attesa anche quando il contatore Integer è saturo. Lo stato finale del cursore viene riletto e può cambiare tra le letture.

### Un intervallo riutilizzabile tra tentativi

```vb
# Un intervallo riutilizzabile tra tentativi
#
# Legge il tempo trascorso del runtime in decimi di secondo per ritardi locali e marcature delle
# azioni.
#
# Integer 0..2147483647; un’unità = 100 ms. 399 ms producono 3. Una lettura temporale, non
# Boolean o recupero residuo.

# manual-check: clock-interval integer
SUB Main()
    # IntervalPassed(started,current,interval) è definita sotto Main. interval=5 rappresenta mezzo
    # secondo. Intervalli negativi, orologio invertito e limite Integer restituiscono FALSE; la
    # soglia dell’intervallo è inclusa.
    # È il proprio ritardo, non il recupero server di un’abilità o magia né una conferma di
    # successo. Non aggira limiti server su movimento o script.

    VAR started = UO.Timer()
    WAIT(500)
    VAR ready = IntervalPassed(started, UO.Timer(), 5)
    IF ready THEN
        UO.Print("Local retry interval passed")
    END IF
END SUB

FUNCTION IntervalPassed(started, current, interval)
    IF interval < 0 OR current < started THEN
        RETURN FALSE
    END IF
    IF current >= 2147483647 THEN
        RETURN FALSE
    END IF
    RETURN current - started >= interval
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- IntervalPassed(started,current,interval) è definita sotto Main. interval=5 rappresenta mezzo secondo. Intervalli negativi, orologio invertito e limite Integer restituiscono FALSE; la soglia dell’intervallo è inclusa.
- È il proprio ritardo, non il recupero server di un’abilità o magia né una conferma di successo. Non aggira limiti server su movimento o script.

---

[ru](API-UO-Timer) · [en](API-UO-Timer-en) · [uk](API-UO-Timer-uk) · [de](API-UO-Timer-de) · [fr](API-UO-Timer-fr) · [it](API-UO-Timer-it) · [es](API-UO-Timer-es) · [zh-tw](API-UO-Timer-zh-tw) · [ja](API-UO-Timer-ja) · [ko](API-UO-Timer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
