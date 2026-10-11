[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Delegates, lambdas and closures

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

The delegate stores the called function of a specific signature. `Action` does not return a result, `Func` returns one, `Predicate<T>` returns `bool`. Lambda is written as `arguments => expression` or block. The captured variable belongs to the closure, so changing its value affects subsequent calls.




<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Result:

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

A method can be passed as a method group when its signature matches the delegate. `static`-lambda does not capture local context. For a task-returning lambda, use `Func<Task>` or `Func<T,Task>` and wait for the task; `async void` is left to event handlers requiring `void`.

Official Documentation: [Delegates, Lambdas, and Closures - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

