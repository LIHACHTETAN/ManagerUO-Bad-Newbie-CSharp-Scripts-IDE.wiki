# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova la prima occorrenza di testo, per esempio il separatore tra nome e valore di un’impostazione o una parola in un messaggio già letto.

## Sintassi esatta

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## Parametri

- `value` — Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola.
- `search` — Sottostringa cercata, anche "". Per ignorare maiuscole e minuscole applicare prima LCase a entrambi i testi; non è una modalità della funzione.
- `start` — Primo argomento facoltativo di InStr(start,value,search), posizione inclusiva da 1. Assente o start <= 1 indica l’inizio. start > Len(value)+1 dà 0.

## Restituisce

Integer: prima posizione trovata da 1, altrimenti 0. Ricerca vuota: posizione scelta, anche Len(value)+1. È una posizione, non Boolean: 5 non è True (1). Verificare result > 0.

## Comportamento

- Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.
- [InStr](API-InStr-it) · [InStrRev](API-InStrRev-it) · [mid](API-mid-it)

### Funzioni interne: dalla chiamata al risultato

Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.

#### 1. BasicInStr

Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola. Sottostringa cercata, anche "". Per ignorare maiuscole e minuscole applicare prima LCase a entrambi i testi; non è una modalità della funzione. Primo argomento facoltativo di InStr(start,value,search), posizione inclusiva da 1. Assente o start <= 1 indica l’inizio. start > Len(value)+1 dà 0.

Integer: prima posizione trovata da 1, altrimenti 0. Ricerca vuota: posizione scelta, anche Len(value)+1. È una posizione, non Boolean: 5 non è True (1). Verificare result > 0.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicInStr`.




## Esempi

### InStr — 1

```vb
# InStr — 1
#
# Trova la prima occorrenza di testo, per esempio il separatore tra nome e valore di
# un’impostazione o una parola in un messaggio già letto.
#
# Integer: prima posizione trovata da 1, altrimenti 0. Ricerca vuota: posizione scelta, anche
# Len(value)+1. È una posizione, non Boolean: 5 non è True (1). Verificare result > 0.

SUB Main()
    # ReadSetting riceve "loot=gold". InStr trova = a 5; p < 2 rifiuta = assente o nome vuoto.
    # Mid(text,p+1) parte da 6 e restituisce gold. Valore vuoto ammesso; nessuna impostazione
    # salvata.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadSetting riceve "loot=gold". InStr trova = a 5; p < 2 rifiuta = assente o nome vuoto. Mid(text,p+1) parte da 6 e restituisce gold. Valore vuoto ammesso; nessuna impostazione salvata.

### InStr — 2

```vb
# InStr — 2
#
# Trova la prima occorrenza di testo, per esempio il separatore tra nome e valore di
# un’impostazione o una parola in un messaggio già letto.
#
# Integer: prima posizione trovata da 1, altrimenti 0. Ricerca vuota: posizione scelta, anche
# Len(value)+1. È una posizione, non Boolean: 5 non è True (1). Verificare result > 0.

SUB Main()
    # CountMatches riceve text="aaaa", needle="aa" e restituisce 2 corrispondenze non sovrapposte.
    # Prossimo inizio: p + Len(needle). needle vuoto dà 0 per evitare un ciclo bloccato; nessuna
    # corrispondenza dà 0.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CountMatches riceve text="aaaa", needle="aa" e restituisce 2 corrispondenze non sovrapposte. Prossimo inizio: p + Len(needle). needle vuoto dà 0 per evitare un ciclo bloccato; nessuna corrispondenza dà 0.

### InStr — 3

```vb
# InStr — 3
#
# Trova la prima occorrenza di testo, per esempio il separatore tra nome e valore di
# un’impostazione o una parola in un messaggio già letto.
#
# Integer: prima posizione trovata da 1, altrimenti 0. Ricerca vuota: posizione scelta, anche
# Len(value)+1. È una posizione, non Boolean: 5 non è True (1). Verificare result > 0.

SUB Main()
    # MentionsBackpack riceve il testo già letto "You put logs in your backpack.". Dopo LCase,
    # backpack a posizione > 0 produce 1. Non conferma uno spostamento: anche un messaggio negativo
    # con la stessa parola corrisponde. Adattare la parola alle altre lingue.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- MentionsBackpack riceve il testo già letto "You put logs in your backpack.". Dopo LCase, backpack a posizione > 0 produce 1. Non conferma uno spostamento: anche un messaggio negativo con la stessa parola corrisponde. Adattare la parola alle altre lingue.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
