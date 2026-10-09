# UO.AddToSystemJournalEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Scrive una riga locale nella finestra e nel registro con una resa approssimata della formattazione richiesta, utile a distinguere i messaggi diagnostici.

## Sintassi esatta

```text
UO.AddToSystemJournalEx(Text:Any, TextColor:Any, BGColor:Any, FontSize:Any, FontName:Any) -> Unit
```

## Parametri

- `Text` — Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.
- `TextColor` — RGB del testo in formato 0xRRGGBB, non hue UO. Alpha viene ignorato. 0xFF8800 è arancione; il motore trova il colore più vicino nella tavolozza UO.
- `BGColor` — Negativo usa lo sfondo predefinito, altrimenti RGB 0xRRGGBB. La richiesta viene registrata nell’output IDE, ma non viene disegnato un rettangolo colorato dietro la riga di gioco.
- `FontSize` — Dimensione richiesta in punti: <= 0 diventa 10, poi si applica 4..72. L’indice UO è la divisione intera (dimensione + 1) / 3, non una dimensione desktop esatta.
- `FontName` — Nome del font registrato nei dettagli IDE. Gli spazi esterni vengono rimossi; vuoto significa Consolas. Non carica font Windows arbitrari nella finestra di gioco.

## Restituisce

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

## Comportamento

- Tutti i cinque argomenti sono obbligatori: Text, TextColor, BGColor, FontSize, FontName. Testo locale, dettagli di formattazione aggiuntivi nell’IDE. Sfondo e nome sono metadati, non garanzie di resa esatta. ConColor non sostituisce il RGB esplicito.
- La riga appare in basso a sinistra nel gioco e nel diario locale, con una copia nell’output IDE. Nel diario unificato del gestore abilitare i messaggi degli script (script), disponibili anche senza finestra di gioco. Il filtro dei messaggi di sistema del server (system) non seleziona queste voci. Non invia pacchetti di parlato. Per il testo sopra la testa usare UO.CharPrint.
- [UO.Print](API-UO-Print-it) · [UO.CharPrint](API-UO-CharPrint-it) · [UO.ClientPrintEx](API-UO-ClientPrintEx-it) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-it)

### Funzioni interne: dalla chiamata al risultato

Scrive una riga locale nella finestra e nel registro con una resa approssimata della formattazione richiesta, utile a distinguere i messaggi diagnostici.

#### 1. ExecuteClientApiCompatibility

Tutti i cinque argomenti sono obbligatori: Text, TextColor, BGColor, FontSize, FontName. Testo locale, dettagli di formattazione aggiuntivi nell’IDE. Sfondo e nome sono metadati, non garanzie di resa esatta. ConColor non sostituisce il RGB esplicito.

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. PrintFormattedJournal

RGB del testo in formato 0xRRGGBB, non hue UO. Alpha viene ignorato. 0xFF8800 è arancione; il motore trova il colore più vicino nella tavolozza UO. Negativo usa lo sfondo predefinito, altrimenti RGB 0xRRGGBB. La richiesta viene registrata nell’output IDE, ma non viene disegnato un rettangolo colorato dietro la riga di gioco. Dimensione richiesta in punti: <= 0 diventa 10, poi si applica 4..72. L’indice UO è la divisione intera (dimensione + 1) / 3, non una dimensione desktop esatta. Nome del font registrato nei dettagli IDE. Gli spazi esterni vengono rimossi; vuoto significa Consolas. Non carica font Windows arbitrari nella finestra di gioco.

Tutti i cinque argomenti sono obbligatori: Text, TextColor, BGColor, FontSize, FontName. Testo locale, dettagli di formattazione aggiuntivi nell’IDE. Sfondo e nome sono metadati, non garanzie di resa esatta. ConColor non sostituisce il RGB esplicito.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `PrintFormattedJournal`.

#### 3. Print

Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

Scrive una riga locale nella finestra e nel registro con una resa approssimata della formattazione richiesta, utile a distinguere i messaggi diagnostici.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `Print`.




## Esempi

### UO.AddToSystemJournalEx — 1

```vb
# UO.AddToSystemJournalEx — 1
#
# Scrive una riga locale nella finestra e nel registro con una resa approssimata della
# formattazione richiesta, utile a distinguere i messaggi diagnostici.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # Arancione, sfondo predefinito -1, dimensione 12: indice UO 4. Consolas compare nei dettagli
    # IDE. La tavolozza può differire dal RGB esatto.

    UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Arancione, sfondo predefinito -1, dimensione 12: indice UO 4. Consolas compare nei dettagli IDE. La tavolozza può differire dal RGB esatto.

### UO.AddToSystemJournalEx — 2

```vb
# UO.AddToSystemJournalEx — 2
#
# Scrive una riga locale nella finestra e nel registro con una resa approssimata della
# formattazione richiesta, utile a distinguere i messaggi diagnostici.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # BGColor 0x112233 registra una richiesta di sfondo nell’IDE. FontSize=0 usa 10 e FontName vuoto
    # diventa Consolas. Il parametro non colora lo sfondo del gioco.

    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- BGColor 0x112233 registra una richiesta di sfondo nell’IDE. FontSize=0 usa 10 e FontName vuoto diventa Consolas. Il parametro non colora lo sfondo del gioco.

### UO.AddToSystemJournalEx — 3

```vb
# UO.AddToSystemJournalEx — 3
#
# Scrive una riga locale nella finestra e nel registro con una resa approssimata della
# formattazione richiesta, utile a distinguere i messaggi diagnostici.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # ReportCount è interamente definita. Segnala solo cambiamenti, verdi per aumenti e rossi per
    # diminuzioni. Restituisce il nuovo conteggio per il confronto seguente; il risultato è di
    # ReportCount, non di AddToSystemJournalEx.

    VAR previous = 10
    previous = ReportCount(previous, 12)
END SUB

SUB ReportCount(previous, current)
    IF previous <> current THEN
        VAR textColor = 0xCC3333
        IF current > previous THEN
            textColor = 0x33AA66
        END IF
        UO.AddToSystemJournalEx("Count: " + CStr(current), textColor, -1, 10, "Consolas")
    END IF
    RETURN current
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReportCount è interamente definita. Segnala solo cambiamenti, verdi per aumenti e rossi per diminuzioni. Restituisce il nuovo conteggio per il confronto seguente; il risultato è di ReportCount, non di AddToSystemJournalEx.

---

[ru](API-UO-AddToSystemJournalEx) · [en](API-UO-AddToSystemJournalEx-en) · [uk](API-UO-AddToSystemJournalEx-uk) · [de](API-UO-AddToSystemJournalEx-de) · [fr](API-UO-AddToSystemJournalEx-fr) · [it](API-UO-AddToSystemJournalEx-it) · [es](API-UO-AddToSystemJournalEx-es) · [zh-tw](API-UO-AddToSystemJournalEx-zh-tw) · [ja](API-UO-AddToSystemJournalEx-ja) · [ko](API-UO-AddToSystemJournalEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
