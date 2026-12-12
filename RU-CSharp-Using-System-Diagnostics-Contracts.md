[Українська](CSharp-Using-System-Diagnostics-Contracts) · [Русский](RU-CSharp-Using-System-Diagnostics-Contracts) · [English](EN-CSharp-Using-System-Diagnostics-Contracts) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Contracts) · [Français](FR-CSharp-Using-System-Diagnostics-Contracts) · [Italiano](IT-CSharp-Using-System-Diagnostics-Contracts) · [Español](ES-CSharp-Using-System-Diagnostics-Contracts) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Contracts) · [日本語](JA-CSharp-Using-System-Diagnostics-Contracts) · [한국어](KO-CSharp-Using-System-Diagnostics-Contracts)

# `using System.Diagnostics.Contracts;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Атрибуты и категории ошибок прежнего Code Contracts.

Основной тип `ContractFailureKind`.

## Когда использовать

Разбор сообщений старого кода о предусловиях, постусловиях и инвариантах.

## Подключение в движке

- Явная директива `using System.Diagnostics.Contracts;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

## См. также

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`
