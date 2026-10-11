[Українська](CSharp-Enums) · [Русский](RU-CSharp-Enums) · [English](EN-CSharp-Enums) · [Deutsch](DE-CSharp-Enums) · [Français](FR-CSharp-Enums) · [Italiano](IT-CSharp-Enums) · [Español](ES-CSharp-Enums) · [繁體中文](ZH-TW-CSharp-Enums) · [日本語](JA-CSharp-Enums) · [한국어](KO-CSharp-Enums)

# Aufzählungen und Bitflags

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`enum` gibt benannte Ganzzahlwerte an. Es lässt sich bequem für Szenariozustände verwenden. Bitflags haben typischerweise Zweierpotenzen und ein `[Flags]`-Attribut. Das Konvertieren einer Zahl in eine Enumeration garantiert nicht, dass der Wert deklariert wird.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

Ergebnis:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

```csharp
enum ScriptMode { Idle, Searching, Completed }
ScriptMode mode = ScriptMode.Searching;
UO.Print(mode.ToString());
```

```csharp
[Flags]
enum Checks { None = 0, Health = 1, Weight = 2, Target = 4 }
Checks enabled = Checks.Health | Checks.Weight;
bool checkHealth = (enabled & Checks.Health) != 0;
UO.Print($"Enabled={enabled}, health={checkHealth}");
```

Verwenden Sie für die Schnittstelle eindeutige Statusnamen. Der `Completed`-Wert beschreibt Ihren Algorithmusstatus und bestätigt nicht automatisch die Antwort des Spieleservers.

Offizielle Dokumentation: [Aufzählungen und Bitflags – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum).

