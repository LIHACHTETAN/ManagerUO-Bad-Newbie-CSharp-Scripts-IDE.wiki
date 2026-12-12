[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Типи повідомлень внутрішнього каналу адаптера клієнта.

Основний тип `PacketTypes`.

## Коли використовувати

Звіряйте `PacketTypes`, коли супроводжуєте обидві сторони внутрішнього каналу адаптера і потрібно перевірити відповідність типів повідомлень між збірками.

## Підключення в рушії

- Явна директива `using CUO_APINetPipes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `cuoapi.dll`

## Мінімальний приклад · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
