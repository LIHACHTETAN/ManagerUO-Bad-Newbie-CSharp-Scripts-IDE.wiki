# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest das zuletzt gespeicherte tile-Ziel.

## Genaue Syntax

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Parameter

- `index` — Optional Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Außerhalb des Bereichs – 0. Ohne Index wird die Zeile des gesamten Datensatzes zurückgegeben.

## Rückgabewert

Ohne Argumente String "graphic X Y Z" mit Dezimalfeldern; mit index - Integer eines Feldes. Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

## Verhalten

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.
- Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. LastTile

Liest das zuletzt gespeicherte tile-Ziel.

NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `NormalizeLastTile`.

#### 3. LastTile

Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.

Ohne Argumente String "graphic X Y Z" mit Dezimalfeldern; mit index - Integer eines Feldes. Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `LastTile`.

Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest das zuletzt gespeicherte tile-Ziel.
#
# Ohne Argumente String "graphic X Y Z" mit Dezimalfeldern; mit index - Integer eines Feldes.
# Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

Sub Main()
    # Liest das zuletzt gespeicherte tile-Ziel.

    # Liest das zuletzt gespeicherte tile-Ziel.
    UO.Print(UO.LastTile())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest das zuletzt gespeicherte tile-Ziel.

### Explizite Option

```vb
# Explizite Option
#
# Liest das zuletzt gespeicherte tile-Ziel.
#
# Ohne Argumente String "graphic X Y Z" mit Dezimalfeldern; mit index - Integer eines Feldes.
# Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

Sub Main()
    # NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial.
    # Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

    # NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest das zuletzt gespeicherte tile-Ziel.
#
# Ohne Argumente String "graphic X Y Z" mit Dezimalfeldern; mit index - Integer eines Feldes.
# Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

Sub Main()
    # Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus.
    # WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.

    # Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Der Befehl liest nur das gespeicherte tile-Ziel; erstellt kein target und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzverfügbarkeitsprüfung.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
