[Українська](UO-Topic-gameplay-settings) · [English](EN-UO-Topic-gameplay-settings) · [Русский](RU-UO-Topic-gameplay-settings) · [Deutsch](DE-UO-Topic-gameplay-settings) · [Français](FR-UO-Topic-gameplay-settings) · [Italiano](IT-UO-Topic-gameplay-settings) · [Español](ES-UO-Topic-gameplay-settings) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings) · [日本語](JA-UO-Topic-gameplay-settings) · [한국어](KO-UO-Topic-gameplay-settings)

# Ausführungszustand und Spieleinstellungen — 1

[Home](DE-Home) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

[1](DE-UO-Topic-gameplay-settings) · [2](DE-UO-Topic-gameplay-settings-Part-2) · [3](DE-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoCloseDoorDelayMs](#uoautoclosedoordelayms) — Verzögerung beim Türschließen.
- [UO.AutoCloseDoors](#uoautoclosedoors) — Türen hinter dem Spieler schließen.
- [UO.AutoNavigateAroundObstacles](#uoautonavigatearoundobstacles) — Hindernisse bei Step-Befehlen umgehen.
- [UO.ObstacleLookAhead](#uoobstaclelookahead) — Vorausschau auf dem Weg.
- [UO.ObstacleScanDistance](#uoobstaclescandistance) — seitliches Umgehungsbudget.
- [UO.ViewRange](#uoviewrange) — angeforderte Sichtweite.
- [UO.IgnoreDistanceCheck](#uoignoredistancecheck) — lokale Entfernungsprüfung überspringen.
- [UO.IgnoreStaminaCheck](#uoignorestaminacheck) — lokale Ausdauerschwelle überspringen.
- [UO.PauseScriptsOnDisconnect](#uopausescriptsondisconnect) — Pause bei Verbindungsverlust.
- [UO.SingleProcedureExecution](#uosingleprocedureexecution) — Zulassung einer einzigen Prozedur.
- [UO.SingleProcedurePerFile](#uosingleprocedureperfile) — Prozeduren derselben Datei nacheinander ausführen.

---

<a name="uo-autoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Українська](UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uoautoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uoautoclosedoordelayms)

<a name="uo-autoclosedoordelayms-signatures"></a>
### C#-Signaturen

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="uo-autoclosedoordelayms-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Türschließen.

<a name="uo-autoclosedoordelayms-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung beim Türschließen. Millisekunden. Der Wert wird auf 0…5000 begrenzt. |

Keine Parameter. → getter.

<a name="uo-autoclosedoordelayms-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `0`.

<a name="uo-autoclosedoordelayms-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-autoclosedoordelayms-behavior"></a>
### Tatsächliches Verhalten

Der Controller merkt sich eine durchquerte Tür und die Einstellungen ihres Besitzers. Er schließt nur eine beobachtete offene Tür aus erreichbarer Position. Stop verwirft ausstehende Aktionen; die Verzögerung ändert keine Serverregeln.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="uo-autoclosedoordelayms-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="uo-autoclosedoordelayms-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="uo-autoclosedoordelayms-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoCloseDoors](DE-UO-Topic-gameplay-settings#uoautoclosedoors)

---

<a name="uo-autoclosedoors"></a>
## UO.AutoCloseDoors

[Українська](UO-Topic-gameplay-settings#uoautoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uoautoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uoautoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uoautoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uoautoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uoautoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uoautoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uoautoclosedoors)

<a name="uo-autoclosedoors-signatures"></a>
### C#-Signaturen

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="uo-autoclosedoors-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Türen hinter dem Spieler schließen.

<a name="uo-autoclosedoors-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-autoclosedoors-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-autoclosedoors-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-autoclosedoors-behavior"></a>
### Tatsächliches Verhalten

Der Controller merkt sich eine durchquerte Tür und die Einstellungen ihres Besitzers. Er schließt nur eine beobachtete offene Tür aus erreichbarer Position. Stop verwirft ausstehende Aktionen; die Verzögerung ändert keine Serverregeln.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="uo-autoclosedoors-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="uo-autoclosedoors-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="uo-autoclosedoors-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uoautoclosedoordelayms)

---

<a name="uo-autonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Українська](UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles)

<a name="uo-autonavigatearoundobstacles-signatures"></a>
### C#-Signaturen

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="uo-autonavigatearoundobstacles-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Hindernisse bei Step-Befehlen umgehen.

<a name="uo-autonavigatearoundobstacles-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-autonavigatearoundobstacles-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-autonavigatearoundobstacles-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-autonavigatearoundobstacles-behavior"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="uo-autonavigatearoundobstacles-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="uo-autonavigatearoundobstacles-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="uo-autonavigatearoundobstacles-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uoobstaclescandistance) · [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uoobstaclelookahead)

---

<a name="uo-obstaclelookahead"></a>
## UO.ObstacleLookAhead

[Українська](UO-Topic-gameplay-settings#uoobstaclelookahead) · [English](EN-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Русский](RU-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Deutsch](DE-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Français](FR-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Italiano](IT-UO-Topic-gameplay-settings#uoobstaclelookahead) · [Español](ES-UO-Topic-gameplay-settings#uoobstaclelookahead) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoobstaclelookahead) · [日本語](JA-UO-Topic-gameplay-settings#uoobstaclelookahead) · [한국어](KO-UO-Topic-gameplay-settings#uoobstaclelookahead)

<a name="uo-obstaclelookahead-signatures"></a>
### C#-Signaturen

```csharp
int UO.ObstacleLookAhead();
void UO.ObstacleLookAhead(int value);
```

<a name="uo-obstaclelookahead-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Vorausschau auf dem Weg.

<a name="uo-obstaclelookahead-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Vorausschau auf dem Weg. Weltkacheln. Der Wert wird auf 0…5 begrenzt. |

Keine Parameter. → getter.

<a name="uo-obstaclelookahead-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="uo-obstaclelookahead-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-obstaclelookahead-behavior"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`InjectionRuntimeState.ObstacleLookAhead → BackNewbieNavigationRoute.IsClearAhead`.

<a name="uo-obstaclelookahead-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.ObstacleLookAhead();
UO.Print("ObstacleLookAhead: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleLookAhead(5);
UO.Print("Look-ahead: " + UO.ObstacleLookAhead());
UO.Print("Step result: " + UO.Step(2, false));
```

<a name="uo-obstaclelookahead-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ObstacleLookAhead
,ObstacleLookAhead 5
```

<a name="uo-obstaclelookahead-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uoobstaclescandistance)

---

<a name="uo-obstaclescandistance"></a>
## UO.ObstacleScanDistance

[Українська](UO-Topic-gameplay-settings#uoobstaclescandistance) · [English](EN-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Русский](RU-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Deutsch](DE-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Français](FR-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Italiano](IT-UO-Topic-gameplay-settings#uoobstaclescandistance) · [Español](ES-UO-Topic-gameplay-settings#uoobstaclescandistance) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoobstaclescandistance) · [日本語](JA-UO-Topic-gameplay-settings#uoobstaclescandistance) · [한국어](KO-UO-Topic-gameplay-settings#uoobstaclescandistance)

<a name="uo-obstaclescandistance-signatures"></a>
### C#-Signaturen

```csharp
int UO.ObstacleScanDistance();
void UO.ObstacleScanDistance(int value);
```

<a name="uo-obstaclescandistance-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — seitliches Umgehungsbudget.

<a name="uo-obstaclescandistance-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | seitliches Umgehungsbudget. Weltkacheln. Der Wert wird auf 0…5 begrenzt. |

Keine Parameter. → getter.

<a name="uo-obstaclescandistance-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `2`.

<a name="uo-obstaclescandistance-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-obstaclescandistance-behavior"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`InjectionRuntimeState.ObstacleScanDistance → bounded Step detour planner`.

<a name="uo-obstaclescandistance-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.ObstacleScanDistance();
UO.Print("ObstacleScanDistance: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(0);
UO.Print("No detour search: " + UO.ObstacleScanDistance());
UO.ObstacleScanDistance(3);
UO.Print("Lateral budget: " + UO.ObstacleScanDistance());
```

<a name="uo-obstaclescandistance-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ObstacleScanDistance
,ObstacleScanDistance 3
```

<a name="uo-obstaclescandistance-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoNavigateAroundObstacles](DE-UO-Topic-gameplay-settings#uoautonavigatearoundobstacles) · [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uoobstaclelookahead)

---

<a name="uo-viewrange"></a>
## UO.ViewRange

[Українська](UO-Topic-gameplay-settings#uoviewrange) · [English](EN-UO-Topic-gameplay-settings#uoviewrange) · [Русский](RU-UO-Topic-gameplay-settings#uoviewrange) · [Deutsch](DE-UO-Topic-gameplay-settings#uoviewrange) · [Français](FR-UO-Topic-gameplay-settings#uoviewrange) · [Italiano](IT-UO-Topic-gameplay-settings#uoviewrange) · [Español](ES-UO-Topic-gameplay-settings#uoviewrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoviewrange) · [日本語](JA-UO-Topic-gameplay-settings#uoviewrange) · [한국어](KO-UO-Topic-gameplay-settings#uoviewrange)

<a name="uo-viewrange-signatures"></a>
### C#-Signaturen

```csharp
int UO.ViewRange();
void UO.ViewRange(int value);
```

<a name="uo-viewrange-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — angeforderte Sichtweite.

<a name="uo-viewrange-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | angeforderte Sichtweite. Weltkacheln. Der Wert wird auf 5…24 begrenzt. |

Keine Parameter. → getter.

<a name="uo-viewrange-returns"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `18`.

<a name="uo-viewrange-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-viewrange-behavior"></a>
### Tatsächliches Verhalten

Der Client sendet eine Sichtweitenanforderung `0xC8`: das Maximum aus GUI, aktiven Skripten und ausdrücklich festgelegter Chat-Sichtweite. Beim Ende eines Besitzers entfällt dessen Anfrage. Die Serverbestätigung begrenzt aufbewahrte Objekte, ohne GUI-/Skriptwerte umzuschreiben. `FindDistance` bleibt getrennt.

`YokoGameplayContexts.RefreshSessionViewRange → Send_ClientViewRange (0xC8) → World.EffectiveObjectViewRange`.

<a name="uo-viewrange-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.ViewRange();
UO.Print("ViewRange: " + current);
```

```csharp
UO.FindDistance(7);
UO.ViewRange(22);
UO.Print("Visibility: " + UO.ViewRange());
UO.Print("Find distance is separate: " + UO.FindDistance());
UO.Wait(2500);
```

<a name="uo-viewrange-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,ViewRange
,ViewRange 22
```

<a name="uo-viewrange-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-ignoredistancecheck"></a>
## UO.IgnoreDistanceCheck

[Українська](UO-Topic-gameplay-settings#uoignoredistancecheck) · [English](EN-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Français](FR-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignoredistancecheck) · [Español](ES-UO-Topic-gameplay-settings#uoignoredistancecheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignoredistancecheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignoredistancecheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignoredistancecheck)

<a name="uo-ignoredistancecheck-signatures"></a>
### C#-Signaturen

```csharp
bool UO.IgnoreDistanceCheck();
void UO.IgnoreDistanceCheck(bool value);
```

<a name="uo-ignoredistancecheck-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — lokale Entfernungsprüfung überspringen.

<a name="uo-ignoredistancecheck-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-ignoredistancecheck-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-ignoredistancecheck-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-ignoredistancecheck-behavior"></a>
### Tatsächliches Verhalten

Das Flag überspringt entsprechende lokale Entfernungsprüfungen beim Aufheben/Ziehen und Follow. Es lädt keine unbekannten Objekte; `DropCheckCoord` und Serverprüfungen gelten weiter.

`InjectionRuntimeState.IgnoreDistanceCheck → GameActions.PickUp / NativeFollowController`.

<a name="uo-ignoredistancecheck-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.IgnoreDistanceCheck();
UO.Print("IgnoreDistanceCheck: " + current);
```

```csharp
bool previous = UO.IgnoreDistanceCheck();
UO.IgnoreDistanceCheck(true);
UO.Print("Local distance override: " + UO.IgnoreDistanceCheck());
UO.IgnoreDistanceCheck(previous);
```

<a name="uo-ignoredistancecheck-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,IgnoreDistanceCheck
,IgnoreDistanceCheck true
```

<a name="uo-ignoredistancecheck-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-ignorestaminacheck"></a>
## UO.IgnoreStaminaCheck

[Українська](UO-Topic-gameplay-settings#uoignorestaminacheck) · [English](EN-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Русский](RU-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Deutsch](DE-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Français](FR-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Italiano](IT-UO-Topic-gameplay-settings#uoignorestaminacheck) · [Español](ES-UO-Topic-gameplay-settings#uoignorestaminacheck) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uoignorestaminacheck) · [日本語](JA-UO-Topic-gameplay-settings#uoignorestaminacheck) · [한국어](KO-UO-Topic-gameplay-settings#uoignorestaminacheck)

<a name="uo-ignorestaminacheck-signatures"></a>
### C#-Signaturen

```csharp
bool UO.IgnoreStaminaCheck();
void UO.IgnoreStaminaCheck(bool value);
```

<a name="uo-ignorestaminacheck-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — lokale Ausdauerschwelle überspringen.

<a name="uo-ignorestaminacheck-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-ignorestaminacheck-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `true`.

<a name="uo-ignorestaminacheck-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-ignorestaminacheck-behavior"></a>
### Tatsächliches Verhalten

Für diesen Lauf setzt true `moveCheckStamina=0`, false setzt 1. Das Durchqueren von Figuren nutzt den eigenen Schwellwert `moveThroughNPC`; GUI IgnoreStamina ersetzt ihn nicht. Der Server kann Bewegung ablehnen.

`InjectionRuntimeState.MoveCheckStamina → ScriptGameActionContext → PlayerMobile.Walk / Pathfinder`.

<a name="uo-ignorestaminacheck-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.IgnoreStaminaCheck();
UO.Print("IgnoreStaminaCheck: " + current);
```

```csharp
UO.IgnoreStaminaCheck(true);
UO.moveThroughNPC(1000);
UO.Print("Ignore stamina: " + UO.IgnoreStaminaCheck());
UO.Print("NPC threshold: " + UO.moveThroughNPC());
```

<a name="uo-ignorestaminacheck-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,IgnoreStaminaCheck
,IgnoreStaminaCheck false
```

<a name="uo-ignorestaminacheck-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-pausescriptsondisconnect"></a>
## UO.PauseScriptsOnDisconnect

[Українська](UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [English](EN-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [Русский](RU-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [Deutsch](DE-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [Français](FR-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [Italiano](IT-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [Español](ES-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [日本語](JA-UO-Topic-gameplay-settings#uopausescriptsondisconnect) · [한국어](KO-UO-Topic-gameplay-settings#uopausescriptsondisconnect)

<a name="uo-pausescriptsondisconnect-signatures"></a>
### C#-Signaturen

```csharp
bool UO.PauseScriptsOnDisconnect();
void UO.PauseScriptsOnDisconnect(bool value);
```

<a name="uo-pausescriptsondisconnect-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Pause bei Verbindungsverlust.

<a name="uo-pausescriptsondisconnect-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-pausescriptsondisconnect-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-pausescriptsondisconnect-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="uo-pausescriptsondisconnect-behavior"></a>
### Tatsächliches Verhalten

Nach Verbindungsverlust pausieren Kontrollpunkte diesen Lauf nur bei true. Standardmäßig false erlaubt unabhängige Verbindungsbefehle. Der Besitzer eines ausdrücklichen Disconnect kann sein folgendes Connect erreichen.

`YokoRunningScript.ExecutionState → ApplyDisconnectPauseState → cooperative checkpoints`.

<a name="uo-pausescriptsondisconnect-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.PauseScriptsOnDisconnect();
UO.Print("PauseScriptsOnDisconnect: " + current);
```

```csharp
UO.PauseScriptsOnDisconnect(false);
UO.Print("This run may issue connection commands while offline.");
UO.Print("Pause policy: " + UO.PauseScriptsOnDisconnect());
```

<a name="uo-pausescriptsondisconnect-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,PauseScriptsOnDisconnect
,PauseScriptsOnDisconnect false
```

<a name="uo-pausescriptsondisconnect-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureexecution"></a>
## UO.SingleProcedureExecution

[Українська](UO-Topic-gameplay-settings#uosingleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uosingleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uosingleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
### C#-Signaturen

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Zulassung einer einzigen Prozedur.

<a name="uo-singleprocedureexecution-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

Diese API-Optionen gehören zum Ausführungskontext des Skripts. Für die drei Kontrollkästchen der Oberfläche gelten eigene [Startregeln für AutoLoad](DE-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
### Tatsächliches Verhalten

Der Manager prüft neue Prozeduranfragen. true lehnt die Zulassung ab, solange eine andere Prozedur läuft, pausiert oder stoppt; vorhandene Läufe werden nicht beendet.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.SingleProcedureExecution();
UO.Print("SingleProcedureExecution: " + current);
```

```csharp
UO.SingleProcedureExecution(true);
int Square(int value) => value * value;
UO.Print("Ordinary C# call: " + Square(7));
UO.Print("Launch policy: " + UO.SingleProcedureExecution());
```

<a name="uo-singleprocedureexecution-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

---

<a name="uo-singleprocedureperfile"></a>
## UO.SingleProcedurePerFile

[Українська](UO-Topic-gameplay-settings#uosingleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uosingleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uosingleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
### C#-Signaturen

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Prozeduren derselben Datei nacheinander ausführen.

<a name="uo-singleprocedureperfile-parameters"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

Diese API-Optionen gehören zum Ausführungskontext des Skripts. Für die drei Kontrollkästchen der Oberfläche gelten eigene [Startregeln für AutoLoad](DE-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureperfile-behavior"></a>
### Tatsächliches Verhalten

Verwaltete Prozeduren derselben Datei nutzen eine abbrechbare Zulassungswarteschlange. Das Warten blockiert den Spielthread nicht. Gewöhnliche direkte C#-Methodenaufrufe bleiben unverändert.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
