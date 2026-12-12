[Українська](CSharp-Using-System-Windows-Markup) · [Русский](RU-CSharp-Using-System-Windows-Markup) · [English](EN-CSharp-Using-System-Windows-Markup) · [Deutsch](DE-CSharp-Using-System-Windows-Markup) · [Français](FR-CSharp-Using-System-Windows-Markup) · [Italiano](IT-CSharp-Using-System-Windows-Markup) · [Español](ES-CSharp-Using-System-Windows-Markup) · [繁體中文](ZH-TW-CSharp-Using-System-Windows-Markup) · [日本語](JA-CSharp-Using-System-Windows-Markup) · [한국어](KO-CSharp-Using-System-Windows-Markup)

# `using System.Windows.Markup;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Contiene i metadati usati dagli strumenti XAML per serializzare i valori.

Tipo rappresentativo `ValueSerializerAttribute`.

## Quando usarlo

Consulta `ValueSerializerAttribute` se uno strumento XAML deve trovare il meccanismo specifico del tipo per convertire un valore in testo.

## Disponibilità nel motore

- Direttiva esplicita `using System.Windows.Markup;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.ObjectModel.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.ObjectModel.dll`

## Esempio breve · .cs

```csharp
using System.Windows.Markup;

System.Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.Windows.Markup;
using System;

Console.WriteLine(typeof(ValueSerializerAttribute).Name);
```

## Argomenti correlati

- [Microsoft Learn · System.Windows.Markup](https://learn.microsoft.com/dotnet/api/system.windows.markup?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
