# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest eine Zeile vom Benutzer Windows registry EasyUO.

## Genaue Syntax

```text
UO.GetEasyUO(number:Any) -> String
```

## Parameter

- `number` — Integer/Wert konvertiert durch NumberConversions.ToInt. Bildet den Dezimalnamen registry value.

## Rückgabewert

String - Wert HKCU\Software\EasyUO\<number>; ist er nicht vorhanden, wird der Name *<number> geprüft. Wenn kein Schlüssel/Wert vorhanden ist oder außerhalb von Windows liegt, wird eine leere Zeichenfolge zurückgegeben.

## Verhalten

- Durch das Lesen wird weder ein Schlüssel erstellt noch auf die Spielwelt zugegriffen. Die Legacy-Schnittstelle registry unterscheidet sich von GetGlobal. Systemzugriffsfehler registry kann sich ausbreiten; In bridge gibt es kein separates catch.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. GetEasyUO

Liest eine Zeile vom Benutzer Windows registry EasyUO. Zu diesem Zeitpunkt werden `GetEasyUO` aufgerufen. Durch das Lesen wird weder ein Schlüssel erstellt noch auf die Spielwelt zugegriffen. Die ältere registry-Schnittstelle unterscheidet sich von der GetGlobal. Systemzugriffsfehler registry kann sich ausbreiten; Im bridge gibt es kein separates catch.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetEasyUO`.

#### 2. GetEasyUO

Die `GetEasyUO`-Methode führt den folgenden Teil der Client-Implementierung aus; seine Argumente und Ergebniszweige sind im Quellcode sichtbar.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetEasyUO`.

Ergebnis des externen Befehls: String - Wert HKCU\Software\EasyUO\<number>; ist er nicht vorhanden, wird der Name *<number> geprüft. Wenn kein Schlüssel/Wert vorhanden ist oder außerhalb von Windows liegt, wird eine leere Zeichenfolge zurückgegeben.


## Beispiele

### Eintrag 1 lesen

```vb
# Eintrag 1 lesen
#
# Liest eine Zeile vom Benutzer Windows registry EasyUO.
#
# String - Wert HKCU\Software\EasyUO\<number>; ist er nicht vorhanden, wird der Name *<number>
# geprüft. Wenn kein Schlüssel/Wert vorhanden ist oder außerhalb von Windows liegt, wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # Zuerst wird der Name 1 gelesen, dann *1.

    # Zuerst wird der Name 1 gelesen, dann *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Zuerst wird der Name 1 gelesen, dann *1.

### Überprüfen Sie das leere Ergebnis

```vb
# Überprüfen Sie das leere Ergebnis
#
# Liest eine Zeile vom Benutzer Windows registry EasyUO.
#
# String - Wert HKCU\Software\EasyUO\<number>; ist er nicht vorhanden, wird der Name *<number>
# geprüft. Wenn kein Schlüssel/Wert vorhanden ist oder außerhalb von Windows liegt, wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # Eine leere Zeichenfolge kann kein Wert oder gespeicherter leerer Text sein.

    # Eine leere Zeichenfolge kann kein Wert oder gespeicherter leerer Text sein.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Eine leere Zeichenfolge kann kein Wert oder gespeicherter leerer Text sein.

### Nummer gespeichert

```vb
# Nummer gespeichert
#
# Liest eine Zeile vom Benutzer Windows registry EasyUO.
#
# String - Wert HKCU\Software\EasyUO\<number>; ist er nicht vorhanden, wird der Name *<number>
# geprüft. Wenn kein Schlüssel/Wert vorhanden ist oder außerhalb von Windows liegt, wird eine
# leere Zeichenfolge zurückgegeben.

SUB Main()
    # Die Nummer identifiziert registry value, nicht serial des Objekts.

    # Die Nummer identifiziert registry value, nicht serial des Objekts.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Die Nummer identifiziert registry value, nicht serial des Objekts.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
