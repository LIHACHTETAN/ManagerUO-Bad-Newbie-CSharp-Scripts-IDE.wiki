[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Delegados, lambdas y cierres

[Manual C#](ES-CSharp-Language-Manual) · [Ejemplos UO](ES-Runtime-API-Alphabetical-Index)

El delegado almacena la función llamada de una firma específica. `Action` no devuelve un resultado, `Func` devuelve uno, `Predicate<T>` devuelve `bool`. Lambda se escribe como `arguments => expression` o bloque. La variable capturada pertenece al cierre, por lo que cambiar su valor afecta las llamadas posteriores.




<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Resultado:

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

Un método se puede pasar como grupo de métodos cuando su firma coincide con la del delegado. `static`-lambda no captura el contexto local. Para una lambda que devuelve una tarea, use `Func<Task>` o `Func<T,Task>` y espere la tarea; `async void` se deja a los controladores de eventos que requieren `void`.

Documentación oficial: [Delegados, Lambdas y cierres - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

