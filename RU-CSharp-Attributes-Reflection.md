[Українська](CSharp-Attributes-Reflection) · [Русский](RU-CSharp-Attributes-Reflection) · [English](EN-CSharp-Attributes-Reflection) · [Deutsch](DE-CSharp-Attributes-Reflection) · [Français](FR-CSharp-Attributes-Reflection) · [Italiano](IT-CSharp-Attributes-Reflection) · [Español](ES-CSharp-Attributes-Reflection) · [繁體中文](ZH-TW-CSharp-Attributes-Reflection) · [日本語](JA-CSharp-Attributes-Reflection) · [한국어](KO-CSharp-Attributes-Reflection)

# Атрибуты, reflection и dynamic

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Атрибут хранит метаданные объявления; он не обязательно выполняет действие сам. Reflection читает информацию о типах и членах во время выполнения. `nameof` возвращает имя элемента, `typeof` — объект `Type`. `dynamic` откладывает связывание операции до запуска.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Type type = typeof(string);
System.Console.WriteLine(type.Name);
System.Console.WriteLine(type.IsValueType);
```

Результат:

```text
String
False
```

<!-- SIMPLE-CSharp-END -->

```csharp
sealed class Example
{
    public string Name { get; set; } = "sample";
}
Type type = typeof(Example);
foreach (var property in type.GetProperties())
{
    UO.Print(property.Name);
}
```

```csharp
dynamic value = new { Name = "Ore", Amount = 3 };
UO.Print($"{value.Name}: {value.Amount}");
```

Reflection и dynamic не дают доступа к игровым данным, которых клиент не получил. При вызове неизвестного члена через dynamic ошибка возникает во время выполнения; обычный типизированный код чаще обнаруживает её до запуска.

Официальная документация: [Атрибуты, reflection и dynamic — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/).

