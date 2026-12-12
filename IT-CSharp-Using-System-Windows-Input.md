[Українська](CSharp-Using-System-Windows-Input) · [Русский](RU-CSharp-Using-System-Windows-Input) · [English](EN-CSharp-Using-System-Windows-Input) · [Deutsch](DE-CSharp-Using-System-Windows-Input) · [Français](FR-CSharp-Using-System-Windows-Input) · [Italiano](IT-CSharp-Using-System-Windows-Input) · [Español](ES-CSharp-Using-System-Windows-Input) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Input) · [日本語](JA-CSharp-Using-System-Windows-Input) · [한국어](KO-CSharp-Using-System-Windows-Input)

# `using System.Windows.Input;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Definisce un contratto per i comandi usato comunemente nelle associazioni dell’interfaccia utente.

Tipo rappresentativo `ICommand`.

## Quando usarlo

Associa `ICommand` a un pulsante in un’interfaccia compatibile se `CanExecute` deve determinarne la disponibilità.

## Disponibilità nel motore

- Direttiva esplicita `using System.Windows.Input;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`

## Esempio breve · .cs

```csharp
using System.Windows.Input;

System.Console.WriteLine(typeof(ICommand).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Windows.Input;
using System;

ICommand? command = null;
Console.WriteLine(command?.CanExecute(null) ?? false);
```

## Argomenti correlati

- [Microsoft Learn · System.Windows.Input](https://learn.microsoft.com/dotnet/api/system.windows.input?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
