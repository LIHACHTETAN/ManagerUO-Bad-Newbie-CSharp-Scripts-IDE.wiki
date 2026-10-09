# UO.GListSize

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Conta le voci per rilevare una lista vuota o limitarne il ciclo.

## Sintassi esatta

```text
UO.GListSize() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer >= 0: numero di nomi unici, non oggetti né unità impilate.

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Conta le voci per rilevare una lista vuota o limitarne il ciclo.

#### 1. GListSize

GListSize legge Count di globalList.

Integer >= 0: numero di nomi unici, non oggetti né unità impilate.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListSize`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListSize — 1

```vb
# GListSize — 1
#
# Conta le voci per rilevare una lista vuota o limitarne il ciclo.
#
# Integer >= 0: numero di nomi unici, non oggetti né unità impilate.

SUB Main()
    # Una lista vuota termina la procedura prima dell’elaborazione.

    UO.GListClear()
    IF UO.GListSize() = 0 THEN
        UO.Print("No batch rules; stop here")
        RETURN
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una lista vuota termina la procedura prima dell’elaborazione.

### GListSize — 2

```vb
# GListSize — 2
#
# Conta le voci per rilevare una lista vuota o limitarne il ciclo.
#
# Integer >= 0: numero di nomi unici, non oggetti né unità impilate.

SUB Main()
    # Gli indici validi sono 0 e 1; i < Size evita 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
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

- Gli indici validi sono 0 e 1; i < Size evita 2.

### GListSize — 3

```vb
# GListSize — 3
#
# Conta le voci per rilevare una lista vuota o limitarne il ciclo.
#
# Integer >= 0: numero di nomi unici, non oggetti né unità impilate.

SUB Main()
    # Sostituire BANDAGE mantiene Size uguale a 2.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR before = UO.GListSize()
    UO.GListSet("BANDAGE", 0x0E21)
    IF UO.GListSize() = before THEN
        UO.Print("Existing rule updated without an extra entry")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sostituire BANDAGE mantiene Size uguale a 2.

---

[ru](API-UO-GListSize) · [en](API-UO-GListSize-en) · [uk](API-UO-GListSize-uk) · [de](API-UO-GListSize-de) · [fr](API-UO-GListSize-fr) · [it](API-UO-GListSize-it) · [es](API-UO-GListSize-es) · [zh-tw](API-UO-GListSize-zh-tw) · [ja](API-UO-GListSize-ja) · [ko](API-UO-GListSize-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
