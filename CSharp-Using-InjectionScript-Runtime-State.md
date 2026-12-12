[Українська](CSharp-Using-InjectionScript-Runtime-State) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-State) · [English](EN-CSharp-Using-InjectionScript-Runtime-State) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-State) · [Français](FR-CSharp-Using-InjectionScript-Runtime-State) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-State) · [Español](ES-CSharp-Using-InjectionScript-Runtime-State) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-State) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-State) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-State)

# `using InjectionScript.Runtime.State;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Стан запуску сценарію, іменовані списки й набори спорядження.

Основний тип `InjectionRuntimeState`.

## Коли використовувати

Перевіряйте `InjectionRuntimeState` у тестах рушія, коли потрібно перевірити життєвий цикл іменованих списків або збережених наборів спорядження скрипту.

## Підключення в рушії

- Явна директива `using InjectionScript.Runtime.State;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `InjectionScript.dll`

## Мінімальний приклад · .cs

```csharp
using InjectionScript.Runtime.State;

System.Console.WriteLine(typeof(InjectionRuntimeState).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using InjectionScript.Runtime.State;
using System;

Console.WriteLine(typeof(InjectionRuntimeState).GetProperties().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
