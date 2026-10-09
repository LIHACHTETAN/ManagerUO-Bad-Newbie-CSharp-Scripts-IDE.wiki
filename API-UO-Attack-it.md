# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Dirige una richiesta di attacco a uno serial specifico. Adatto quando il bersaglio è già stato selezionato dall'utente o trovato da un'altra squadra; Qui non esiste una ricerca indipendente per abbigliamento/distanza.

## Sintassi esatta

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Parametri

- `id` — Serial mobile: Integer, una stringa decimale/hex o un nome di oggetto risolvibile (ad esempio, lasttarget o il nome AddObject). Non graphic/type e non il nome della classe. Argomento richiesto; 0 non è un comando per fermare il combattimento. Per selezionare un bersaglio senza il suo ID, utilizza la ricerca o target nel gioco.
- `ObjID` — Serial mobile: Integer, una stringa decimale/hex o un nome di oggetto risolvibile (ad esempio, lasttarget o il nome AddObject). Non graphic/type e non il nome della classe. Argomento richiesto; 0 non è un comando per fermare il combattimento. Per selezionare un bersaglio senza il suo ID, utilizza la ricerca o target nel gioco.

## Restituisce

Unit - nessun valore. Scrivi UO.Attack(enemy) su una riga separata, non VAR result=UO.Attack(...). La fine di una chiamata non conferma il colpo, il danno o l'accettazione del server.

## Comportamento

- La sfida in sé non respinge morti, distanti, self, alleati, serial vuoti o oggetti. Controlla il target selezionato; preferibilmente filtrato mobile da GetMobiles/FindMan.
- Viene utilizzato lo standard GameActions.Attack: potrebbe esserci il dubbio di un attacco criminale con EnabledCriminalActionQuery. Durante il normale funzionamento, LastAttack/NewTargetSystemSerial viene aggiornato e viene inviato un pacchetto di richiesta di attacco.
- Il comando non attiva WarMode separatamente, non fa doppio clic con il mouse, non traccia un percorso o avvia un ciclo di attacchi ripetuti. La gestione della modalità di combattimento e degli ulteriori combattimenti dipende dal server.
- Potrebbe verificarsi un errore di risoluzione per una stringa con un nome oggetto sconosciuto. Il test Exists dimostra la presenza dell'oggetto, ma non che si tratti di mobile; GetMobiles produce esattamente mobiles.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. Attack

Il formato stringa risolve il nome in serial; numerico invia ID al client.

Non esiste alcun valore di ritorno.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

Chiama GameActions.Attack nel thread del gioco.

Si applicano la conferma penale standard e l'invio della richiesta.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

La mira dell'utente, l'ordinamento e la selezione dell'attrezzatura non fanno parte di questo comando.


## Esempi

### Attacca l'ultimo bersaglio vivente selezionato dopo aver controllato

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Cerchiamo questo ID tra gli mobiles viventi visibili, risolti da notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget può essere un oggetto o un personaggio amico. L'elenco allowed esclude questi casi; Attack viene chiamato al massimo una volta.

### Per prima cosa trova Enemy, quindi attacca all'altezza disponibile

```vb
SUB Main()
    # FindMan: stato=5, raggio=6, nearest=true, maxZ=4, qualsiasi body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindMan restituisce serial e non attacca. Il controllo IsDead è stato aggiunto separatamente perché FindMan non ha aliveOnly.

### Bersaglio più vicino con controllo della geometria separato

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Tutti e sette gli argomenti CheckLOS: da, a, numero della carta.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetMobiles è già ordinato da nearest=true. Se c'è un muro davanti al primo bersaglio, viene controllato quello successivo; la presenza di visibleOnly non sostituisce di per sé CheckLOS. La verifica del server può variare.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
