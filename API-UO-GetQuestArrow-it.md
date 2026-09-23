# UO.GetQuestArrow

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la posizione della freccia missione del server, non quella di Track.

## Sintassi esatta

```text
UO.GetQuestArrow() -> Array
UO.GetQuestArrow(point:Any) -> Array
```

## Parametri

- `point` — Vecchio parametro facoltativo: UO.GetQuestArrow(point) non legge o modifica point. Preferire UO.GetQuestArrow() e il suo array.

## Restituisce

Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata, senza scelta ID.

## Comportamento

- Track(0) non rimuove la freccia server. Marcatori conservati senza grafica e visualizzati all’apertura. Chiudere la grafica conserva; disconnettere cancella. Il server può spostare/rimuovere la sua freccia. Coordinate non garantiscono accessibilità.
- Coordinate di casella sulla mappa attuale, non pixel. Nessun Z o mappa. Scegliere un punto valido; non verifica passabilità, percorso né segue bersagli mobili.
- Vecchio parametro facoltativo: UO.GetQuestArrow(point) non legge o modifica point. Preferire UO.GetQuestArrow() e il suo array.

### Funzioni interne: dalla chiamata al risultato

SessionCharacterPanels valida pacchetti completi e salva dati nel thread di sessione. Il bridge legge senza grafica. GetProfile invia 0xB8 e aspetta fino a 3 secondi a intervalli di 25 ms. Track cambia un marcatore separato. ProfileGump/QuestArrowGump mostrano i dati; frecce escluse da GetGumpsCount.

#### 1. GetQuestArrow

Legge la posizione della freccia missione del server, non quella di Track.

Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata, senza scelta ID.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetQuestArrow`.

#### 2. SessionCharacterPanels

Track(0) non rimuove la freccia server. Marcatori conservati senza grafica e visualizzati all’apertura. Chiudere la grafica conserva; disconnettere cancella. Il server può spostare/rimuovere la sua freccia. Coordinate non garantiscono accessibilità.

SessionCharacterPanels valida pacchetti completi e salva dati nel thread di sessione. Il bridge legge senza grafica. GetProfile invia 0xB8 e aspetta fino a 3 secondi a intervalli di 25 ms. Track cambia un marcatore separato. ProfileGump/QuestArrowGump mostrano i dati; frecce escluse da GetGumpsCount.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; funzione `SessionCharacterPanels`.

Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata, senza scelta ID.


## Esempi

### Uso diretto

```vb
# Uso diretto
#
# Legge la posizione della freccia missione del server, non quella di Track.
#
# Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza
# freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata,
# senza scelta ID.

SUB Main()
    # Verificare [0] prima di X/Y in [1]/[2]. L’array non è serial né Boolean.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = TRUE THEN
        UO.Print(CStr(arrow[1]) + ", " + CStr(arrow[2]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Verificare [0] prima di X/Y in [1]/[2]. L’array non è serial né Boolean.

### Condizione di gioco

```vb
# Condizione di gioco
#
# Legge la posizione della freccia missione del server, non quella di Track.
#
# Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza
# freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata,
# senza scelta ID.

SUB Main()
    # Copia il punto server in Track senza movimento; la copia non segue gli aggiornamenti server.

    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 1 THEN
        UO.Track(1, arrow[1], arrow[2])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Copia il punto server in Track senza movimento; la copia non segue gli aggiornamenti server.

### Funzione ausiliaria completa

```vb
# Funzione ausiliaria completa
#
# Legge la posizione della freccia missione del server, non quella di Track.
#
# Array [exists,x,y], tre interi. [0] è 1/true con freccia, 0/false senza; [1] X, [2] Y. Senza
# freccia [0,0,0]. Solo [0] è logico, non l’array. Con più frecce si legge la prima conservata,
# senza scelta ID.

SUB Main()
    # ArrowDistance restituisce GetDistance(x,y) o −1 senza freccia. Entro due caselle rimuove solo
    # Track.

    VAR distance = ArrowDistance()
    IF distance >= 0 AND distance <= 2 THEN
        UO.Track(0)
    END IF
END SUB

FUNCTION ArrowDistance()
    VAR arrow = UO.GetQuestArrow()
    IF arrow[0] = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(arrow[1], arrow[2])
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ArrowDistance restituisce GetDistance(x,y) o −1 senza freccia. Entro due caselle rimuove solo Track.

[Русский](API-UO-GetQuestArrow) · [English](API-UO-GetQuestArrow-en) · [Українська](API-UO-GetQuestArrow-uk) · [Deutsch](API-UO-GetQuestArrow-de) · [Français](API-UO-GetQuestArrow-fr) · [Italiano](API-UO-GetQuestArrow-it) · [Español](API-UO-GetQuestArrow-es) · [繁體中文](API-UO-GetQuestArrow-zh-tw) · [日本語](API-UO-GetQuestArrow-ja) · [한국어](API-UO-GetQuestArrow-ko)
