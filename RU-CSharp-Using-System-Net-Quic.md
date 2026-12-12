[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Соединения QUIC и несколько потоков внутри соединения.

Основной тип `QuicConnection`.

## Когда использовать

Проверяйте `QuicConnection.IsSupported` перед выбором QUIC на текущей ОС и предусмотрите другой транспорт при отсутствии поддержки.

## Подключение в движке

- Явная директива `using System.Net.Quic;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Net.Quic.dll`

## Короткий пример · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## См. также

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
