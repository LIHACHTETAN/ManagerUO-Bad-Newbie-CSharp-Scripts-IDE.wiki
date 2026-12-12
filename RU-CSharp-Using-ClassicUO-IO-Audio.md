[Українська](CSharp-Using-ClassicUO-IO-Audio) · [Русский](RU-CSharp-Using-ClassicUO-IO-Audio) · [English](EN-CSharp-Using-ClassicUO-IO-Audio) · [Deutsch](DE-CSharp-Using-ClassicUO-IO-Audio) · [Français](FR-CSharp-Using-ClassicUO-IO-Audio) · [Italiano](IT-CSharp-Using-ClassicUO-IO-Audio) · [Español](ES-CSharp-Using-ClassicUO-IO-Audio) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-IO-Audio) · [日本語](JA-CSharp-Using-ClassicUO-IO-Audio) · [한국어](KO-CSharp-Using-ClassicUO-IO-Audio)

# `using ClassicUO.IO.Audio;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы звука и музыки, которые читает звуковой слой клиента.

Основной тип `UOSound`.

## Когда использовать

Проверка того, относится ли запись реестра ресурсов к звуковому эффекту.

## Подключение в движке

- Явная директива `using ClassicUO.IO.Audio;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `ClassicUO.IO.dll`

## Короткий пример · .cs

```csharp
using ClassicUO.IO.Audio;

System.Console.WriteLine(typeof(UOSound).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System;
using ClassicUO.IO.Audio;

Type assetType = typeof(UOSound);
Console.WriteLine(assetType.IsSubclassOf(typeof(Sound)));
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
