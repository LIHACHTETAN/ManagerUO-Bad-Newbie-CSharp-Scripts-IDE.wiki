[Українська](CSharp-Attributes-Reflection) · [Русский](RU-CSharp-Attributes-Reflection) · [English](EN-CSharp-Attributes-Reflection) · [Deutsch](DE-CSharp-Attributes-Reflection) · [Français](FR-CSharp-Attributes-Reflection) · [Italiano](IT-CSharp-Attributes-Reflection) · [Español](ES-CSharp-Attributes-Reflection) · [繁體中文](ZH-TW-CSharp-Attributes-Reflection) · [日本語](JA-CSharp-Attributes-Reflection) · [한국어](KO-CSharp-Attributes-Reflection)

# Атрибути, reflection та dynamic

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Атрибут зберігає метадані оголошення; він не обов'язково виконує дію сам. Reflection читає інформацію про типи та члени під час виконання. `nameof` повертає ім'я елемента, `typeof` — об'єкт `Type`. `dynamic` відкладає зв'язування операції до запуску.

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

Reflection та dynamic не дають доступу до ігрових даних, яких клієнт не отримав. При виклику невідомого члена через dynamickу помилку виникає під час виконання; Традиційний типізований код найчастіше виявляє її до запуску.

Офіційна документація: [Атрибути, reflection та dynamic - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/).
