# UO.Press

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Synthetisiert eine oder mehrere Pressungen virtual-key.

## Genaue Syntax

```text
UO.Press(key:Integer) -> Unit
UO.Press(key:Integer, count:Integer) -> Unit
UO.Press(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Parameter

- `key` — Integer virtual-key Windows, reduziert auf byte. Dies ist keine Zeichenfolge und auch kein ID target.
- `count` — Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` — Eine optionale Pause im Millisekundenbereich nach jedem Tastendruck, einschließlich des letzten; Standard 105. Wird von bridge.Wait ohne weitere Einschränkung durch diese Funktion übermittelt.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. Press

Synthetisiert eine oder mehrere Pressungen virtual-key.

Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `Press`.

#### 2. KeyPress

Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.

Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `KeyPress`.

#### 3. KeyPress

Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `KeyPress`.

#### 4. RequireGameInput

Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `RequireGameInput`.

Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Synthetisiert eine oder mehrere Pressungen virtual-key.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Synthetisiert eine oder mehrere Pressungen virtual-key.

    # Synthetisiert eine oder mehrere Pressungen virtual-key.
    UO.Press(0x70)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Synthetisiert eine oder mehrere Pressungen virtual-key.

### Explizite Option

```vb
# Explizite Option
#
# Synthetisiert eine oder mehrere Pressungen virtual-key.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.

    # Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.
    UO.Press(0x70, 2, 250)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt den Zyklus count>0 aus: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge sendet user32 keybd_event nach unten/oben.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Synthetisiert eine oder mehrere Pressungen virtual-key.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls wirft RequireGameInput
    # Fehler. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls jedoch nicht
    # kehrt zurück.

    # Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.
    UO.Press(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Erfordert offene Grafik ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

---

[ru](API-UO-Press) · [en](API-UO-Press-en) · [uk](API-UO-Press-uk) · [de](API-UO-Press-de) · [fr](API-UO-Press-fr) · [it](API-UO-Press-it) · [es](API-UO-Press-es) · [zh-tw](API-UO-Press-zh-tw) · [ja](API-UO-Press-ja) · [ko](API-UO-Press-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
