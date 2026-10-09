# UO.ClearClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove una regola dell'attrezzatura personalizzata o tutte le regole dello script corrente runtime. Utile prima di riconfigurare i set o disabilitare la priorità temporanea.

## Sintassi esatta

```text
UO.ClearClassMask() -> Integer
UO.ClearClassMask(name:Any) -> Integer
```

## Parametri

- `name` — Nome facoltativo passato a SetClassMask. Il caso non è importante. Senza argomenti, tutte le regole per questo runtime vengono cancellate. Questa non è una stringa di priorità: "mage|tank" non è consentita qui; rimuoverne uno alla volta o chiamare senza argomenti.

## Restituisce

Integer: numero di regole eliminate. Con il nome 1 significa cancellato, 0 - non esisteva una regola del genere. Restituisce 0..N senza argomenti, non un flag booleano. Confrontare quindi il risultato complessivo con > 0 e non con true.

## Comportamento

- Non annulla un attacco già inviato e non ferma lo script. Non cambia l'equipaggiamento del personaggio.
- Dopo la cancellazione il nome resta sconosciuto al successivo AttackNearest. Rimuovilo anche da classMask o registrati nuovamente; un nome sconosciuto blocca tutta la selezione.
- Gli runtime degli altri e le loro regole non vengono influenzati. Per una ricerca regolare senza classi, utilizzare classMask=-1 anziché il set di abbigliamento obbligatorio vuoto.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ClearClassMask

Elimina una voce o cancella il dizionario di questo runtime bloccato.

Restituisce il numero di record eliminati.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ClearClassMask`.

Resta invariata una istantanea delle regole di una selezione già in corso; la chiamata successiva vedrà un nuovo set.


## Esempi

### Rimuovi la classe temporanea e usa quella rimanente

```vb
SUB Main()
    UO.SetClassMask("временный", 0x13B2)
    UO.SetClassMask("основной", 0x1415)
    UO.ClearClassMask("временный")
    # La riga non contiene più il nome eliminato.
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("main_enemy", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La rimozione non cambia arma né pone fine al combattimento. Cambia solo un'ulteriore classificazione.

### Ricrea tutte le regole per un'altra attività

```vb
SUB Main()
    # Eliminiamo le vecchie regole solo di questo runtime, quindi ne creiamo di nuove.
    UO.SetClassMask("старый_набор", 0x13B2)
    VAR removed = UO.ClearClassMask()
    UO.SetClassMask("новый_набор", 0x0F50)
    VAR enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("new_enemy", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- removed: numero di regole eliminate. Viene creato un nuovo set nello stesso runtime, senza riavviare il client.

### Ripristina le regole e vai al normale bersaglio più vicino

```vb
SUB Main()
    # Il ripristino non annulla il vecchio attacco; influenza le scelte future.
    UO.SetClassMask("по_одежде", 0x13C4)
    UO.ClearClassMask()
    VAR classes = -1 # Disattiva esplicitamente il filtro degli indumenti.
    VAR enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_without_classes", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non passare il nome remoto: il risultato sarebbe 0. -1 disabilita solo gli indumenti; gli altri filtri continuano a funzionare.

---

[ru](API-UO-ClearClassMask) · [en](API-UO-ClearClassMask-en) · [uk](API-UO-ClearClassMask-uk) · [de](API-UO-ClearClassMask-de) · [fr](API-UO-ClearClassMask-fr) · [it](API-UO-ClearClassMask-it) · [es](API-UO-ClearClassMask-es) · [zh-tw](API-UO-ClearClassMask-zh-tw) · [ja](API-UO-ClearClassMask-ja) · [ko](API-UO-ClearClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
