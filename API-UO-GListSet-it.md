# UO.GListSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Memorizza un valore con nome in una lista temporanea, ad esempio una regola di bottino o un contatore.

## Sintassi esatta

```text
UO.GListSet(nameValue:Any, value:Any) -> Unit
```

## Parametri

- `nameValue` — Any viene convertito in testo. Maiuscole e minuscole sono equivalenti: bandage e BANDAGE sono una chiave. Preferire un nome non vuoto; anche vuoto è consentito.
- `value` — Any conserva il tipo BASIC: Integer per graphic/contatore o String per modalità. Non crea oggetti nel gioco.

## Restituisce

Unit: nessun valore restituito.

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Memorizza un valore con nome in una lista temporanea, ad esempio una regola di bottino o un contatore.

#### 1. GListSet

GListSet: ToString del nome, FindIndex/OrdinalIgnoreCase, sostituzione o Add.

Unit: nessun valore restituito.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListSet`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListSet — 1

```vb
# GListSet — 1
#
# Memorizza un valore con nome in una lista temporanea, ad esempio una regola di bottino o un
# contatore.
#
# Unit: nessun valore restituito.

SUB Main()
    # bandage/gold sono regole con graphic. BANDAGE sostituisce la prima senza crearne una terza.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListSet("BANDAGE", 0x0E21)
    VAR i = 0
    WHILE i < UO.GListSize()
        VAR name = UO.GListPosName(i)
        VAR graphic = UO.GListPosValue(i)
        UO.Print(name + " | graphic: " + CStr(graphic))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- bandage/gold sono regole con graphic. BANDAGE sostituisce la prima senza crearne una terza.

### GListSet — 2

```vb
# GListSet — 2
#
# Memorizza un valore con nome in una lista temporanea, ad esempio una regola di bottino o un
# contatore.
#
# Unit: nessun valore restituito.

SUB Main()
    # processed aumenta da 0 a 3 in tre passi; nessun oggetto viene spostato.

    UO.GListClear()
    UO.GListSet("processed", 0)
    FOR VAR i = 1 TO 3
        UO.GListSet("processed", UO.GListGet("processed") + 1)
    NEXT
    UO.Print("Recorded count: " + CStr(UO.GListGet("processed")))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- processed aumenta da 0 a 3 in tre passi; nessun oggetto viene spostato.

### GListSet — 3

```vb
# GListSet — 3
#
# Memorizza un valore con nome in una lista temporanea, ad esempio una regola di bottino o un
# contatore.
#
# Unit: nessun valore restituito.

SUB Main()
    # mode è una stringa, limit è 2. La condizione seleziona due passi limitati.

    UO.GListClear()
    UO.GListSet("mode", "inspect")
    UO.GListSet("limit", 2)
    IF UO.GListGet("mode") = "inspect" THEN
        FOR VAR i = 1 TO UO.GListGet("limit")
            UO.Print("Inspect batch: " + CStr(i))
        NEXT
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- mode è una stringa, limit è 2. La condizione seleziona due passi limitati.

---

[ru](API-UO-GListSet) · [en](API-UO-GListSet-en) · [uk](API-UO-GListSet-uk) · [de](API-UO-GListSet-de) · [fr](API-UO-GListSet-fr) · [it](API-UO-GListSet-it) · [es](API-UO-GListSet-es) · [zh-tw](API-UO-GListSet-zh-tw) · [ja](API-UO-GListSet-ja) · [ko](API-UO-GListSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
