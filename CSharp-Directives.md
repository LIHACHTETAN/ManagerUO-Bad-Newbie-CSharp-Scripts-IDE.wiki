[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Директиви, версія мови та параметри компіляції

Комплектний Roslyn 5.9 використовує C# 14 для окремих ігрових файлів `.csx` та `.cs` через `LanguageVersion.Latest`. Для `.csproj` компілятор рушія бере значення `LangVersion`, обчислене SDK для проєкту. Директиви `#:` у прикладах однофайлових програм обробляє команда `dotnet run --file`. [Можливості C# 14](CSharp-14-Examples) · [Параметри компілятора](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Директиви починаються з `#` на початку рядка: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Вони керують компіляцією чи діагностикою. `#region` організує редактор, але з створює область видимості.




<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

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

Звичайний проект задає `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` та інші властивості в `.csproj`. Синтаксис визначається компілятором, а доступні API - Також цільовою платформою та залежностями.

З сучасних можливостей C# важливі raw-рядки, collection expressions, primary constructors, list patterns, `required`, розширені ref-можливості, розширення та властивості з `field`. Для точних умов конкретної версії використовуйте офіційну історію мови; preview-можливості включаються окремим параметром проекту.

Офіційна документація: [Директиви, версія мови та параметри компіляції – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
