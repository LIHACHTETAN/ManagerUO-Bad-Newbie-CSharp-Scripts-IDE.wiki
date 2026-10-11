[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Delegati, lambda e chiusure

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Il delegato memorizza la funzione chiamata di una firma specifica. `Action` non restituisce un risultato, `Func` ne restituisce uno, `Predicate<T>` restituisce `bool`. Lambda è scritto come `arguments => expression` o blocco. La variabile catturata appartiene alla chiusura, quindi la modifica del suo valore influisce sulle chiamate successive.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Risultato:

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

Un metodo può essere passato come gruppo di metodi quando la sua firma corrisponde al delegato. `static`-lambda non cattura il contesto locale. Per un lambda che restituisce un'attività, utilizzare `Func<Task>` o `Func<T,Task>` e attendere l'attività; `async void` è lasciato ai gestori di eventi che richiedono `void`.

Documentazione ufficiale: [Delegati, Lambda e chiusure - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

