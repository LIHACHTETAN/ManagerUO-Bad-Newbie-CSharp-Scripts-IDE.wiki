[Українська](CSharp-Loops) · [Русский](RU-CSharp-Loops) · [English](EN-CSharp-Loops) · [Deutsch](DE-CSharp-Loops) · [Français](FR-CSharp-Loops) · [Italiano](IT-CSharp-Loops) · [Español](ES-CSharp-Loops) · [繁體中文](ZH-TW-CSharp-Loops) · [日本語](JA-CSharp-Loops) · [한국어](KO-CSharp-Loops)

# Schleifen, Pause, Weiterfahren und Zurückkehren

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`for` spezifiziert die anfängliche Aktion, Bedingung und Änderung; `foreach` iteriert durch die Sequenz; `while` prüft die Bedingung vor der Iteration; `do` – danach. `break` beendet die Schleife, `continue` fährt mit der nächsten Iteration fort, `return` beendet die Methode oder das Skript.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

Ergebnis:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

```csharp
for (int attempt = 1; attempt <= 3; attempt++)
{
    UO.Print($"Attempt {attempt}");
    await WaitAsync(100);
}
```

```csharp
string[] names = ["self", "backpack", "lasttarget"];
foreach (string name in names)
{
    if (name == "backpack") continue;
    UO.Print(UO.GetSerial(name));
}
```

```csharp
int left = 3;
while (left > 0)
{
    left--;
    await WaitAsync(50);
}
do
{
    UO.Print("Runs at least once");
} while (false);
```

Unendliche Hintergrundskripte sollten eine klare Stopp- und Wartebedingung haben, wenn sie auf einen externen Status warten. `goto` existiert in der Sprache, aber reguläre Schleifen und Methoden sind normalerweise klarer.

Offizielle Dokumentation: [Schleifen, Unterbrechung, Fortsetzung und Rückkehr – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements).

