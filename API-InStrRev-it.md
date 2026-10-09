# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova l’ultima occorrenza di testo, utile per separare nome di file, estensione o ultima parte di una categoria.

## Sintassi esatta

```text
InStrRev(value:String, search:String) -> Integer
```

## Parametri

- `value` — Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola.
- `search` — Sottostringa cercata, anche "". Per ignorare maiuscole e minuscole applicare prima LCase a entrambi i testi; non è una modalità della funzione.

## Restituisce

Integer: ultima posizione trovata da 1, altrimenti 0. Ricerca vuota: Len(value)+1, anche 1 per testo vuoto. Solo due argomenti, nessuna posizione iniziale separata. Verificare result > 0, non uguaglianza a True.

## Comportamento

- Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.
- [InStr](API-InStr-it) · [InStrRev](API-InStrRev-it) · [mid](API-mid-it)

### Funzioni interne: dalla chiamata al risultato

Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.

#### 1. BasicInStrRev

Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola. Sottostringa cercata, anche "". Per ignorare maiuscole e minuscole applicare prima LCase a entrambi i testi; non è una modalità della funzione.

Integer: ultima posizione trovata da 1, altrimenti 0. Ricerca vuota: Len(value)+1, anche 1 per testo vuoto. Solo due argomenti, nessuna posizione iniziale separata. Verificare result > 0, non uguaglianza a True.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicInStrRev`.




## Esempi

### InStrRev — 1

```vb
# InStrRev — 1
#
# Trova l’ultima occorrenza di testo, utile per separare nome di file, estensione o ultima parte
# di una categoria.
#
# Integer: ultima posizione trovata da 1, altrimenti 0. Ricerca vuota: Len(value)+1, anche 1 per
# testo vuoto. Solo due argomenti, nessuna posizione iniziale separata. Verificare result > 0,
# non uguaglianza a True.

SUB Main()
    # FileName riceve "Scripts/harvest.sc", confronta gli ultimi / e barra inversa Chr(92),
    # prendendo il testo dopo il più recente: harvest.sc. Senza separatore restituisce tutto; con
    # separatore finale "". Nessun file aperto.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FileName riceve "Scripts/harvest.sc", confronta gli ultimi / e barra inversa Chr(92), prendendo il testo dopo il più recente: harvest.sc. Senza separatore restituisce tutto; con separatore finale "". Nessun file aperto.

### InStrRev — 2

```vb
# InStrRev — 2
#
# Trova l’ultima occorrenza di testo, utile per separare nome di file, estensione o ultima parte
# di una categoria.
#
# Integer: ultima posizione trovata da 1, altrimenti 0. Ricerca vuota: Len(value)+1, anche 1 per
# testo vuoto. Solo due argomenti, nessuna posizione iniziale separata. Verificare result > 0,
# non uguaglianza a True.

SUB Main()
    # FileStem riceve solo "harvest.logs.sc", senza percorso. L’ultimo punto separa l’estensione:
    # harvest.logs. Senza punto il nome resta; unico punto iniziale dà una base vuota. Nessun file
    # rinominato.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FileStem riceve solo "harvest.logs.sc", senza percorso. L’ultimo punto separa l’estensione: harvest.logs. Senza punto il nome resta; unico punto iniziale dà una base vuota. Nessun file rinominato.

### InStrRev — 3

```vb
# InStrRev — 3
#
# Trova l’ultima occorrenza di testo, utile per separare nome di file, estensione o ultima parte
# di una categoria.
#
# Integer: ultima posizione trovata da 1, altrimenti 0. Ricerca vuota: Len(value)+1, anche 1 per
# testo vuoto. Solo due argomenti, nessuna posizione iniziale separata. Verificare result > 0,
# non uguaglianza a True.

SUB Main()
    # ParentCategory riceve "craft/mining/logs". Ultimo / a 13; Left(text,p-1) dà craft/mining.
    # Senza / restituisce "". Nessuna modifica ai gruppi.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ParentCategory riceve "craft/mining/logs". Ultimo / a 13; Left(text,p-1) dà craft/mining. Senza / restituisce "". Nessuna modifica ai gruppi.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
