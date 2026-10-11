[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Делегаты, лямбды и замыкания

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Делегат хранит вызываемую функцию определённой сигнатуры. `Action` не возвращает результат, `Func` возвращает его, `Predicate<T>` возвращает `bool`. Лямбда записывается как `arguments => expression` или блок. Захваченная переменная принадлежит замыканию, поэтому изменение её значения влияет на последующие вызовы.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Результат:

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

Метод можно передать как method group, когда его сигнатура соответствует делегату. `static`-лямбда не захватывает локальный контекст. Для возвращающей задачу лямбды используйте `Func<Task>` или `Func<T,Task>` и ожидайте задачу; `async void` оставляют обработчикам событий, требующим `void`.

Официальная документация: [Делегаты, лямбды и замыкания — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

