# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa la parola Alarm nel log di sistema locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.

## Sintassi esatta

```text
UO.Alarm() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Eseguire su una riga separata. Questo non è Boolean o la conferma che l'utente ha visto il messaggio.

## Comportamento

- Viene registrato solo il modulo UO.Alarm() senza parametri. Per il tuo testo, usa UO.Print(text).
- Il comando non riproduce un suono, non lampeggia un'icona o attiva una finestra. Il messaggio rimane locale: non viene inviato alla chat del gioco.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Seleziona alarm e chiama SystemMessage("Alarm").

SystemMessage invia una stringa al client bridge e restituisce Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Controlla la sintassi di registrazione disponibile: il gestore interno è in grado di leggere l'argomento, ma il formato Alarm(text) non è registrato e non può essere chiamato.


## Esempi

### Segnatelo sul diario

```vb
# Segnatelo sul diario
#
# Stampa la parola Alarm nel log di sistema locale ClassicUO. Utilizzare come nota sul
# verificarsi di una condizione nello script.
#
# Unit - nessun valore. Eseguire su una riga separata. Questo non è Boolean o la conferma che
# l'utente ha visto il messaggio.

SUB Main()
    # Non ci sono parametri; Nel registro di sistema viene visualizzata la parola Alarm.

    # Non ci sono parametri; Nel registro di sistema viene visualizzata la parola Alarm.
    UO.Alarm()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri; Nel registro di sistema viene visualizzata la parola Alarm.

### Avvisa quando la salute è bassa

```vb
# Avvisa quando la salute è bassa
#
# Stampa la parola Alarm nel log di sistema locale ClassicUO. Utilizzare come nota sul
# verificarsi di una condizione nello script.
#
# Unit - nessun valore. Eseguire su una riga separata. Questo non è Boolean o la conferma che
# l'utente ha visto il messaggio.

SUB Main()
    # Alarm non ha un parametro di testo. Life restituisce il numero HP; Print aggiunge una chiara
    # descrizione del motivo.

    # Confrontiamo la salute attuale del personaggio con la soglia 30 HP.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Alarm non ha un parametro di testo. Life restituisce il numero HP; Print aggiunge una chiara descrizione del motivo.

### Contrassegna il risultato della ricerca

```vb
# Contrassegna il risultato della ricerca
#
# Stampa la parola Alarm nel log di sistema locale ClassicUO. Utilizzare come nota sul
# verificarsi di una condizione nello script.
#
# Unit - nessun valore. Eseguire su una riga separata. Questo non è Boolean o la conferma che
# l'utente ha visto il messaggio.

SUB Main()
    # 0x0EED - tipo oro, -1 - qualsiasi colore, backpack - zaino. Alarm viene chiamato solo quando
    # viene trovato serial; Non mettere in loop una chiamata del genere senza indugio.

    # 0x0EED - tipo oro, -1 - qualsiasi colore, backpack - zaino. Alarm viene chiamato solo quando viene trovato serial; Non mettere in loop una chiamata del genere senza indugio.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0EED - tipo oro, -1 - qualsiasi colore, backpack - zaino. Alarm viene chiamato solo quando viene trovato serial; Non mettere in loop una chiamata del genere senza indugio.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
