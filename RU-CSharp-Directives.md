[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Директивы, версия языка и параметры компиляции

Комплектный Roslyn 5.9 использует C# 14 для отдельных игровых файлов `.csx` и `.cs` через `LanguageVersion.Latest`. Для `.csproj` компилятор движка берёт значение `LangVersion`, вычисленное SDK для проекта. Директивы `#:` в однофайловых программах обрабатывает команда `dotnet run --file`. [Возможности C# 14](RU-CSharp-14-Examples) · [Параметры компилятора](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Руководство C#](RU-CSharp-Language-Manual) · [Примеры UO](RU-Runtime-API-Alphabetical-Index)

Директивы начинаются с `#` в начале строки: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Они управляют компиляцией или диагностикой. `#region` организует редактор, но не создаёт область видимости.




<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Результат:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

Обычный проект задаёт `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` и другие свойства в `.csproj`. Синтаксис определяется компилятором, а доступные API — также целевой платформой и зависимостями.

Из современных возможностей C# важны raw-строки, collection expressions, primary constructors, list patterns, `required`, расширенные ref-возможности, расширения и свойства с `field`. Для точных условий конкретной версии используйте официальную историю языка; preview-возможности включаются отдельным параметром проекта.

Официальная документация: [Директивы, версия языка и параметры компиляции — Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
