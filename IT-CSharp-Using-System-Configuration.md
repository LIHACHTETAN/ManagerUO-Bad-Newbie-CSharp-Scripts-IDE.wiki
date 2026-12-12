[Українська](CSharp-Using-System-Configuration) · [Русский](RU-CSharp-Using-System-Configuration) · [English](EN-CSharp-Using-System-Configuration) · [Deutsch](DE-CSharp-Using-System-Configuration) · [Français](FR-CSharp-Using-System-Configuration) · [Italiano](IT-CSharp-Using-System-Configuration) · [Español](ES-CSharp-Using-System-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration) · [日本語](JA-CSharp-Using-System-Configuration) · [한국어](KO-CSharp-Using-System-Configuration)

# `using System.Configuration;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Tipi di compatibilità per le sezioni di configurazione XML.

Tipo rappresentativo `AppSettingsSection`.

## Quando usarlo

Mantieni il codice che lavora con sezioni app.config. Aggiungi System.Configuration.ConfigurationManager se richiesto dalla destinazione.

## Disponibilità nel motore

- Riferimento ad altro assembly richiesto `using System.Configuration;`
- Assembly `System.Configuration.ConfigurationManager.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

## Esempio breve · .cs

Un esempio con un assembly esterno richiede una dipendenza aggiuntiva nella distribuzione.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

## Argomenti correlati

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`
