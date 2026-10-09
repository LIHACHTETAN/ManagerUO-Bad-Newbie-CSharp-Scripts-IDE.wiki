# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove tutte le definizioni che corrispondono al prefisso specificato list, list/type o list/type/color. Ti consente di rimuovere un tipo di oggetto o uno hue specifico, mantenendo il resto delle regole impostate.

## Sintassi esatta

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Parametri

- `list` — Il nome del set di regole, ad esempio "loot". Passa la stringa senza |: questo carattere viene utilizzato come separatore all'interno del record. Il nome non fa distinzione tra maiuscole e minuscole. Questo non è un contenitore serial o un array di elementi trovati.
- `type` — Il codice Graphic/type di un articolo è body mobile anziché serial. Di solito Integer 0..65535, incluso 0x0EED; -1 o 0xFFFF significa qualsiasi type durante la ricerca. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate. Per eliminare, viene confrontato il testo del campo; saltando si cancellano tutte le voci dei nomi.
- `color` — Hue di un oggetto/corpo, non RGB. Integer 0..65535; 0 - normale hue 0, -1 o 0xFFFF - qualsiasi. In AddFindList, omettere color significa qualsiasi hue durante la ricerca. Per l'eliminazione, questo è un campo letterale, non wildcard: -1 elimina solo i record con -1 salvati esplicitamente. Saltare color cancella tutte le voci list/type indipendentemente da hue.

## Restituisce

Unit: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla rispetto a TRUE/1. Lo stato delle definizioni può essere dedotto da UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

## Comportamento

- Le definizioni si trovano nello stato dello script specificato runtime. L'altro runtime indipendente ha il proprio set; La chiusura della finestra IDE non cancella queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo set, chiama prima ClearFindList ("nome"). La modifica delle definizioni non cancella i FindItem/FindCount/GetFoundItems già ricevuti.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED viene memorizzato come "3821", la stringa "0x0EED" viene memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta esattamente il testo salvato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- DeleteFindList(list,type,-1) non cancella il record a due parametri AddFindList(list,type): non ha un terzo campo. I duplicati corrispondenti vengono tutti eliminati; una corrispondenza inesistente non cambia nulla.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Nella filiale deletefindlist chiama RemoveAll per il gruppo AddFindList.

Non influisce sugli ultimi risultati della ricerca.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Divide una voce salvata per | e confronta tanti primi campi quanti sono gli argomenti passati.

Confronto di stringhe senza distinzione tra maiuscole e minuscole; le rappresentazioni numeriche non sono normalizzate.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Le regole vengono cancellate, non gli oggetti trovati; lo spostamento di oggetti richiede una chiamata separata.


## Esempi

### Elimina tutti i colori dello stesso tipo

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # loot rimane 0x0F7A; la ricerca per nome è ancora valida.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Due argomenti rimuovono entrambe le voci gold: qualsiasi hue e hue 0x0044.

### Rimuovere solo uno hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Eliminiamo solo la regola hue 0x0044, lasciando la regola hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tre argomenti: colors, graphic oro, hue specifico. Rimangono solo hue 0. In altri set tale graphic non viene eliminato.

### Elimina un intero set e crea una sostituzione

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # Non chiamiamo più FindList("old"): questo è già un nome sconosciuto.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento cancella tutte le voci old. Se le regole sono state specificate dalla riga "0x0190", cancellale con la stessa riga oppure cancella il set per nome.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
