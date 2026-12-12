[Українська](CSharp-Using-System-Net-Mail) · [Русский](RU-CSharp-Using-System-Net-Mail) · [English](EN-CSharp-Using-System-Net-Mail) · [Deutsch](DE-CSharp-Using-System-Net-Mail) · [Français](FR-CSharp-Using-System-Net-Mail) · [Italiano](IT-CSharp-Using-System-Net-Mail) · [Español](ES-CSharp-Using-System-Net-Mail) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Mail) · [日本語](JA-CSharp-Using-System-Net-Mail) · [한국어](KO-CSharp-Using-System-Net-Mail)

# `using System.Net.Mail;`

[Espaces de noms C#](FR-CSharp-Using-Index)

## Rôle

Modélise les adresses électroniques, les messages, les pièces jointes et le transport SMTP historique.

Type représentatif `MailMessage`.

## Quand l’utiliser

Préparez les destinataires, l’objet et le corps d’une notification avec `MailMessage` pour en afficher un aperçu avant l’envoi.

## Disponibilité dans le moteur

- Directive explicite `using System.Net.Mail;`
- Client graphique, Session en arrière-plan, Éditeur hors ligne
- Assemblages `System.Net.Mail.dll`
- L’assemblage transfère les types à une autre DLL `System.Net.Mail.dll`, `System.Security.Permissions.dll`

## Exemple court · .cs

```csharp
using System.Net.Mail;

System.Console.WriteLine(typeof(MailMessage).Name);
```

## Exemple pratique · .cs

Exécutez chaque bloc indépendamment.

```csharp
using System.Net.Mail;
using System;

using var message = new MailMessage("from@example.invalid", "to@example.invalid", "Test", "Preview");
Console.WriteLine(message.Subject);
```

## Rubriques associées

- [Microsoft Learn · System.Net.Mail](https://learn.microsoft.com/dotnet/api/system.net.mail?view=net-10.0)
- [C# · using](FR-CSharp-Keyword-using)
- [DLL · NuGet](FR-CSharp-Libraries-NuGet)
