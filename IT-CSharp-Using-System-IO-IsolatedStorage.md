[Українська](CSharp-Using-System-IO-IsolatedStorage) · [Русский](RU-CSharp-Using-System-IO-IsolatedStorage) · [English](EN-CSharp-Using-System-IO-IsolatedStorage) · [Deutsch](DE-CSharp-Using-System-IO-IsolatedStorage) · [Français](FR-CSharp-Using-System-IO-IsolatedStorage) · [Italiano](IT-CSharp-Using-System-IO-IsolatedStorage) · [Español](ES-CSharp-Using-System-IO-IsolatedStorage) · [繁體中文](ZH-TW-CSharp-Using-System-IO-IsolatedStorage) · [日本語](JA-CSharp-Using-System-IO-IsolatedStorage) · [한국어](KO-CSharp-Using-System-IO-IsolatedStorage)

# `using System.IO.IsolatedStorage;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Organizza l’archiviazione delle applicazioni in base agli ambiti di isolamento.

Tipo rappresentativo `IsolatedStorageFile`.

## Quando usarlo

Usa `IsolatedStorageScope` nel codice di compatibilità che mantiene un archivio di file separato per utente o per assembly.

## Disponibilità nel motore

- Direttiva esplicita `using System.IO.IsolatedStorage;`
- Client grafico, Sessione in background, Editor offline
- Assembly `System.IO.IsolatedStorage.dll`
- L’assembly inoltra i tipi a un’altra DLL `System.IO.IsolatedStorage.dll`

## Esempio breve · .cs

```csharp
using System.IO.IsolatedStorage;

System.Console.WriteLine(typeof(IsolatedStorageFile).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using System.IO.IsolatedStorage;
using System;

var scope = IsolatedStorageScope.User | IsolatedStorageScope.Assembly;
Console.WriteLine(scope.HasFlag(IsolatedStorageScope.User));
```

## Argomenti correlati

- [Microsoft Learn · System.IO.IsolatedStorage](https://learn.microsoft.com/dotnet/api/system.io.isolatedstorage?view=net-10.0)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
