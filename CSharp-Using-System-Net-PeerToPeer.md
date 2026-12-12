[Українська](CSharp-Using-System-Net-PeerToPeer) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer) · [English](EN-CSharp-Using-System-Net-PeerToPeer) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer) · [Français](FR-CSharp-Using-System-Net-PeerToPeer) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer) · [Español](ES-CSharp-Using-System-Net-PeerToPeer) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer)

# `using System.Net.PeerToPeer;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Застарілі дозволи PNRP для старих збірок.

Основний тип `PnrpPermission`.

## Коли використовувати

Перевіряйте `PnrpScope` під час перенесення коду .NET Framework, що колись реєстрував однорангові імена через PNRP.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Net.PeerToPeer;`
- Збірки `System.Security.Permissions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Net.PeerToPeer;

System.Console.WriteLine(typeof(PnrpPermission).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.PeerToPeer;
using System;

var scope = PnrpScope.All;
Console.WriteLine(scope);
```

## Дивіться також

- [Microsoft Learn · System.Net.PeerToPeer](https://learn.microsoft.com/dotnet/api/system.net.peertopeer?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
