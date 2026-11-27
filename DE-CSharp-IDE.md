[Українська](CSharp-IDE) · [Русский](RU-CSharp-IDE) · [English](EN-CSharp-IDE) · [Deutsch](DE-CSharp-IDE) · [Français](FR-CSharp-IDE) · [Italiano](IT-CSharp-IDE) · [Español](ES-CSharp-IDE) · [繁體中文](ZH-TW-CSharp-IDE) · [日本語](JA-CSharp-IDE) · [한국어](KO-CSharp-IDE)

# C# Scripts IDE

Der Monaco-Editor läuft in der Eclipse Theia-Shell. Roslyn bietet Kompilierungsprüfung, aktuelle Hinweise zum Ersetzen von Snippets, Informationen zum Hover-Typ, Sprung zur Definition, Dateistruktur und Überladungssignaturen.

## Erstellen, öffnen und speichern

| Formatieren | So verwenden Sie |
| --- | --- |
| `.csx` | C#-Szenario der aktuellen Spielsitzung. `UO`, `Args`, `Cancellation`, `WaitAsync` und `Checkpoint` sind verfügbar. |
| `.cs` | Ein typisches vollständiges C#-Programm mit Namespaces und Klassen: `ICSharpScript`, `Main` oder Operatoren der obersten Ebene. |
| `.csproj` | Projekt SDK mit `NuGet`, `ProjectReference` und normalem Build/Run. |
| `.sln`, `.slnx` | Textdateien im Arbeitsbereich: Öffnen und Speichern. Es handelt sich nicht um eigenständige Skripte, die ausgeführt werden können. |
| `.dll` | Eine verwaltete Assembly mit ausführbarem Skripteinstieg kann als Artefakt laufen. Bibliotheken ohne Einstieg werden über Reference/HintPath oder #r eingebunden. Übertragen Sie nach Compile auch die .dll.csharp.json und Abhängigkeiten. |
| `.cse` | Geschütztes Skript: Run benötigt kein Passwort; Schutz und Wiederherstellung des Quelltexts mit Decrypt benötigen ein Passwort. |
| Andere Textformate | Erstellen, öffnen und speichern Sie mit der ursprünglichen Erweiterung, ohne sie in `.csx` umbenennen zu müssen. |
| Binärformate | Verfügbare Anzeige oder zugehörige Anwendung. Binäre Daten nicht als C#-Text dekodieren oder speichern. |

## Arbeiten mit dem Skript

- Erstellen Sie eine Datei im ausgewählten Format oder öffnen Sie eine vorhandene.
- `Validate` zeigt Kompilierungsfehler an.
- `Run` führt ein unterstütztes Skript oder Projekt in der aktuellen Sitzung aus.
- `Pause`/`Resume` steuert die aktuelle Ausführung; `Stop` bittet um Stornierung.
- Tooltips nach `UO.` zeigen Spielmethoden, nach der Variable - Mitglieder ihres C#-Typs. Beim Schweben werden Informationen zum Typ und zur Signatur angezeigt; Wenn Sie zur Definition gehen, wird die entsprechende Codestelle geöffnet.

## Debuggen nach Quellcodezeilen

Für `.csx` und reguläres `.cs` sind Stopp bei der ersten ausführbaren Zeile, aktuelle Datei und Zeile, Haltepunkte, `Pause`/`Continue`, Gehe zur nächsten Zeile (`Step`) und Abbrechen (`Stop`) verfügbar.

Pause und Stopp wirken an Kontrollpunkten im Quellcode. Ein blockierender Aufruf einer fremden Bibliothek benötigt eigene Unterstützung für den Abbruch. `Step` geht zur nächsten instrumentierten Quellcodezeile; beliebiges `StepInto`/`StepOut` erfordert einen verwalteten Debugger.

## Variablenaufnahmen des ausgewählten Laufs

`Locals` sowie Felder und Konstanten des C#-Quellcodes zeigen Aufnahmen, die der laufende instrumentierte Code an Kontrollpunkten erfasst hat. Wählen Sie den tatsächlichen Lauf und Quellcoderahmen: Seine Werte gehören nur zu diesem Lauf, auch bei parallel laufenden Skripten. Eine Aufnahme bleibt während der Pause stabil; nach Abschluss bleiben die zuletzt erfassten Werte erhalten.

