[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

З’єднання QUIC і кілька потоків усередині з’єднання.

Основний тип `QuicConnection`.

## Коли використовувати

Перевіряйте `QuicConnection.IsSupported` перед вибором QUIC-транспорту на поточній ОС і передбачайте інший транспорт за відсутності підтримки.

## Підключення в рушії

- Явна директива `using System.Net.Quic;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `System.Net.Quic.dll`

## Мінімальний приклад · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## Дивіться також

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
