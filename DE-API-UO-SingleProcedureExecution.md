<a name="uo-singleprocedureexecution"></a>
# UO.SingleProcedureExecution

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-singleprocedureexecution)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureexecution) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureexecution)

<a name="uo-singleprocedureexecution-signatures"></a>
## C#-Signaturen

```csharp
bool UO.SingleProcedureExecution();
void UO.SingleProcedureExecution(bool value);
```

<a name="uo-singleprocedureexecution-purpose"></a>
## Zweck

Ohne Argument lesen; mit einem Argument ändern — Zulassung einer einzigen Prozedur.

<a name="uo-singleprocedureexecution-parameters"></a>
## Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="uo-singleprocedureexecution-returns"></a>
## Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="uo-singleprocedureexecution-ownership"></a>
## Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

Diese API-Optionen gehören zum Ausführungskontext des Skripts. Für die drei Kontrollkästchen der Oberfläche gelten eigene [Startregeln für AutoLoad](DE-AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureexecution-behavior"></a>
## Tatsächliches Verhalten

Der Manager prüft neue Prozeduranfragen. true lehnt die Zulassung ab, solange eine andere Prozedur läuft, pausiert oder stoppt; vorhandene Läufe werden nicht beendet.

`ProcedureLaunchRequest.ExecutionState → RejectOverlappingProcedure / TryAddRunning`.

<a name="uo-singleprocedureexecution-examples"></a>
## Eigenständige Beispiele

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
## Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,SingleProcedureExecution
,SingleProcedureExecution true
```

<a name="uo-singleprocedureexecution-related"></a>
## Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)
