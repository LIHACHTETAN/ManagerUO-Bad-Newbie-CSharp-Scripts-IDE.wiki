# UO.ClientPrintEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.

## Sintassi esatta

```text
UO.ClientPrintEx(SenderID:Any, Color:Any, Font:Any, Text:Any) -> Unit
```

## Parametri

- `SenderID` — Serial dell’oggetto, non graphic/type o coordinate. UO.CharPrint con tre argomenti risolve anche self, lasttarget e nomi di oggetti salvati. SenderID di UO.ClientPrintEx richiede un numero, per esempio UO.Hex2Int(UO.GetSerial("self")); non risolve alias testuali.
- `Color` — Hue UO, non RGB. Usa i 16 bit meno significativi, per esempio 0x0044. -1 diventa 0xFFFF, non «qualsiasi colore». ConColor non viene usato.
- `Font` — Indice del font UO, non punti tipografici o nome Windows. Limitato a 0..255; i font disponibili dipendono dai file del gioco. Gli esempi usano 3.
- `Text` — Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

## Restituisce

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

## Comportamento

- L’oggetto deve esistere nel mondo caricato e non essere distrutto. Testo vuoto o bersaglio assente non vengono disegnati. Il comando non carica oggetti dal server. Server e altri giocatori non ricevono la scritta. Senza finestra grafica non è visibile nel mondo; per la diagnostica usa il registro di sistema del gestore.
- UO.CharPrint(color, msg) sceglie il tuo personaggio; UO.CharPrint(id, color, msg) l’oggetto indicato. Entrambi usano font 3. UO.ClientPrintEx richiede SenderID, Color, Font, Text, tutti e quattro.
- Indice del font UO, non punti tipografici o nome Windows. Limitato a 0..255; i font disponibili dipendono dai file del gioco. Gli esempi usano 3.
- GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.
- [UO.Print](API-UO-Print-it) · [UO.CharPrint](API-UO-CharPrint-it) · [UO.ClientPrintEx](API-UO-ClientPrintEx-it) · [UO.AddToSystemJournalEx](API-UO-AddToSystemJournalEx-it)

### Funzioni interne: dalla chiamata al risultato

Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.

#### 1. ExecuteClientApiCompatibility

Serial dell’oggetto, non graphic/type o coordinate. UO.CharPrint con tre argomenti risolve anche self, lasttarget e nomi di oggetti salvati. SenderID di UO.ClientPrintEx richiede un numero, per esempio UO.Hex2Int(UO.GetSerial("self")); non risolve alias testuali.

UO.CharPrint(color, msg) sceglie il tuo personaggio; UO.CharPrint(id, color, msg) l’oggetto indicato. Entrambi usano font 3. UO.ClientPrintEx richiede SenderID, Color, Font, Text, tutti e quattro.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. CharPrintEx

Hue UO, non RGB. Usa i 16 bit meno significativi, per esempio 0x0044. -1 diventa 0xFFFF, non «qualsiasi colore». ConColor non viene usato. Indice del font UO, non punti tipografici o nome Windows. Limitato a 0..255; i font disponibili dipendono dai file del gioco. Gli esempi usano 3.

L’oggetto deve esistere nel mondo caricato e non essere distrutto. Testo vuoto o bersaglio assente non vengono disegnati. Il comando non carica oggetti dal server. Server e altri giocatori non ricevono la scritta. Senza finestra grafica non è visibile nel mondo; per la diagnostica usa il registro di sistema del gestore.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CharPrintEx`.

#### 3. Print

Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `Print`.




## Esempi

### UO.ClientPrintEx — 1

```vb
# UO.ClientPrintEx — 1
#
# Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o
# avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # La forma breve scrive Ready sopra di te. ClientPrintEx ottiene il serial con
    # UO.Hex2Int(UO.GetSerial("self")) e indica font 3. Non attiva una modalità di gioco.
    # GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto
    # con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

    UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma breve scrive Ready sopra di te. ClientPrintEx ottiene il serial con UO.Hex2Int(UO.GetSerial("self")) e indica font 3. Non attiva una modalità di gioco.
- GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

### UO.ClientPrintEx — 2

```vb
# UO.ClientPrintEx — 2
#
# Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o
# avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # target è il serial dell’ultimo bersaglio. Zero significa che qui non c’è nulla da etichettare.
    # Selected target è solo una didascalia locale, senza attacco né risposta al cursore del server.
    # GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto
    # con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

    VAR target = UO.Hex2Int(UO.GetSerial("lasttarget"))
    IF target <> 0 THEN
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target è il serial dell’ultimo bersaglio. Zero significa che qui non c’è nulla da etichettare. Selected target è solo una didascalia locale, senza attacco né risposta al cursore del server.
- GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

### UO.ClientPrintEx — 3

```vb
# UO.ClientPrintEx — 3
#
# Mostra una scritta visibile solo a te sopra un oggetto caricato, per indicare un bersaglio o
# avvisare il personaggio. Non è parlato né un messaggio in basso nella finestra.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # ShowWeightWarning è definita interamente sotto. Confronta il peso con un limite positivo noto
    # e avvisa sopra il personaggio solo in sovraccarico. Non getta oggetti; CStr converte il peso
    # in testo.
    # GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto
    # con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

    ShowWeightWarning(UO.Weight(), UO.MaxWeight())
END SUB

SUB ShowWeightWarning(weight, maximum)
    IF maximum > 0 AND weight >= maximum THEN
        UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + CStr(weight))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ShowWeightWarning è definita interamente sotto. Confronta il peso con un limite positivo noto e avvisa sopra il personaggio solo in sovraccarico. Non getta oggetti; CStr converte il peso in testo.
- GetSerial restituisce testo esadecimale. Hex2Int lo converte in Integer prima del confronto con 0 numerico. Non confrontare direttamente la stringa "0x00000000" con l’intero 0.

---

[ru](API-UO-ClientPrintEx) · [en](API-UO-ClientPrintEx-en) · [uk](API-UO-ClientPrintEx-uk) · [de](API-UO-ClientPrintEx-de) · [fr](API-UO-ClientPrintEx-fr) · [it](API-UO-ClientPrintEx-it) · [es](API-UO-ClientPrintEx-es) · [zh-tw](API-UO-ClientPrintEx-zh-tw) · [ja](API-UO-ClientPrintEx-ja) · [ko](API-UO-ClientPrintEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
