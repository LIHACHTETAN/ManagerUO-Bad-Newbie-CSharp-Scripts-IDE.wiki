[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Низькорівневі зворотні виклики плагінів і типи адаптера клієнта.

Основний тип `OnCastSpell`.

## Коли використовувати

Перевіряйте сигнатуру `OnCastSpell`, коли адаптер плагіна має узгодити обробник повідомлення про застосування заклинання з версією клієнта.

## Підключення в рушії

- Явна директива `using CUO_API;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `cuoapi.dll`

## Мінімальний приклад · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
