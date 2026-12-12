[Українська](CSharp-Using-ClassicUO-Lifetime) · [Русский](RU-CSharp-Using-ClassicUO-Lifetime) · [English](EN-CSharp-Using-ClassicUO-Lifetime) · [Deutsch](DE-CSharp-Using-ClassicUO-Lifetime) · [Français](FR-CSharp-Using-ClassicUO-Lifetime) · [Italiano](IT-CSharp-Using-ClassicUO-Lifetime) · [Español](ES-CSharp-Using-ClassicUO-Lifetime) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Lifetime) · [日本語](JA-CSharp-Using-ClassicUO-Lifetime) · [한국어](KO-CSharp-Using-ClassicUO-Lifetime)

# `using ClassicUO.Lifetime;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Службові типи володіння й життєвого циклу спільного редактора.

Основний тип `SharedRuntimeLifetime`.

## Коли використовувати

Перевірка, чи вказують ідентифікатори каталогу на одного власника редактора.

## Підключення в рушії

- Явна директива `using ClassicUO.Lifetime;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `ClassicUO.CSharp.dll`

## Мінімальний приклад · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
