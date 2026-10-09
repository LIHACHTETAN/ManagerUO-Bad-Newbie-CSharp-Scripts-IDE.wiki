# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ändert lokal die angezeigte Jahreszeit.

## Genaue Syntax

```text
UO.SetSeason(season:Any) -> Unit
```

## Parameter

- `season` — Integer: 0..4; Werte unter 0/über 4 sind auf die nächstgelegene Grenze begrenzt. Die Nummer entspricht enum Season des Clients.

## Rückgabewert

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.
- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Ändert lokal die angezeigte Jahreszeit.

Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.

Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `SetSeason`.

Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.


## Beispiele

### Direkter Anruf

```vb
# Direkter Anruf
#
# Ändert lokal die angezeigte Jahreszeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Ändert lokal die angezeigte Jahreszeit.

    # Ändert lokal die angezeigte Jahreszeit.
    UO.SetSeason(0)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Ändert lokal die angezeigte Jahreszeit.

### Explizite Option

```vb
# Explizite Option
#
# Ändert lokal die angezeigte Jahreszeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Anzeige
    # die Welt des Kunden und keine Aufforderung, die Serversaison zu ändern.

    # Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.
    UO.SetSeason(4)
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.

### Vollständige Hilfsfunktion

```vb
# Vollständige Hilfsfunktion
#
# Ändert lokal die angezeigte Jahreszeit.
#
# Unit – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

Sub Main()
    # Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert weder die Karte noch das Serverwetter
    # oder Kalenderdatum.

    # Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**Erläuterung der Parameter und Ausführung:**

- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
