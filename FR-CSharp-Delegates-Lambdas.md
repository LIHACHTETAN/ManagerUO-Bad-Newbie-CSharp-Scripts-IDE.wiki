[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Délégués, lambdas et fermetures

[Manuel C#](FR-CSharp-Language-Manual) · [Exemples UO](FR-Runtime-API-Alphabetical-Index)

Le délégué stocke la fonction appelée d'une signature spécifique. `Action` ne renvoie pas de résultat, `Func` en renvoie un, `Predicate<T>` renvoie `bool`. Lambda s'écrit `arguments => expression` ou block. La variable capturée appartient à la fermeture, donc changer sa valeur affecte les appels ultérieurs.




<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Résultat:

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

Une méthode peut être transmise en tant que groupe de méthodes lorsque sa signature correspond au délégué. `static`-lambda ne capture pas le contexte local. Pour un lambda renvoyant une tâche, utilisez `Func<Task>` ou `Func<T,Task>` et attendez la tâche ; `async void` est laissé aux gestionnaires d'événements nécessitant `void`.

Documentation officielle : [Délégués, Lambdas et fermetures - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

