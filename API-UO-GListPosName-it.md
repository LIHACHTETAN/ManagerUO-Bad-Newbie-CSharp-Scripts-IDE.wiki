# UO.GListPosName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome di una voce dalla posizione.

## Sintassi esatta

```text
UO.GListPosName(index:Integer) -> String
```

## Parametri

- `index` — Integer da 0 a GListSize()-1; non serial, graphic o quantità della pila.

## Restituisce

String: nome con l’ultima grafia memorizzata. Indice non valido o chiave vuota danno "".

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Legge il nome di una voce dalla posizione.

#### 1. GListPosName

GListPosName verifica 0 <= index < Count: Key, altrimenti String.Empty.

String: nome con l’ultima grafia memorizzata. Indice non valido o chiave vuota danno "".

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListPosName`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListPosName — 1

```vb
# GListPosName — 1
#
# Legge il nome di una voce dalla posizione.
#
# String: nome con l’ultima grafia memorizzata. Indice non valido o chiave vuota danno "".

SUB Main()
    # L’indice 0 indica la prima regola; si verifica prima che esista una voce.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    IF UO.GListSize() > 0 THEN
        VAR first = UO.GListPosName(0)
        UO.Print("First rule: " + first)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L’indice 0 indica la prima regola; si verifica prima che esista una voce.

### GListPosName — 2

```vb
# GListPosName — 2
#
# Legge il nome di una voce dalla posizione.
#
# String: nome con l’ultima grafia memorizzata. Indice non valido o chiave vuota danno "".

SUB Main()
    # HasEntry dà TRUE per il contatore zero salvato e FALSE per il nome mancante.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- HasEntry dà TRUE per il contatore zero salvato e FALSE per il nome mancante.

### GListPosName — 3

```vb
# GListPosName — 3
#
# Legge il nome di una voce dalla posizione.
#
# String: nome con l’ultima grafia memorizzata. Indice non valido o chiave vuota danno "".

SUB Main()
    # Il primo nome diventa BANDAGE; gold resta secondo.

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

- Il primo nome diventa BANDAGE; gold resta secondo.

---

[ru](API-UO-GListPosName) · [en](API-UO-GListPosName-en) · [uk](API-UO-GListPosName-uk) · [de](API-UO-GListPosName-de) · [fr](API-UO-GListPosName-fr) · [it](API-UO-GListPosName-it) · [es](API-UO-GListPosName-es) · [zh-tw](API-UO-GListPosName-zh-tw) · [ja](API-UO-GListPosName-ja) · [ko](API-UO-GListPosName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
