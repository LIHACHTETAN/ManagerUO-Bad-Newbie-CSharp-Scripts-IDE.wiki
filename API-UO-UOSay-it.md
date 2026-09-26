# UO.UOSay

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Journal](UO-Topic-journal)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia al server il parlato normale del personaggio, per esempio una richiesta al banchiere o un ordine a un animale.

## Sintassi esatta

```text
UO.UOSay(Text:Any) -> Unit
```

## Parametri

- `Text` — Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

## Restituisce

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

## Comportamento

- Richiede un personaggio connesso. Il testo viene inviato come parlato normale senza interpretare il prefisso dei comandi Basic. bank e Shadow follow me sono esempi: adattarli al server e al nome dell’animale. Portata, permessi e reazioni NPC dipendono dal server; la chiamata non attende un gump e non garantisce un’azione.
- Dal protocollo 2.0.0 si usa parlato Unicode, per versioni precedenti ASCII. SayU non forza Unicode sul vecchio protocollo. Senza colore si usa SpeechHue del profilo; anche 0xFFFF in UO.UOSayColor lo seleziona. Il testo non viene eseguito come codice.
- [UO.Print](API-UO-Print) · [UO.CharPrint](API-UO-CharPrint) · [UO.Say](API-UO-Say) · [UO.ConColor](API-UO-ConColor)

### Funzioni interne: dalla chiamata al risultato

Richiede un personaggio connesso. Il testo viene inviato come parlato normale senza interpretare il prefisso dei comandi Basic. bank e Shadow follow me sono esempi: adattarli al server e al nome dell’animale. Portata, permessi e reazioni NPC dipendono dal server; la chiamata non attende un gump e non garantisce un’azione.

#### 1. ExecuteClientApiCompatibility

Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False, un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SendServerSpeech

Invia al server il parlato normale del personaggio, per esempio una richiesta al banchiere o un ordine a un animale.

Richiede un personaggio connesso. Il testo viene inviato come parlato normale senza interpretare il prefisso dei comandi Basic. bank e Shadow follow me sono esempi: adattarli al server e al nome dell’animale. Portata, permessi e reazioni NPC dipendono dal server; la chiamata non attende un gump e non garantisce un’azione.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SendServerSpeech`.

#### 3. Say

Testo del messaggio. Unire i numeri esplicitamente con CStr; nomi e coordinate non vengono sostituiti automaticamente. Le virgolette delimitano la stringa e non vengono inviate.

Dal protocollo 2.0.0 si usa parlato Unicode, per versioni precedenti ASCII. SayU non forza Unicode sul vecchio protocollo. Senza colore si usa SpeechHue del profilo; anche 0xFFFF in UO.UOSayColor lo seleziona. Il testo non viene eseguito come codice.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `Say`.




## Esempi

### Rivolgersi al banchiere

```vb
# Rivolgersi al banchiere
#
# Invia al server il parlato normale del personaggio, per esempio una richiesta al banchiere o
# un ordine a un animale.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # Connected viene controllato prima dell’invio. bank è una frase, non un nome API. Di solito
    # serve un NPC adatto nelle vicinanze; sostituire la frase secondo il server.

    IF UO.Connected() THEN
        UO.UOSay("bank")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Connected viene controllato prima dell’invio. bank è una frase, non un nome API. Di solito serve un NPC adatto nelle vicinanze; sostituire la frase secondo il server.

### Ordinare a un animale per nome

```vb
# Ordinare a un animale per nome
#
# Invia al server il parlato normale del personaggio, per esempio una richiesta al banchiere o
# un ordine a un animale.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # petName è il nome dell’animale, qui Shadow. Produce Shadow follow me, che ordina all’animale
    # di seguirti; UO.Follow invece muove il tuo personaggio.

    VAR petName = "Shadow"
    IF UO.Connected() THEN
        UO.UOSay(petName + " follow me")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- petName è il nome dell’animale, qui Shadow. Produce Shadow follow me, che ordina all’animale di seguirti; UO.Follow invece muove il tuo personaggio.

### Chiedere la banca solo in sovrappeso

```vb
# Chiedere la banca solo in sovrappeso
#
# Invia al server il parlato normale del personaggio, per esempio una richiesta al banchiere o
# un ordine a un animale.
#
# Unit: nessun valore restituito. Chiamare su una riga separata; il risultato non è True/False,
# un serial o un conteggio. Il ritorno dalla chiamata non conferma una risposta del server.

SUB Main()
    # RequestBankIfHeavy verifica connessione e limite positivo noto. Solo in sovrappeso invia bank
    # e restituisce 1 per una richiesta inviata, altrimenti 0. È il risultato dell’ausilio, non del
    # comando di parlato.

    RETURN RequestBankIfHeavy()
END SUB

SUB RequestBankIfHeavy()
    IF NOT UO.Connected() THEN
        RETURN 0
    END IF
    VAR maximum = UO.MaxWeight()
    IF maximum <= 0 OR UO.Weight() < maximum THEN
        RETURN 0
    END IF
    UO.UOSay("bank")
    RETURN 1
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- RequestBankIfHeavy verifica connessione e limite positivo noto. Solo in sovrappeso invia bank e restituisce 1 per una richiesta inviata, altrimenti 0. È il risultato dell’ausilio, non del comando di parlato.

[Русский](API-UO-UOSay) · [English](API-UO-UOSay-en) · [Українська](API-UO-UOSay-uk) · [Deutsch](API-UO-UOSay-de) · [Français](API-UO-UOSay-fr) · [Italiano](API-UO-UOSay-it) · [Español](API-UO-UOSay-es) · [繁體中文](API-UO-UOSay-zh-tw) · [日本語](API-UO-UOSay-ja) · [한국어](API-UO-UOSay-ko)
