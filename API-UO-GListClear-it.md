# UO.GListClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Svuota l’intera lista temporanea prima di un nuovo ciclo di lavoro.

## Sintassi esatta

```text
UO.GListClear() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit: nessun valore; in seguito Size è 0.

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Svuota l’intera lista temporanea prima di un nuovo ciclo di lavoro.

#### 1. GListClear

GListClear chiama Clear sulla lista privata globalList.

Unit: nessun valore; in seguito Size è 0.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListClear`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListClear — 1

```vb
# GListClear — 1
#
# Svuota l’intera lista temporanea prima di un nuovo ciclo di lavoro.
#
# Unit: nessun valore; in seguito Size è 0.

SUB Main()
    # Clear rimuove entrambe le regole; Size conferma il vuoto. Gli oggetti restano intatti.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("Batch rules cleared")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Clear rimuove entrambe le regole; Size conferma il vuoto. Gli oggetti restano intatti.

### GListClear — 2

```vb
# GListClear — 2
#
# Svuota l’intera lista temporanea prima di un nuovo ciclo di lavoro.
#
# Unit: nessun valore; in seguito Size è 0.

SUB Main()
    # Dopo la pulizia viene aggiunta solo ore con graphic 0x19B9.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    UO.GListClear()
    UO.GListSet("ore", 0x19B9)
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

- Dopo la pulizia viene aggiunta solo ore con graphic 0x19B9.

### GListClear — 3

```vb
# GListClear — 3
#
# Svuota l’intera lista temporanea prima di un nuovo ciclo di lavoro.
#
# Unit: nessun valore; in seguito Size è 0.

SUB Main()
    # Il numero copiato in retained resta disponibile; la lista ora ha 0 voci.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR retained = UO.GListGet("bandage")
    UO.GListClear()
    UO.Print("Retained graphic: " + CStr(retained))
    UO.Print("Remaining entries: " + CStr(UO.GListSize()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero copiato in retained resta disponibile; la lista ora ha 0 voci.

---

[ru](API-UO-GListClear) · [en](API-UO-GListClear-en) · [uk](API-UO-GListClear-uk) · [de](API-UO-GListClear-de) · [fr](API-UO-GListClear-fr) · [it](API-UO-GListClear-it) · [es](API-UO-GListClear-es) · [zh-tw](API-UO-GListClear-zh-tw) · [ja](API-UO-GListClear-ja) · [ko](API-UO-GListClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
