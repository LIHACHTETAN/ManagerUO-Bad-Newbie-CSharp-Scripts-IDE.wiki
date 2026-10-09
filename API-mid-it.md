# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Estrae parti di testo, per esempio impostazioni o campi. Le due forme del motore hanno basi di indice diverse.

## Sintassi esatta

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## Parametri

- `value` — Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola.
- `str` — Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola.
- `start` — Mid(value,start) parte da 1; start <= 1 indica l’inizio. Mid(str,start,length) parte da 0; start negativo dà "". Correggere l’indice togliendo il terzo argomento.
- `length` — Solo con tre argomenti: massimo di unità UTF-16. length <= 0 dà ""; lunghezza eccessiva limitata al resto. Due argomenti prendono tutto il resto.

## Restituisce

String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con Mid(text,p+1) o Mid(text,p,length).

## Comportamento

- Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.
- [InStr](API-InStr-it) · [InStrRev](API-InStrRev-it) · [mid](API-mid-it)

### Funzioni interne: dalla chiamata al risultato

Elaborazione locale senza pacchetti o azioni di gioco; input invariato. Posizioni e lunghezze contano unità UTF-16: un emoji può occuparne due, non byte UTF-8 o caratteri visibili. Ricerca esatta sensibile alle maiuscole, senza ulteriori argomenti di confronto o espressioni regolari.

#### 1. BasicMid

Testo in ingresso, per esempio un’impostazione o una riga di diario già letta. La funzione non legge il diario da sola. Mid(value,start) parte da 1; start <= 1 indica l’inizio. Mid(str,start,length) parte da 0; start negativo dà "". Correggere l’indice togliendo il terzo argomento.

String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con Mid(text,p+1) o Mid(text,p,length).

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicMid`.

#### 2. Mid

Mid(value,start) parte da 1; start <= 1 indica l’inizio. Mid(str,start,length) parte da 0; start negativo dà "". Correggere l’indice togliendo il terzo argomento. Solo con tre argomenti: massimo di unità UTF-16. length <= 0 dà ""; lunghezza eccessiva limitata al resto. Due argomenti prendono tutto il resto.

String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con Mid(text,p+1) o Mid(text,p,length).

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; funzione `Mid`.




## Esempi

### mid — 1

```vb
# mid — 1
#
# Estrae parti di testo, per esempio impostazioni o campi. Le due forme del motore hanno basi di
# indice diverse.
#
# String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da
# InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con
# Mid(text,p+1) o Mid(text,p,length).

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

### mid — 2

```vb
# mid — 2
#
# Estrae parti di testo, per esempio impostazioni o campi. Le due forme del motore hanno basi di
# indice diverse.
#
# String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da
# InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con
# Mid(text,p+1) o Mid(text,p,length).

SUB Main()
    # ReadField riceve "qty=50;next". = a 4 e ; successivo a 7. Mid con tre argomenti parte
    # dall’indice zero p=4 dopo =, lunghezza 7-4-1=2: "50". Nessuna conversione numerica. Separatori
    # mancanti o nome vuoto danno "".

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ReadField riceve "qty=50;next". = a 4 e ; successivo a 7. Mid con tre argomenti parte dall’indice zero p=4 dopo =, lunghezza 7-4-1=2: "50". Nessuna conversione numerica. Separatori mancanti o nome vuoto danno "".

### mid — 3

```vb
# mid — 3
#
# Estrae parti di testo, per esempio impostazioni o campi. Le due forme del motore hanno basi di
# indice diverse.
#
# String: testo scelto o "" dopo la fine. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Per p da
# InStr, includere il carattere con Mid(text,p) o Mid(text,p-1,length); dopo di esso con
# Mid(text,p+1) o Mid(text,p,length).

SUB Main()
    # UnpackPoint riceve "144516900", record fisso di nove unità. Indici zero 0,4,8 e lunghezze
    # 4,4,1 estraggono X,Y,Z: "1445,1690,0". Lunghezza errata dà "". Z ha una cifra senza segno in
    # questo esempio: non è un formato generale UO né una verifica numerica.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- UnpackPoint riceve "144516900", record fisso di nove unità. Indici zero 0,4,8 e lunghezze 4,4,1 estraggono X,Y,Z: "1445,1690,0". Lunghezza errata dà "". Z ha una cifra senza segno in questo esempio: non è un formato generale UO né una verifica numerica.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
