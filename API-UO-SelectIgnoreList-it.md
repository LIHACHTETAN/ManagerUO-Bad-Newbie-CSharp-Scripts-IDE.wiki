# UO.SelectIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Attiva/disattiva il filtro di ricerca denominato attivo. È utile modificare l'insieme di eccezioni tra mining, sorting e targeting senza eliminare le regole salvate. Questo comando non esegue la ricerca stessa.

## Sintassi esatta

```text
UO.SelectIgnoreList(list:Any) -> Unit
```

## Parametri

- `list` — Un nome arbitrario non vuoto, ad esempio "loot_skip". Il nome non fa distinzione tra maiuscole e minuscole. Questo non è il nome dell'articolo, non serial del contenitore e non il nome di FindList. Qui è accettabile anche una stringa vuota "": disabilita le regole con nome.

## Restituisce

Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True. Il comando modifica il filtro locale; non restituisce il numero di elementi e non invia nulla al server.

## Comportamento

- Un nome inesistente seleziona un filtro vuoto. Il defunto AddIgnoreList con questo nome inizierà ad agire nelle prossime ricerche. I normali Ignore(serial) continuano a funzionare indipendentemente dalla scelta.
- L'elenco denominato contiene le regole graphic/type + hue e l'elenco regolare Ignore contiene lo specifico serial. Si tratta di filtri diversi: vengono combinati quando la ricerca li supporta. Gli oggetti rimangono visibili e accessibili direttamente UseObject/MoveItem; Questo non è Hide e non è un divieto di azioni.
- Il nome dell'elenco non fa distinzione tra maiuscole e minuscole; gli spazi sul bordo vengono rimossi. È attivo un elenco denominato, inizialmente default. AddIgnoreList non lo seleziona automaticamente. SelectIgnoreList("") disabilita solo il filtro denominato.
- Le regole si applicano alle nuove ricerche, inclusi gli elementi caricati DOPO essere stati aggiunti. L'array già ricevuto e il risultato precedente FindCount non vengono ricalcolati fino ad una nuova ricerca. Non selezionare un elenco con la regola -1,-1 a meno che tu non voglia escludere tutto.
- Il filtro prende in considerazione FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx e le selezioni estese GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, dove previsto, bypassa sia serial che type/hue. L'enumerazione completa GetContent/GetEquipment, GetWorldItems() senza argomenti e l'enumerazione verbale FindMobile(human,near,...) non utilizzano queste regole.
- GetIgnoreList restituisce solo serial aggiunto esplicitamente; le righe dell'elenco denominato non sono incluse in questo array. IgnoreReset cancella l'intero filtro serial, IgnoreOff(serial) cancella un'eccezione serial; le regole nominate vengono preservate. ClearIgnoreList() senza argomenti cancella entrambe le visualizzazioni.
- Lo stato appartiene allo stato generale degli script del profilo cliente; la modifica influisce su altri script con questo stato. Le impostazioni sono incluse nell'istantanea salvata. Dopo aver modificato le regole, un altro script può già eseguire una ricerca con l'istantanea scattata in precedenza: la ricerca successiva vedrà l'aggiornamento.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Analizza il nome dell'elenco e gli argomenti numerici; chiama Add/Remove/Clear o modifica SelectedIgnoreList.

Unit: nessun valore. Non interroga il server e non sposta gli elementi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. FilterFor

La ricerca ottiene un'istantanea immutabile dell'elenco selezionato una volta.

Il set serial non cresce quando vengono caricati nuovi elementi. Un nome vuoto disabilita il filtro denominato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `FilterFor`.

#### 3. Matches

Controlla l'esatto type/hue e le maschere di qualsiasi type/hue.

Le coppie di numeri vengono controllate senza analizzare le stringhe su ciascun oggetto.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/NamedIgnoreLists.cs`; функция `Matches`.

#### 4. FindType

Combina le regole dell'elenco selezionato con il filtro serial e altre condizioni di ricerca.

L'oggetto escluso non viene incluso nel nuovo risultato/contatore.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 5. FindList

Applica un'istantanea del filtro con lo stesso nome alle righe dell'oggetto FindList selezionato.

La modalità includeIgnored ignora sia le regole denominate che le eccezioni serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindList`.

Gli esempi separano la configurazione dell'elenco dall'inclusione dell'elenco e dalla ricerca. I nomi degli elenchi sono arbitrari; 0x0EED è graphic d'oro, non ID di uno stack separato.


## Esempi

### Cambia la modalità di ordinamento

```vb
# Cambia la modalità di ordinamento
#
# Attiva/disattiva il filtro di ricerca denominato attivo. È utile modificare l'insieme delle eccezioni tra le produzioni,
# ordinare e selezionare un target senza eliminare le regole salvate. La ricerca in sé non lo è
# esegue.
#
# Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True.
# Il comando modifica il filtro locale; non restituisce il numero di articoli e non invia nulla
# servitore.

SUB Main()
    # SORT e sort sono un elenco. La ricerca seleziona il primo oggetto zaino consentito; salvataggio del nome
    # non lo sopporto.

    UO.AddIgnoreList("sort", 0x0EED)
    UO.SelectIgnoreList("SORT")
    VAR item = UO.FindType(-1, -1, "backpack")
    IF item <> "" THEN
        UO.AddObject("sort_candidate", item)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SORT e sort sono un elenco. La ricerca seleziona il primo oggetto zaino consentito; il salvataggio del nome non lo trasferisce.

### Disabilita le regole type, salvando i set stessi

```vb
SUB Main()
    UO.SelectIgnoreList("")
    # L'oro è ancora accettabile purché il suo serial non venga ignorato separatamente.
    VAR gold = UO.FindType(0x0EED, -1, "backpack")
    IF gold <> "" THEN
        UO.AddObject("gold_candidate", gold)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una riga vuota disabilita solo il filtro indicato. Per ripristinarlo in seguito, passare nuovamente il nome impostato.

### Preparare un filtro dopo aver scelto un nome

```vb
# Preparare un filtro dopo aver scelto un nome
#
# Attiva/disattiva il filtro di ricerca denominato attivo. È utile modificare l'insieme delle eccezioni tra le produzioni,
# ordinare e selezionare un target senza eliminare le regole salvate. La ricerca in sé non lo è
# esegue.
#
# Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True.
# Il comando modifica il filtro locale; non restituisce il numero di articoli e non invia nulla
# servitore.

SUB Main()
    # Prima di aggiungere la regola, later è vuoto. Dopo l'aggiunta, nessuna pila d'oro passa a quella successiva
    # cerca, anche se è appena apparso.

    UO.SelectIgnoreList("later")
    UO.AddIgnoreList("later", 0x0EED)
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item = "" THEN
        UO.Print("Gold is excluded by the selected rule")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima di aggiungere la regola, later è vuoto. Una volta aggiunta, nessuna pila d'oro supera la ricerca successiva, anche se è appena apparsa.

---

[ru](API-UO-SelectIgnoreList) · [en](API-UO-SelectIgnoreList-en) · [uk](API-UO-SelectIgnoreList-uk) · [de](API-UO-SelectIgnoreList-de) · [fr](API-UO-SelectIgnoreList-fr) · [it](API-UO-SelectIgnoreList-it) · [es](API-UO-SelectIgnoreList-es) · [zh-tw](API-UO-SelectIgnoreList-zh-tw) · [ja](API-UO-SelectIgnoreList-ja) · [ko](API-UO-SelectIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
