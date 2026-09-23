# UO.UseProxy

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Prüft, ob diese Sitzung für eine Proxyverbindung konfiguriert ist.

## Genaue Syntax

```text
UO.UseProxy() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

## Verhalten

- Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

### Interne Funktionen: vom Aufruf zum Ergebnis

Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

#### 1. ExecuteLegacyManualAlias

Prüft, ob diese Sitzung für eine Proxyverbindung konfiguriert ist.

Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. UsesProxy

Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `UsesProxy`.




## Beispiele

### UO.UseProxy — 1

```vb
# UO.UseProxy — 1
#
# Prüft, ob diese Sitzung für eine Proxyverbindung konfiguriert ist.
#
# Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und
# result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

SUB Main()
    # Main liefert den aktuellen Wert. Für proxy.example.invalid:1080: "proxy.example.invalid", 1080
    # und UseProxy = 1. Direkt: "", 0, 0. Die Beispieldomain ist kein erreichbarer Proxy.

    RETURN UO.UseProxy()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Main liefert den aktuellen Wert. Für proxy.example.invalid:1080: "proxy.example.invalid", 1080 und UseProxy = 1. Direkt: "", 0, 0. Die Beispieldomain ist kein erreichbarer Proxy.

### UO.UseProxy — 2

```vb
# UO.UseProxy — 2
#
# Prüft, ob diese Sitzung für eine Proxyverbindung konfiguriert ist.
#
# Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und
# result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

SUB Main()
    # RouteLabel erstellt Host:Port oder "direct", ohne Konto oder Passwort auszulesen.

    RETURN RouteLabel()
END SUB

SUB RouteLabel()
    IF UO.UseProxy() THEN
        RETURN UO.ProxyIP() + ":" + CStr(UO.ProxyPort())
    END IF
    RETURN "direct"
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- RouteLabel erstellt Host:Port oder "direct", ohne Konto oder Passwort auszulesen.

### UO.UseProxy — 3

```vb
# UO.UseProxy — 3
#
# Prüft, ob diese Sitzung für eine Proxyverbindung konfiguriert ist.
#
# Integer 1 (True) bei konfiguriertem Proxy, sonst 0 (False). IF result, result = True und
# result = 1 sind möglich. True bestätigt weder Erreichbarkeit noch Authentifizierung.

SUB Main()
    # RequireRoute erhält address="proxy.example.invalid", port=1080 und prüft alle drei
    # Einstellungen vor UO.Connect. Abweichung liefert 0 ohne Verbindung. Übereinstimmung fordert
    # die Verbindung an und liefert 1, garantiert aber keine erfolgreiche Anmeldung. Platzhalter
    # ersetzen und UO.Connected getrennt prüfen.

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- RequireRoute erhält address="proxy.example.invalid", port=1080 und prüft alle drei Einstellungen vor UO.Connect. Abweichung liefert 0 ohne Verbindung. Übereinstimmung fordert die Verbindung an und liefert 1, garantiert aber keine erfolgreiche Anmeldung. Platzhalter ersetzen und UO.Connected getrennt prüfen.

[Русский](API-UO-UseProxy) · [English](API-UO-UseProxy-en) · [Українська](API-UO-UseProxy-uk) · [Français](API-UO-UseProxy-fr) · [Deutsch](API-UO-UseProxy-de) · [Italiano](API-UO-UseProxy-it) · [Español](API-UO-UseProxy-es) · [繁體中文](API-UO-UseProxy-zh-tw) · [日本語](API-UO-UseProxy-ja) · [한국어](API-UO-UseProxy-ko)
