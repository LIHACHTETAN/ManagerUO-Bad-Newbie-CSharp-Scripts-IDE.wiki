[Українська](CSharp-Using-CUO_API) · [Русский](RU-CSharp-Using-CUO_API) · [English](EN-CSharp-Using-CUO_API) · [Deutsch](DE-CSharp-Using-CUO_API) · [Français](FR-CSharp-Using-CUO_API) · [Italiano](IT-CSharp-Using-CUO_API) · [Español](ES-CSharp-Using-CUO_API) · [繁體中文](ZH-TW-CSharp-Using-CUO_API) · [日本語](JA-CSharp-Using-CUO_API) · [한국어](KO-CSharp-Using-CUO_API)

# `using CUO_API;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Низкоуровневые обратные вызовы плагинов и типы адаптера клиента.

Основной тип `OnCastSpell`.

## Когда использовать

Проверяйте сигнатуру `OnCastSpell`, когда адаптер плагина должен согласовать обработчик уведомления о применении заклинания с версией клиента.

## Подключение в движке

- Явная директива `using CUO_API;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuoapi.dll`

## Короткий пример · .cs

```csharp
using CUO_API;

System.Console.WriteLine(typeof(OnCastSpell).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using CUO_API;
using System;

var signature = typeof(OnCastSpell).GetMethod("Invoke");
Console.WriteLine(signature?.GetParameters().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
