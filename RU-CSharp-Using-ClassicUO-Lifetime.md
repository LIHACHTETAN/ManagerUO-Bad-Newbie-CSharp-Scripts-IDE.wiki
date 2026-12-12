[Українська](CSharp-Using-ClassicUO-Lifetime) · [Русский](RU-CSharp-Using-ClassicUO-Lifetime) · [English](EN-CSharp-Using-ClassicUO-Lifetime) · [Deutsch](DE-CSharp-Using-ClassicUO-Lifetime) · [Français](FR-CSharp-Using-ClassicUO-Lifetime) · [Italiano](IT-CSharp-Using-ClassicUO-Lifetime) · [Español](ES-CSharp-Using-ClassicUO-Lifetime) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Lifetime) · [日本語](JA-CSharp-Using-ClassicUO-Lifetime) · [한국어](KO-CSharp-Using-ClassicUO-Lifetime)

# `using ClassicUO.Lifetime;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Служебные типы владения и жизненного цикла общего редактора.

Основной тип `SharedRuntimeLifetime`.

## Когда использовать

Проверка, указывают ли идентификаторы каталога на одного владельца редактора.

## Подключение в движке

- Явная директива `using ClassicUO.Lifetime;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.CSharp.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.Lifetime;

System.Console.WriteLine(typeof(SharedRuntimeLifetime).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.Lifetime;

Console.WriteLine(SharedRuntimeLifetime.SameCatalogOwner("test", "test"));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
