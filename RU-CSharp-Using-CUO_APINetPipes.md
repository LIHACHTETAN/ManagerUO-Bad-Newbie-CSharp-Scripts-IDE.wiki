[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Типы сообщений внутреннего канала адаптера клиента.

Основной тип `PacketTypes`.

## Когда использовать

Сверяйте `PacketTypes`, когда сопровождаете обе стороны внутреннего канала адаптера и нужно проверить соответствие типов сообщений между сборками.

## Подключение в движке

- Явная директива `using CUO_APINetPipes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `cuoapi.dll`

## Короткий пример · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
