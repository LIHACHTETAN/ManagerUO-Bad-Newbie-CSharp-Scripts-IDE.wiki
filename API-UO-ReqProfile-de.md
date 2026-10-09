# UO.ReqProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Druckt den bekannten profile-Zeichentext.

## Genaue Syntax

```text
UO.ReqProfile() -> Unit
UO.ReqProfile(mobile:Any) -> Unit
```

## Parameter

- `mobile` — Optional serial/alias. Ohne Argument - "lasttarget". Dies ist kein lokales ClassicUO-Einstellungsprofil.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile und überprüft dann CharacterPanels.Profile.CurrentText für bis zu 3 Sekunden mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.
- Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Druckt den bekannten profile-Zeichentext.

ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile und überprüft dann CharacterPanels.Profile.CurrentText für bis zu 3 Sekunden mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. GetProfile

ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile und überprüft dann CharacterPanels.Profile.CurrentText für bis zu 3 Sekunden mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `GetProfile`.

#### 3. GetProfile

Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `GetProfile`.

Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Druckt den bekannten profile-Zeichentext.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Druckt den bekannten profile-Zeichentext.

    # Druckt den bekannten profile-Zeichentext.
    UO.ReqProfile()
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Druckt den bekannten profile-Zeichentext.

### Explizite Option

```vb
# Explizite Option
#
# Druckt den bekannten profile-Zeichentext.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile
    # sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit
    # pausiert 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; wenn timeout eine Meldung anzeigt und gibt
    # leere Zeile. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

    # ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile und überprüft dann CharacterPanels.Profile.CurrentText für bis zu 3 Sekunden mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.
    UO.ReqProfile("self")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile und überprüft dann CharacterPanels.Profile.CurrentText für bis zu 3 Sekunden mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Druckt den bekannten profile-Zeichentext.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis
    # erfolgreiche Umbenennung oder Charakterstatus.

    # Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReqProfile(id)
    End If
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Für den Wert String verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

---

[ru](API-UO-ReqProfile) · [en](API-UO-ReqProfile-en) · [uk](API-UO-ReqProfile-uk) · [de](API-UO-ReqProfile-de) · [fr](API-UO-ReqProfile-fr) · [it](API-UO-ReqProfile-it) · [es](API-UO-ReqProfile-es) · [zh-tw](API-UO-ReqProfile-zh-tw) · [ja](API-UO-ReqProfile-ja) · [ko](API-UO-ReqProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
