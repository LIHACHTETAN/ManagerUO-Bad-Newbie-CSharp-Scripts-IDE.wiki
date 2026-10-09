# UO.ColorPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra un messaggio locale sullo stato dello script o su una condizione di arresto. Lo vedi tu, non gli altri giocatori.

## Sintassi esatta

```text
UO.ColorPrint(color:Any, msg:Any) -> Unit
```

## Parametri

- `msg` — Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.
- `color` — Hue UO, non RGB. Numero o stringa esadecimale; vengono usati i 16 bit meno significativi. Non è un graphic/type. Gli esempi scelgono 0x0044. Senza colore si usa hue 0x03B2. UO.Print(text, color) riceve prima il testo; UO.ColorPrint(color, text) prima il colore.

## Restituisce

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

## Comportamento

- La riga appare in basso a sinistra nel gioco e nel diario locale, con una copia nell’output IDE. Nel diario unificato del gestore abilitare i messaggi degli script (script), disponibili anche senza finestra di gioco. Il filtro dei messaggi di sistema del server (system) non seleziona queste voci. Non invia pacchetti di parlato. Per il testo sopra la testa usare UO.CharPrint.
- La stampa aggiunge essa stessa voci al diario. Salvare il risultato della ricerca o l’ultima riga prima della diagnostica. Nei cicli veloci segnalare i cambiamenti, non ogni iterazione.
- Senza colore si usa hue 0x03B2. UO.Print(text, color) riceve prima il testo; UO.ColorPrint(color, text) prima il colore.
- [UO.Print](API-UO-Print-it) · [UO.CharPrint](API-UO-CharPrint-it) · [UO.Say](API-UO-Say-it) · [UO.ConColor](API-UO-ConColor-it)

### Funzioni interne: dalla chiamata al risultato

La riga appare in basso a sinistra nel gioco e nel diario locale, con una copia nell’output IDE. Nel diario unificato del gestore abilitare i messaggi degli script (script), disponibili anche senza finestra di gioco. Il filtro dei messaggi di sistema del server (system) non seleziona queste voci. Non invia pacchetti di parlato. Per il testo sopra la testa usare UO.CharPrint.

#### 1. ColorPrint

Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

Senza colore si usa hue 0x03B2. UO.Print(text, color) riceve prima il testo; UO.ColorPrint(color, text) prima il colore.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ColorPrint`.

#### 2. PrintClientMessage

Mostra un messaggio locale sullo stato dello script o su una condizione di arresto. Lo vedi tu, non gli altri giocatori.

La riga appare in basso a sinistra nel gioco e nel diario locale, con una copia nell’output IDE. Nel diario unificato del gestore abilitare i messaggi degli script (script), disponibili anche senza finestra di gioco. Il filtro dei messaggi di sistema del server (system) non seleziona queste voci. Non invia pacchetti di parlato. Per il testo sopra la testa usare UO.CharPrint.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PrintClientMessage`.

#### 3. Print

La stampa aggiunge essa stessa voci al diario. Salvare il risultato della ricerca o l’ultima riga prima della diagnostica. Nei cicli veloci segnalare i cambiamenti, non ogni iterazione.

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `Print`.




## Esempi

### Riepilogo avanzamento

```vb
# Riepilogo avanzamento
#
# Mostra un messaggio locale sullo stato dello script o su una condizione di arresto. Lo vedi
# tu, non gli altri giocatori.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # processed=12 è un conteggio dimostrativo di oggetti già elaborati. CStr lo converte in testo.
    # L’esempio riporta solo il numero, senza spostare oggetti.

    VAR processed = 12
    UO.ColorPrint(0x0044, "Processed item entries: " + CStr(processed))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- processed=12 è un conteggio dimostrativo di oggetti già elaborati. CStr lo converte in testo. L’esempio riporta solo il numero, senza spostare oggetti.

### Avviso di sovrappeso

```vb
# Avviso di sovrappeso
#
# Mostra un messaggio locale sullo stato dello script o su una condizione di arresto. Lo vedi
# tu, non gli altri giocatori.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # Legge peso e limite. Un massimo zero o sconosciuto non indica sovrappeso. Se weight >=
    # maximum, stampa una riga e termina Main; nessun oggetto viene lasciato a terra.

    VAR weight = UO.Weight()
    VAR maximum = UO.MaxWeight()
    IF maximum > 0 AND weight >= maximum THEN
        UO.ColorPrint(0x0044, "Too heavy: " + CStr(weight) + "/" + CStr(maximum))
        RETURN
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge peso e limite. Un massimo zero o sconosciuto non indica sovrappeso. Se weight >= maximum, stampa una riga e termina Main; nessun oggetto viene lasciato a terra.

### Segnalare solo un cambio di peso

```vb
# Segnalare solo un cambio di peso
#
# Mostra un messaggio locale sullo stato dello script o su una condizione di arresto. Lo vedi
# tu, non gli altri giocatori.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # Main salva il peso, attende 1000 millisecondi e chiama ReportWeight, definito interamente.
    # L’ausilio stampa solo quando il peso cambia e restituisce il nuovo peso. Non crea un ciclo
    # infinito.

    VAR previous = UO.Weight()
    UO.Wait(1000)
    previous = ReportWeight(previous, UO.Weight())
END SUB

SUB ReportWeight(previous, current)
    IF previous <> current THEN
        UO.ColorPrint(0x0044, "Weight changed: " + CStr(current))
    END IF
    RETURN current
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Main salva il peso, attende 1000 millisecondi e chiama ReportWeight, definito interamente. L’ausilio stampa solo quando il peso cambia e restituisce il nuovo peso. Non crea un ciclo infinito.

---

[ru](API-UO-ColorPrint) · [en](API-UO-ColorPrint-en) · [uk](API-UO-ColorPrint-uk) · [de](API-UO-ColorPrint-de) · [fr](API-UO-ColorPrint-fr) · [it](API-UO-ColorPrint-it) · [es](API-UO-ColorPrint-es) · [zh-tw](API-UO-ColorPrint-zh-tw) · [ja](API-UO-ColorPrint-ja) · [ko](API-UO-ColorPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
