# UO.ClearIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Reimposta le eccezioni di ricerca. Con il nome - solo un set type/hue. Nessun argomento: tutti i set con nome e tutti gli serial aggiunti tramite Ignore. È utile iniziare un nuovo ordinamento con regole pulite.

## Sintassi esatta

```text
UO.ClearIgnoreList() -> Unit
UO.ClearIgnoreList(list:Any) -> Unit
```

## Parametri

- `list` — Un nome arbitrario non vuoto, ad esempio "loot_skip". Il nome non fa distinzione tra maiuscole e minuscole. Questo non è il nome dell'articolo, non serial del contenitore e non il nome di FindList. Opzionale. La sua assenza implica un ripristino generale, non solo dell'elenco attivo.

## Restituisce

Unit - nessun valore. Utilizzare come riga separata senza VAR result = e senza selezionare =True. Il comando modifica il filtro locale; non restituisce il numero di elementi e non invia nulla al server.

## Comportamento

- ClearIgnoreList("name") è equivalente nel risultato a DeleteIgnoreList("name"). Qui non è consentita una stringa vuota; per disabilitare senza eliminare utilizzare SelectIgnoreList("").
- L'elenco denominato contiene le regole graphic/type + hue e l'elenco regolare Ignore contiene lo specifico serial. Si tratta di filtri diversi: vengono combinati quando la ricerca li supporta. Gli oggetti rimangono visibili e accessibili direttamente UseObject/MoveItem; Questo non è Hide e non è un divieto di azioni.
- Il nome dell'elenco non fa distinzione tra maiuscole e minuscole; gli spazi sul bordo vengono rimossi. È attivo un elenco denominato, inizialmente default. AddIgnoreList non lo seleziona automaticamente. SelectIgnoreList("") disabilita solo il filtro denominato.
- Le regole si applicano alle nuove ricerche, inclusi gli elementi caricati DOPO essere stati aggiunti. L'array già ricevuto e il risultato precedente FindCount non vengono ricalcolati fino ad una nuova ricerca. Non selezionare un elenco con la regola -1,-1 a meno che tu non voglia escludere tutto.
- Il filtro prende in considerazione FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx e le selezioni estese GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=True, dove previsto, bypassa sia serial che type/hue. L'enumerazione completa GetContent/GetEquipment, GetWorldItems() senza argomenti e l'enumerazione verbale FindMobile(human,near,...) non utilizzano queste regole.
- GetIgnoreList restituisce solo serial aggiunto esplicitamente; le righe dell'elenco denominato non sono incluse in questo array. IgnoreReset cancella l'intero filtro serial, IgnoreOff(serial) cancella un'eccezione serial; le regole nominate vengono preservate. ClearIgnoreList() senza argomenti cancella entrambe le visualizzazioni.
- Lo stato appartiene allo stato generale degli script del profilo cliente; la modifica influisce su altri script con questo stato. Le impostazioni sono incluse nell'istantanea salvata. Dopo aver modificato le regole, un altro script può già eseguire una ricerca con l'istantanea scattata in precedenza: la ricerca successiva vedrà l'aggiornamento.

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

### Cancella il set temporaneo, mantenendo il resto

```vb
SUB Main()
    # Rimosso temporary, keep continua a escludere le vesti. L'elenco normale serial non viene cancellato.
    UO.AddIgnoreList("temporary", 0x0EED)
    UO.AddIgnoreList("keep", 0x1F03)
    UO.ClearIgnoreList("temporary")
    UO.SelectIgnoreList("keep")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimosso temporary, keep continua a escludere le vesti. L'elenco normale serial non viene cancellato.

### Inizia la ricerca senza eccezioni precedenti

```vb
SUB Main()
    # Senza argomenti, vengono generati entrambi i tipi di eccezioni. Le vecchie variabili/array non vengono cancellate. Il nuovo FindType rigenera il risultato.
    UO.ClearIgnoreList()
    VAR item = UO.FindType(0x0EED, -1, "ground")
    IF item <> "" THEN
        UO.AddObject("fresh_gold", item)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza argomenti, vengono generati entrambi i tipi di eccezioni. Le vecchie variabili/array non vengono cancellate. Il nuovo FindType rigenera il risultato.

### Sostituisci il contenuto di un set

```vb
SUB Main()
    # Le vecchie regole sorting sono state rimosse prima di aggiungerne di nuove: tutto oro e solo la colorazione 0x0044 sulla veste. Tra comandi separati, un altro script potrebbe vedere uno stato intermedio.
    UO.ClearIgnoreList("sorting")
    UO.AddIgnoreList("sorting", 0x0EED)
    UO.AddIgnoreList("sorting", 0x1F03, 0x0044)
    UO.SelectIgnoreList("sorting")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le vecchie regole sorting sono state rimosse prima di aggiungerne di nuove: tutto oro e solo la colorazione 0x0044 sulla veste. Tra comandi separati, un altro script potrebbe vedere uno stato intermedio.

---

[ru](API-UO-ClearIgnoreList) · [en](API-UO-ClearIgnoreList-en) · [uk](API-UO-ClearIgnoreList-uk) · [de](API-UO-ClearIgnoreList-de) · [fr](API-UO-ClearIgnoreList-fr) · [it](API-UO-ClearIgnoreList-it) · [es](API-UO-ClearIgnoreList-es) · [zh-tw](API-UO-ClearIgnoreList-zh-tw) · [ja](API-UO-ClearIgnoreList-ja) · [ko](API-UO-ClearIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
