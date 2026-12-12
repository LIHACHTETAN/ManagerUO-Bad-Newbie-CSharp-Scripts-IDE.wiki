[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Состояние запуска скрипта, именованные списки и наборы экипировки.

Основной тип `InjectionRuntimeState`.

## Когда использовать

Проверяйте `InjectionRuntimeState` в тестах движка, когда нужно проследить жизненный цикл именованных списков или сохранённых комплектов экипировки скрипта.

## Подключение в движке

- Явная директива `using InjectionScript.Runtime.State;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

## Короткий пример · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
