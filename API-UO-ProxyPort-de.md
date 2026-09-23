# UO.ProxyPort

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Liest den Proxyport des aktuellen Profils zur Prüfung von Host und Port.

## Genaue Syntax

```text
UO.ProxyPort() -> Any
```

## Parameter

Keine Parameter.

## Rückgabewert

Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

## Verhalten

- Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

### Interne Funktionen: vom Aufruf zum Ergebnis

Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

#### 1. ExecuteLegacyManualAlias

Liest den Proxyport des aktuellen Profils zur Prüfung von Host und Port.

Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. ProxyPort

Ohne Argumente. Liest die Konfiguration dieser Sitzung auch offline. Aktiviert, deaktiviert oder kontaktiert keinen Proxy, verbindet nicht neu und gibt keine Zugangsdaten aus. Eigenständiges Full ohne verwalteten Proxy liefert Direktwerte. Profil ändern und Sitzung neu starten, um Verbindungsänderungen anzuwenden; Anmeldung und Spieltransport nutzen dasselbe Profil.

Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `ProxyPort`.




## Beispiele

### UO.ProxyPort — 1

```vb
# UO.ProxyPort — 1
#
# Liest den Proxyport des aktuellen Profils zur Prüfung von Host und Port.
#
# Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

SUB Main()
    # Main liefert den aktuellen Wert. Für proxy.example.invalid:1080: "proxy.example.invalid", 1080
    # und UseProxy = 1. Direkt: "", 0, 0. Die Beispieldomain ist kein erreichbarer Proxy.

    RETURN UO.ProxyPort()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Main liefert den aktuellen Wert. Für proxy.example.invalid:1080: "proxy.example.invalid", 1080 und UseProxy = 1. Direkt: "", 0, 0. Die Beispieldomain ist kein erreichbarer Proxy.

### UO.ProxyPort — 2

```vb
# UO.ProxyPort — 2
#
# Liest den Proxyport des aktuellen Profils zur Prüfung von Host und Port.
#
# Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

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

### UO.ProxyPort — 3

```vb
# UO.ProxyPort — 3
#
# Liest den Proxyport des aktuellen Profils zur Prüfung von Host und Port.
#
# Integer: konfigurierter Proxyport 1..65535, bei Direktverbindung 0; nicht der Spielserverport.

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

[Русский](API-UO-ProxyPort) · [English](API-UO-ProxyPort-en) · [Українська](API-UO-ProxyPort-uk) · [Français](API-UO-ProxyPort-fr) · [Deutsch](API-UO-ProxyPort-de) · [Italiano](API-UO-ProxyPort-it) · [Español](API-UO-ProxyPort-es) · [繁體中文](API-UO-ProxyPort-zh-tw) · [日本語](API-UO-ProxyPort-ja) · [한국어](API-UO-ProxyPort-ko)
