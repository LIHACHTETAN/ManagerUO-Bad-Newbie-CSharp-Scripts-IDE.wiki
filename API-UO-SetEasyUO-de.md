# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Schreibt einen Zeichenfolgewert in Windows registry EasyUO.

## Genaue Syntax

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Parameter

- `number` — Integer Wertnummer, formatiert decimal ohne *-Präfix.
- `value` — Text über ToString; als übermittelt gespeichert.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt, SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.
- Dies ist ein externer permanenter Eintrag zum registry des aktuellen Benutzers, nicht zu scoped global runtime und nicht zum Spiel serial. Zugriffsfehler auf registry werden durch diese Funktion nicht ausgeblendet.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. SetEasyUO

Schreibt einen Zeichenfolgewert in Windows registry EasyUO.

Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt, SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `SetEasyUO`.

#### 2. SetEasyUO

Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt, SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetEasyUO`.

Dies ist ein externer permanenter Eintrag zum registry des aktuellen Benutzers, nicht zu scoped global runtime und nicht zum Spiel serial. Zugriffsfehler auf registry werden durch diese Funktion nicht ausgeblendet.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Schreibt einen Zeichenfolgewert in Windows registry EasyUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Schreibt einen Zeichenfolgewert in Windows registry EasyUO.

    # Schreibt einen Zeichenfolgewert in Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Schreibt einen Zeichenfolgewert in Windows registry EasyUO.

### Explizite Option

```vb
# Explizite Option
#
# Schreibt einen Zeichenfolgewert in Windows registry EasyUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt.
    # SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt, was jedoch nicht der Fall ist
    # schreibt auf.

    # Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt, SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.
    UO.SetEasyUO(9001, "")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Auf Windows wird HKCU\Software\EasyUO mit Schreibberechtigung geöffnet/erstellt, SetValue(decimalNumber,value,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Schreibt einen Zeichenfolgewert in Windows registry EasyUO.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Dies ist ein externer permanenter Eintrag in registry des aktuellen Benutzers, nicht scoped global runtime und nicht
    # Gaming serial. Zugriffsfehler auf registry werden durch diese Funktion nicht ausgeblendet.

    # Dies ist ein externer permanenter Eintrag zum registry des aktuellen Benutzers, nicht zu scoped global runtime und nicht zum Spiel serial. Zugriffsfehler auf registry werden durch diese Funktion nicht ausgeblendet.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Dies ist ein externer permanenter Eintrag zum registry des aktuellen Benutzers, nicht zu scoped global runtime und nicht zum Spiel serial. Zugriffsfehler auf registry werden durch diese Funktion nicht ausgeblendet.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