Die Vorschau verwendet kopierte Daten und ruft keine benutzerdefinierten Getter, Enumerator-Methoden, `ToString` oder beliebigen Ausdrücke auf. Es werden Quellcoderahmen gezeigt, kein vollständiger CLR-Stapel. Zeiger-, `ref`-, ref-like- und nicht erfasste Werte sind als nicht verfügbar markiert. `Watch` liest nur einen erfassten Bezeichner im gewählten C#-Gültigkeitsbereich; Ausdrücke wie `count + 1` und Methodenaufrufe werden nicht ausgewertet.

Vollständiges Beispiel `inspection.csx`: Starten Sie Debug und setzen Sie einen Haltepunkt bei `UO.Print`. Prüfen Sie `count`, `state` und `limit`; geben Sie in `Watch` einen erfassten Namen wie `count` ein.

~~~csharp
const int limit = 3;
int count = 2;
string state = "ready";
UO.Print(state + ": " + count + "/" + limit);
~~~

## Fehler des aktuellen Startversuchs

Ein geladenes Skript behält seine Fehler nach Abschluss und Bearbeitung bis zum nächsten Startversuch. Ein neuer Versuch löscht nur die bisherigen Fehler der zugehörigen Datei und zeigt die Fehler dieses Versuchs; nach einem erfolgreichen Lauf bleibt ihre Liste leer. Bei Projekten gehört die Diagnose zur gestarteten `.csproj`, auch wenn der Fehler in einer anderen Quelldatei liegt. Entladen löscht die Fehler dieses Besitzers; Fehler anderer Skripte bleiben erhalten. Verspätete Antworten älterer Läufe oder Prüfungen werden verworfen. Noch nie gestartete Dokumente behalten die laufende Prüfung des Editors.

Die Editordatei und das Autorun-Set werden separat verwaltet. Um das nächste Mal auszuführen, wenn Sie das Managerprofil starten, speichern Sie das unterstützte Skript im Skriptsatz dieses Profils.

