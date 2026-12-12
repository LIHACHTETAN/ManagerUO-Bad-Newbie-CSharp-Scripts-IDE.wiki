[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Контракты совместимости Injection для игровых вызовов, состояния и движения.

Основной тип `FollowComparison`.

## Когда использовать

Выбирайте `FollowComparison`, когда реализация условий завершения `Follow` должна сравнить значение, например высоту или дистанцию, с заданным порогом.

## Подключение в движке

- Явная директива `using InjectionScript.Runtime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

## Короткий пример · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
