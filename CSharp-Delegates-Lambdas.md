[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# Делегати, лямбди та замикання

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Делегат зберігає функцію певної сигнатури. "`Action`" не повертає результат, "`Func`" повертає його, "`Predicate<T>`" повертає "`bool`". Лямбда записується як `arguments => expression` або блок. Захоплена змінна належить замиканню, тому зміна її значення впливає наступні виклики.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Метод можна передати як метод групи, коли його сигнатура відповідає делегату. `static`-лямбда не захоплює локальний контекст. Для лямбди, що повертає завдання, використовуйте `Func<Task>` або `Func<T,Task>` і чекайте завдання; `async void` залишають обробникам подій, що вимагають `void`.

Офіційна документація: [Делегати, лямбди та замикання - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