[Programmstruktur](DE-CSharp-Structure) · [Handbuch C#](DE-CSharp-Language-Manual) · [Vollständige Referenz C#](DE-CSharp-Complete-Reference) · [Spielbefehle](DE-UO-API-by-Topic)

<!-- CSharp-ENTRY-START -->
In gewöhnlichem `.cs`- oder `.csproj`-Code hat `Main` beziehungsweise der Code auf oberster Ebene Vorrang, auch wenn die Assembly `ICSharpScript` enthält. Ohne ausführbaren Einstiegspunkt ist genau eine öffentliche, nicht abstrakte `ICSharpScript`-Klasse mit öffentlichem parameterlosem Konstruktor erforderlich. Auf die Spiel-API greifen Sie über einen übergebenen Kontext oder `CSharpScriptContext.Current` zu; eine nicht deklarierte globale Variable `UO` ist nicht verfügbar.
<!-- CSharp-ENTRY-END -->

<!-- CSHARP-ARTIFACT-GUIDES -->

- [C# kompilieren und dekompilieren](DE-CSharp-Compile-and-Decompile)
- [Geschützte C# Skripte und Passwort](DE-CSharp-Protected-Scripts)


<!-- SHARED_CSHARP_SESSION -->

Client und Full_Client enthalten C#-Skripte und AutoLoad und verwenden mit Manager eine gemeinsame Sitzung. Beim Schließen und erneuten Öffnen des Spielfensters bleiben Verbindung und laufende Skripte erhalten. Die integrierte C# Scripts IDE ist in Full_Client verfügbar. Im normalen Client steuern Sie Skripte über Manager und Macros; C# und AutoLoad lassen sich in Bad Newbie ein- und ausschalten.


[Info / Hide / Mount / Global](DE-Information-and-Shared-Globals)

[Befehlsmodi und Offline-IDE](DE-Command-Modes-and-Offline-IDE)
<!-- MANAGER-NATIVE-API-OBSERVATION -->

In Manager öffnet der Tab Skripte unter der Charaktertabelle die Fehlersuche. Die Ansicht zeigt tatsächlich ausgeführte native UO-Befehle, Parameter, Ergebnisse und Fehler. Wählen Sie eine Zeile für die Parameter. Die Beobachtung beginnt beim Öffnen ohne Skriptneustart. Direkt in C# behandelte Vorgänge, darunter UO.Wait, erscheinen möglicherweise nicht in dieser Liste. Die Skriptausgabe ist separat verfügbar.

<!-- CSHARP-ENTRY-SELECTION -->
## Main und die gewählte Datei

Schreiben Sie Befehle direkt in eine .csx-Datei. Main bezeichnet in der Ausführungsliste den Hauptlauf. .cs unterstützt Anweisungen auf oberster Ebene, static Main oder ICSharpScript. Start, Pause und Stop betreffen Datei und Lauf der aktuellen Auswahl. Bei einer geladenen, noch nicht gestarteten Datei sind Pause und Stop deaktiviert.


<!-- CSHARP-COMPILER-SAFETY -->
## Gültiger C#-Code hat Vorrang vor der Variablenanzeige

Die C#-Regeln werden anhand des ursprünglichen Benutzercodes geprüft. Echte Compilerfehler behalten die ursprüngliche Datei, Zeile und Spalte; erzeugter Anzeigecode darf keine Fehler in gültigen Code einführen.

Eine lokale Konstante wird erst nach ihrer Deklaration erfasst, wenn sie im aktuellen Gültigkeitsbereich gelesen werden darf. Ein nicht verfügbarer Wert wird ausgelassen und kann an einem späteren Kontrollpunkt erscheinen. Für Feldkonstanten gelten weiterhin die normalen C#-Regeln.

Ist die Variablenanzeige mit einem Konstrukt unvereinbar, wird ohne das Lesen von Werten erneut kompiliert. Kontrollpunkte zur Ausführungssteuerung bleiben erhalten, sofern sie korrekt eingefügt werden können. Als letzter Rückfall dient der ursprüngliche C#-Code ohne erzeugte Umformungen: In diesem Modus fehlen Aufnahmen lokaler C#-Variablen/Felder und Quellcode-Kontrollpunkte für `Pause`/`Step`. Der gemeinsame Speicher von `UO.SetGlobal`/`UO.GetGlobal` ist von der Anzeige lokaler Variablen unabhängig.

Dieses vollständige `.csx`-Beispiel gibt `5` aus. Der Debugger liest die lokale Konstante `limit` nicht vor ihrer Deklaration.

~~~csharp
int CalculateTotal()
{
    int value = 2;
    const int limit = 3;
    return value + limit;
}

UO.Print(CalculateTotal());
~~~


<!-- CSHARP-RUNNING-AND-PROCEDURES -->
## Große Dateien und Werteinspektion

`.cs` und `.csproj` bleiben normales, vollständiges C#. Würden wiederholte Variablenaufnahmen den erzeugten Code übermäßig vergrößern, entfällt nur die optionale Werterfassung. Dieser Modus behält Ausführungskontrollpunkte, Haltepunkte und Pause/Step/Stop bei; Quelllänge, Syntax und Ausführung werden nicht begrenzt. Locals und Felder können fehlen; Werte eines früheren Laufs werden nicht eingesetzt. Gemeinsame UO-Werte über `UO.SetGlobal`/`UO.GetGlobal` bleiben unabhängig verfügbar.

## Eine Fehlermeldung lesen

Problems, Editorhinweise und die erweiterte Meldung behalten den tatsächlichen Fehlercode und Text sowie Datei, Zeile und Spalte. Ursachen, belegbare Erwartungen und Beispiele erscheinen in der gewählten Sprache. Ein Token wird nur mit passender Quellaufnahme gezeigt; die aktuelle Editorzeile kann bereits abweichen. Ein Beispiel erläutert eine Fehlerkategorie und ist keine garantierte automatische Korrektur. Native Fehler behalten ihren Ursprung; eine Erwähnung von `CSxxxx` macht daraus keinen Compilerfehler.

## Ausdrücklich geöffnete Skripte

Eine ausdrücklich geladene Datei in einem Unterordner behält ihren ausführbaren Main-Eintrag nach einer Katalogaktualisierung. Die Arbeitsbereichsindizierung lädt oder startet allein keine anderen Dokumente. Eine Katalogaktualisierung ist kein Entladebefehl.

## Zwei unabhängige Prozeduroptionen

Diese API-Optionen gehören zum Ausführungskontext des Skripts. Für die drei Kontrollkästchen der Oberfläche gelten eigene [Startregeln für AutoLoad](DE-AutoLoad-and-Macros#autoload-launch-rules).

Der Manager prüft neue Prozeduranfragen. true lehnt die Zulassung ab, solange eine andere Prozedur läuft, pausiert oder stoppt; vorhandene Läufe werden nicht beendet.

Verwaltete Prozeduren derselben Datei nutzen eine abbrechbare Zulassungswarteschlange. Das Warten blockiert den Spielthread nicht. Gewöhnliche direkte C#-Methodenaufrufe bleiben unverändert.

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

~~~csharp
UO.SingleProcedureExecution(false);
UO.SingleProcedurePerFile(true);
{
    using var healing = Callbacks.Register("Healing", async _ => { UO.Print("healing-start"); await WaitAsync(200); UO.Print("healing-end"); });
    using var weapon = Callbacks.Register("Weapon", _ => { UO.Print("weapon"); return System.Threading.Tasks.Task.CompletedTask; });
    UO.Exec("Healing");
    UO.Exec("Weapon");
    while (UO.FunRunning("Healing") != 0 || UO.FunRunning("Weapon") != 0)
        await WaitAsync(10);
}
~~~

## Eigenständige C#-Sprachbeispiele

Die lokalen Client- und Full_Client-Quellprojekte enthalten 22 lesbare eigenständige Programme unter `Project_Client/tests/CSharpLanguageSemantics/Scripts` und `Project_Full/tests/CSharpLanguageSemantics/Scripts`. Erwartete Ergebnisse stehen in `language-cases.json`. Die Matrix enthält 88 Fälle: Quelltext oder serialisierte kompilierte Form, jeweils mit ein- und ausgeschalteter Beobachtung. Dies sind konkrete Sprachbeispiele, keine Bestätigung aller möglichen Programme oder der gesamten .NET-API.

<!-- CSHARP-CANCELLATION-CLEANUP -->
## CLR-Abbruchhandler

Direkte Aufrufe von CancellationToken.Register und UnsafeRegister erhalten die Bereinigung bei Block- und Ausdrucks-Callbacks, Methodengruppen und Delegate-Variablen. Andere normale Skriptausführungen beachten weiterhin Stop.

Indirekte Registrierungen über Registrar-Delegates, dynamic, Reflection, externe Bibliotheken oder Expression Trees werden nicht automatisch umgeschrieben. Für diesen Callback kann ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup explizit verwendet werden, wie im zweiten vollständigen Beispiel. Dies ist eine Bereinigungs-API und keine eigene Sprachsyntax.

Nach Stop bleiben UO-Spielbefehle gesperrt. CLR-Bereinigung kann Ressourcen freigeben. CancelAsync wartet nicht auf das Ende eines async void Callbacks; dessen Fortsetzung ist separate CLR-Arbeit.

Direkte Registrierung; beim Abbruch entsteht cleanup-direct.log neben dem Programm.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-direct.log");
    using var registration = Cancellation.Register(() =>
    {
        System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    });
    while (true)
        await WaitAsync(100);
}
~~~

Expliziter Wrapper für einen indirekten Registrar-Aufruf; cleanup-indirect.log liegt ebenfalls neben dem Programm.

~~~csharp
{
    var log = System.IO.Path.Combine(System.AppContext.BaseDirectory, "cleanup-indirect.log");
    System.Action cleanup = () => System.IO.File.AppendAllText(log, "cleanup" + System.Environment.NewLine);
    System.Func<System.Action, System.Threading.CancellationTokenRegistration> register = Cancellation.Register;
    using var registration = register(
        global::ClassicUO.CSharp.CSharpExecutionScope.CancellationCleanup(cleanup)!);
    while (true)
        await WaitAsync(100);
}
~~~
<!-- /CSHARP-CANCELLATION-CLEANUP -->

<!-- /CSHARP-RUNNING-AND-PROCEDURES -->
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

[Spielsitzung und Wiederverbindung](DE-Sessions-and-Reconnect) · [Fehlernummern und Fehlerbehebung](DE-Errors)
