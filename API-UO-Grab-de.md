# UO.Grab

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

## Genaue Syntax

```text
UO.Grab() -> Integer
UO.Grab(Count:Any, ObjID:Any) -> Any
UO.Grab(amount:Any, item:Any, container:Any) -> Integer
UO.Grab(amount:Any, item:Any, container:Any, timeout:Any) -> Integer
UO.Grab(amount:Integer, id:Integer) -> Integer
UO.Grab(amount:Integer, id:String) -> Integer
UO.Grab(amount:String, id:String) -> Integer
UO.Grab(id:Any) -> Integer
```

## Parameter

- `id` — Serial/item-Alias. Ohne Argumente beginnt die interaktive Auswahl; Mit einem Argument wird genau die 1-Einheit dieses Artikels übernommen.
- `item` — Serial/item-Alias. Ohne Argumente beginnt die interaktive Auswahl; Mit einem Argument wird genau die 1-Einheit dieses Artikels übernommen.
- `ObjID` — Serial/item-Alias. Ohne Argumente beginnt die interaktive Auswahl; Mit einem Argument wird genau die 1-Einheit dieses Artikels übernommen.
- `amount` — In den Formen 2..4 ist die Menge das erste Argument, dann item. 0 bedeutet den gesamten Stapel gemäß den Regeln von MoveItem; Ändern Sie die Reihenfolge nicht mit der Form Grab(item).
- `Count` — In den Formen 2..4 ist die Menge das erste Argument, dann item. 0 bedeutet den gesamten Stapel gemäß den Regeln von MoveItem; Ändern Sie die Reihenfolge nicht mit der Form Grab(item).
- `container` — Nur Formen 3/4: explizite Zuweisung. Ohne es - state.ReceivingContainer, wenn >0, sonst backpack. Die Zeilen self/my/backpack im Ziel bedeuten einen Rucksack; ground - Boden.
- `timeout` — Nur die Form 4, Millisekunden. Wird an CompactMoveItem gesendet und wartet auf Bestätigung. Die Koordinaten ground stammen aus self, Container - 0xFFFF/0xFFFF/0.

## Rückgabewert

Integer Boolean: 1 – die interaktive Auswahl wird akzeptiert, oder die Übertragung wird gemäß dem ausgewählten Formular akzeptiert/bestätigt; 0 – Fehler/kein passender Artikel. Ein Ergebnis ohne Argument bedeutet nicht, dass das Element bereits übertragen wurde.

## Verhalten

- CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; das Formular mit timeout gibt wait=true an.
- Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.
- amount<=0 fordert den ganzen Stapel an. Mit timeout wird eine negative Zeit zu 0; mindestens eine lokale Prüfung erfolgt, weitere Prüfungen warten 10 ms. Teilmengen werden über die verringerte Quellmenge, ganze Stapel über Ziel und am Boden X/Y/Z geprüft. Das sind Zustandsbeobachtungen, keine neue zugeordnete Protokollbestätigung; ein bereits passender Zustand kann sofort Erfolg liefern. Timeout gibt 0 zurück, obwohl die Anfrage bereits gesendet sein kann.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. CompactGrab

Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; das Formular mit timeout gibt wait=true an.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CompactGrab`.

#### 2. CompactMoveItem

CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; das Formular mit timeout gibt wait=true an.

Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `CompactMoveItem`.

#### 3. RequestInteractiveGrabTarget

Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.

Integer Boolean: 1 – die interaktive Auswahl wird akzeptiert, oder die Übertragung wird gemäß dem ausgewählten Formular akzeptiert/bestätigt; 0 – Fehler/kein passender Artikel. Ein Ergebnis ohne Argument bedeutet nicht, dass das Element bereits übertragen wurde.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequestInteractiveGrabTarget`.

#### 4. WaitForMoveConfirmation

amount<=0 fordert den ganzen Stapel an. Mit timeout wird eine negative Zeit zu 0; mindestens eine lokale Prüfung erfolgt, weitere Prüfungen warten 10 ms. Teilmengen werden über die verringerte Quellmenge, ganze Stapel über Ziel und am Boden X/Y/Z geprüft. Das sind Zustandsbeobachtungen, keine neue zugeordnete Protokollbestätigung; ein bereits passender Zustand kann sofort Erfolg liefern. Timeout gibt 0 zurück, obwohl die Anfrage bereits gesendet sein kann.

amount<=0 fordert den ganzen Stapel an. Mit timeout wird eine negative Zeit zu 0; mindestens eine lokale Prüfung erfolgt, weitere Prüfungen warten 10 ms. Teilmengen werden über die verringerte Quellmenge, ganze Stapel über Ziel und am Boden X/Y/Z geprüft. Das sind Zustandsbeobachtungen, keine neue zugeordnete Protokollbestätigung; ein bereits passender Zustand kann sofort Erfolg liefern. Timeout gibt 0 zurück, obwohl die Anfrage bereits gesendet sein kann.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WaitForMoveConfirmation`.

Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.
#
# Integer Boolean: 1 – interaktive Auswahl akzeptiert, oder Übertragung akzeptiert/bestätigt entsprechend
# ausgewähltes Formular; 0 – Fehler/kein passender Artikel. Ein nicht schlüssiges Ergebnis bedeutet nicht
# dass der Artikel bereits übertragen wurde.

Sub Main()
    # Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

    # Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.
    Dim accepted = UO.Grab()
    UO.Print(accepted)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

### Explizite Option

```vb
# Explizite Option
#
# Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.
#
# Integer Boolean: 1 – interaktive Auswahl akzeptiert, oder Übertragung akzeptiert/bestätigt entsprechend
# ausgewähltes Formular; 0 – Fehler/kein passender Artikel. Ein nicht schlüssiges Ergebnis bedeutet nicht
# dass der Artikel bereits übertragen wurde.

Sub Main()
    # CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout-Nutzung
    # CompactMoveItem ohne erzwungenes Warten auf Bestätigung; die Form mit timeout gibt wait=true an.

    # CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; das Formular mit timeout gibt wait=true an.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab("lastobject"))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- CompactGrab behält die historische Form Grab(item)=1-Einheit bei. Formulare ohne timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; das Formular mit timeout gibt wait=true an.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.
#
# Integer Boolean: 1 – interaktive Auswahl akzeptiert, oder Übertragung akzeptiert/bestätigt entsprechend
# ausgewähltes Formular; 0 – Fehler/kein passender Artikel. Ein nicht schlüssiges Ergebnis bedeutet nicht
# dass der Artikel bereits übertragen wurde.

Sub Main()
    # Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft.
    # Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente
    # sind keine drop-Koordinaten.

    # Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.
    If UO.Exists("lastobject") Then
        UO.Print(UO.Grab(0, "lastobject", "backpack", 2000))
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Serial 0 ergibt sofort 0. Nicht aufgelöste/ungeeignete Objekte werden von MoveItem weiter geprüft. Serverregeln, stack amount und der aktuelle Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine drop-Koordinaten.

---

[ru](API-UO-Grab) · [en](API-UO-Grab-en) · [uk](API-UO-Grab-uk) · [de](API-UO-Grab-de) · [fr](API-UO-Grab-fr) · [it](API-UO-Grab-it) · [es](API-UO-Grab-es) · [zh-tw](API-UO-Grab-zh-tw) · [ja](API-UO-Grab-ja) · [ko](API-UO-Grab-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
