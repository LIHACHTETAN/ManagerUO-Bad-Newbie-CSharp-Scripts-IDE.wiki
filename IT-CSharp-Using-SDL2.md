[Українська](CSharp-Using-SDL2) · [Русский](RU-CSharp-Using-SDL2) · [English](EN-CSharp-Using-SDL2) · [Deutsch](DE-CSharp-Using-SDL2) · [Français](FR-CSharp-Using-SDL2) · [Italiano](IT-CSharp-Using-SDL2) · [Español](ES-CSharp-Using-SDL2) · [繁體中文](ZH-TW-CSharp-Using-SDL2) · [日本語](JA-CSharp-Using-SDL2) · [한국어](KO-CSharp-Using-SDL2)

# `using SDL2;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Espone l’interfaccia nativa di SDL 2 usata dal componente per il rendering e la gestione dell’input.

Tipo rappresentativo `SDL`.

## Quando usarlo

Controlla il binding `SDL` di SDL 2 in un test del client grafico che deve identificare il provider nativo di finestre e input.

## Disponibilità nel motore

- Direttiva esplicita `using SDL2;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using SDL2;

System.Console.WriteLine(typeof(SDL).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using SDL2;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
