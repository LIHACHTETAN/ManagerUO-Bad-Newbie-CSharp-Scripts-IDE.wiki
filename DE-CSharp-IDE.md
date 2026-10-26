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

Pause und Stopp interagieren mit kontrollierten Ausführungspunkten. Ein willkürlicher Blockierungsaufruf an eine Bibliothek eines Drittanbieters erfordert native Abbruchunterstützung. Das Eingeben und Beenden beliebiger Methoden von Drittanbietern, das Beobachten lokaler Variablen und das Auswerten beliebiger Ausdrücke erfordern einen separaten CLR-Debugger; Diese Möglichkeiten werden hier nicht umgesetzt. Zeile für Zeile `Step` sollte nicht als vollständig betrachtet werden `StepInto`/`StepOut`.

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
