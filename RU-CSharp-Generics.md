[Українська](CSharp-Generics) · [Русский](RU-CSharp-Generics) · [English](EN-CSharp-Generics) · [Deutsch](DE-CSharp-Generics) · [Français](FR-CSharp-Generics) · [Italiano](IT-CSharp-Generics) · [Español](ES-CSharp-Generics) · [繁體中文](ZH-TW-CSharp-Generics) · [日本語](JA-CSharp-Generics) · [한국어](KO-CSharp-Generics)

# Обобщения и ограничения типов

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Generic-тип или метод получает параметры типов, например `T`. Компилятор проверяет обращения к этим типам. Ограничения `where` описывают необходимые свойства: базовый тип, интерфейс, `class`, `struct`, `notnull`, `unmanaged` или доступный конструктор `new()`.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) => value;
System.Console.WriteLine(Echo(7));
System.Console.WriteLine(Echo("ore"));
```

Результат:

```text
7
ore
```

<!-- SIMPLE-CSharp-END -->

```csharp
T FirstOrFallback<T>(IReadOnlyList<T> values, T fallback)
{
    return values.Count > 0 ? values[0] : fallback;
}

int first = FirstOrFallback(new[] { 10, 20 }, 0);
UO.Print(first.ToString());
```

```csharp
sealed class Store<T> where T : notnull
{
    private readonly HashSet<T> values = new();
    public bool Add(T value) => values.Add(value);
    public int Count => values.Count;
}

var store = new Store<string>();
store.Add("self");
UO.Print(store.Count.ToString());
```

`in` и `out` у generic-интерфейсов и делегатов выражают контравариантность и ковариантность; это другое применение слов, чем параметры метода `in`/`out`. Они задают допустимые преобразования совместимых ссылочных типов.

Официальная документация: [Обобщения и ограничения типов — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/generics).

