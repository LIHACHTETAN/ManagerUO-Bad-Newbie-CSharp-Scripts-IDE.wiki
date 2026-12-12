[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Контракти сумісності Injection для ігрових викликів, стану й руху.

Основний тип `FollowComparison`.

## Коли використовувати

Вибирайте `FollowComparison`, коли реалізація умов завершення `Follow` має порівняти значення, наприклад висоту чи відстань, із заданим порогом.

## Підключення в рушії

- Явна директива `using InjectionScript.Runtime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `InjectionScript.dll`

## Мінімальний приклад · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
