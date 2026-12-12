[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Описания типов и членов каталога объектов движка.

Основной тип `NativeObjectTypeInfo`.

## Когда использовать

Читайте `NativeObjectTypeInfo`, когда автодополнение или справка должны показать фабрику и зарегистрированные члены объекта движка по каталогу.

## Подключение в движке

- Явная директива `using InjectionScript.Runtime.ObjectTypes;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `InjectionScript.dll`

## Короткий пример · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## См. также

- [UO API](RU-Runtime-API-Alphabetical-Index)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
