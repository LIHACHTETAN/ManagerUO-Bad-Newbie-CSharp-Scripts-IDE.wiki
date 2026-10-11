[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Delegierte, Lambdas und Schließungen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Der Delegat speichert die aufgerufene Funktion einer bestimmten Signatur. `Action` gibt kein Ergebnis zurück, `Func` gibt eins zurück, `Predicate<T>` gibt `bool` zurück. Lambda wird als `arguments => expression` oder Block geschrieben. Die erfasste Variable gehört zum Abschluss, daher wirkt sich eine Änderung ihres Werts auf nachfolgende Aufrufe aus.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
Func<int, int, int> add = (left, right) => left + right;
Action<string> report = text => UO.Print(text);
report($"Total={add(2, 3)}");
```

```csharp
int count = 0;
Action next = () => count++;
next();
next();
UO.Print($"Count={count}");
```

Eine Methode kann als Methodengruppe übergeben werden, wenn ihre Signatur mit dem Delegaten übereinstimmt. `static`-lambda erfasst keinen lokalen Kontext. Verwenden Sie für ein von einer Aufgabe zurückgegebenes Lambda `Func<Task>` oder `Func<T,Task>` und warten Sie auf die Aufgabe. `async void` wird Ereignishandlern überlassen, die `void` benötigen.

Offizielle Dokumentation: [Delegierte, Lambdas und Abschlüsse – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

