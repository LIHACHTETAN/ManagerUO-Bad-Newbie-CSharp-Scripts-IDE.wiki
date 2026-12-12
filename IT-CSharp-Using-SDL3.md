[Українська](CSharp-Using-SDL3) · [Русский](RU-CSharp-Using-SDL3) · [English](EN-CSharp-Using-SDL3) · [Deutsch](DE-CSharp-Using-SDL3) · [Français](FR-CSharp-Using-SDL3) · [Italiano](IT-CSharp-Using-SDL3) · [Español](ES-CSharp-Using-SDL3) · [繁體中文](ZH-TW-CSharp-Using-SDL3) · [日本語](JA-CSharp-Using-SDL3) · [한국어](KO-CSharp-Using-SDL3)

# `using SDL3;`

[Spazi dei nomi C#](IT-CSharp-Using-Index)

## Scopo

Espone l’interfaccia nativa di SDL 3 per un componente supportato di grafica e gestione dell’input.

Tipo rappresentativo `SDL`.

## Quando usarlo

Controlla il binding `SDL` di SDL 3 per convalidare la configurazione del provider del client e la compatibilità della libreria nativa.

## Disponibilità nel motore

- Direttiva esplicita `using SDL3;`
- Client grafico, Sessione in background, Editor offline
- Assembly `FNA.dll`

## Esempio breve · .cs

```csharp
using SDL3;

System.Console.WriteLine(typeof(SDL).Name);
```

## Esempio pratico · .cs

Esegui ogni blocco di codice separatamente.

```csharp
using SDL3;
using System;

Console.WriteLine(typeof(SDL).Assembly.GetName().Name);
```

## Argomenti correlati

- [FNA](https://fna-xna.github.io/)
- [C# · using](IT-CSharp-Keyword-using)
- [DLL · NuGet](IT-CSharp-Libraries-NuGet)
