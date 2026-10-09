# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest oder fragt den Kampfmodus des Charakters ab.

## Genaue Syntax

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Parameter

- `mode` — Optional Integer: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Das Formular ohne Argumente liest nur.

## Rückgabewert

Ohne Argumente Integer Boolean: 1 – aktueller Player im Kampfmodus, 0 – friedlicher Modus / kein Player. Von mode bis Unit gibt es kein Ergebnis.

## Verhalten

- WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.
- Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. WarMode

Liest oder fragt den Kampfmodus des Charakters ab.

WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `WarMode`.

#### 2. WarMode

WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.

Ohne Argumente Integer Boolean: 1 – aktueller Player im Kampfmodus, 0 – friedlicher Modus / kein Player. Von mode bis Unit gibt es kein Ergebnis.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `WarMode`.

Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Liest oder fragt den Kampfmodus des Charakters ab.
#
# Ohne Argumente Integer Boolean: 1 – aktueller Player im Kampfmodus, 0 – friedlicher Modus/Nr
# Player. Von mode bis Unit gibt es kein Ergebnis.

Sub Main()
    # Liest oder fragt den Kampfmodus des Charakters ab.

    # Liest oder fragt den Kampfmodus des Charakters ab.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Liest oder fragt den Kampfmodus des Charakters ab.

### Explizite Option

```vb
# Explizite Option
#
# Liest oder fragt den Kampfmodus des Charakters ab.
#
# Ohne Argumente Integer Boolean: 1 – aktueller Player im Kampfmodus, 0 – friedlicher Modus/Nr
# Player. Von mode bis Unit gibt es kein Ergebnis.

Sub Main()
    # WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit auf
    # ausgewählter Modus; Ohne Player wird die Anfrage nicht ausgeführt.

    # WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- WarMode() liest Player.InWarMode lokal. WarMode(mode) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Liest oder fragt den Kampfmodus des Charakters ab.
#
# Ohne Argumente Integer Boolean: 1 – aktueller Player im Kampfmodus, 0 – friedlicher Modus/Nr
# Player. Von mode bis Unit gibt es kein Ergebnis.

Sub Main()
    # Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Ein sofortiges erneutes Lesen ist nicht möglich
    # ist eine Netzwerkbestätigung.

    # Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
