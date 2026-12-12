[Українська](CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [English](EN-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Français](FR-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Español](ES-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer-Collaboration)

# `using System.Net.PeerToPeer.Collaboration;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Історичні дозволи однорангової взаємодії.

Основний тип `PeerCollaborationPermission`.

## Коли використовувати

Звіряйте тип `PeerCollaborationPermission` під час аудиту старої Windows-інтеграції однорангових контактів і запрошень.

## Підключення в рушії

- Потрібне додаткове посилання на збірку `using System.Net.PeerToPeer.Collaboration;`
- Збірки `System.Security.Permissions.dll`
- Збірка перенаправляє типи до іншої DLL `System.Security.Permissions.dll`

## Мінімальний приклад · .cs

У комплектній конфігурації зразок для зовнішньої збірки потребує додаткової залежності.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## Дивіться також

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
