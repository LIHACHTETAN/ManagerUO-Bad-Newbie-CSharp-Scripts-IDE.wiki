[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Директиви, версія мови та параметри компіляції

[Посібник C#](CSharp-Language-Manual) · [Приклади UO](Runtime-API-Alphabetical-Index)

Директиви починаються з `#` на початку рядка: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Вони керують компіляцією чи діагностикою. `#region` організує редактор, але з створює область видимості.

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
