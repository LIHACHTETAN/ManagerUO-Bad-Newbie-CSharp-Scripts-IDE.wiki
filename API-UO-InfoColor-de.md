# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt das bekannte Objekt hue.

## Genaue Syntax

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Parameter

- `object` — Optional serial/alias. Ohne Argument - bridge.LastTarget, nicht self.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über SystemMessage aus. Für den Wert Integer verwenden Sie GetColor; Das Ergebnis dieses Befehls gibt kein hue zurück.
- Lokale Farbe ist lesbar; Ein unbekanntes Objekt gibt den Wert GetColor gemäß den Regeln bridge (normalerweise 0) an. Null hue allein beweist nicht die Abwesenheit eines Objekts.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Druckt das bekannte Objekt hue.

ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über SystemMessage aus. Für den Wert Integer verwenden Sie GetColor; Das Ergebnis dieses Befehls gibt kein hue zurück.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über SystemMessage aus. Für den Wert Integer verwenden Sie GetColor; Das Ergebnis dieses Befehls gibt kein hue zurück.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetColor`.

Lokale Farbe ist lesbar; Ein unbekanntes Objekt gibt den Wert GetColor gemäß den Regeln bridge (normalerweise 0) an. Null hue allein beweist nicht die Abwesenheit eines Objekts.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Druckt das bekannte Objekt hue.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Druckt das bekannte Objekt hue.

    # Druckt das bekannte Objekt hue.
    UO.InfoColor()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Druckt das bekannte Objekt hue.

### Explizite Option

```vb
# Explizite Option
#
# Druckt das bekannte Objekt hue.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über aus
    # SystemMessage. Für den Wert Integer verwenden Sie GetColor; Dieser Befehl gibt das Ergebnis nicht zurück
    # hue.

    # ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über SystemMessage aus. Für den Wert Integer verwenden Sie GetColor; Das Ergebnis dieses Befehls gibt kein hue zurück.
    UO.InfoColor("self")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias liest bridge.GetColor, formatiert 0x von X4 und gibt über SystemMessage aus. Für den Wert Integer verwenden Sie GetColor; Das Ergebnis dieses Befehls gibt kein hue zurück.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Druckt das bekannte Objekt hue.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Lokale Farbe ist lesbar; Ein unbekanntes Objekt gibt den Wert GetColor gemäß den Regeln bridge an (normalerweise
    # 0). Null hue allein beweist nicht die Abwesenheit eines Objekts.

    # Lokale Farbe ist lesbar; Ein unbekanntes Objekt gibt den Wert GetColor gemäß den Regeln bridge (normalerweise 0) an. Null hue allein beweist nicht die Abwesenheit eines Objekts.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Lokale Farbe ist lesbar; Ein unbekanntes Objekt gibt den Wert GetColor gemäß den Regeln bridge (normalerweise 0) an. Null hue allein beweist nicht die Abwesenheit eines Objekts.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
