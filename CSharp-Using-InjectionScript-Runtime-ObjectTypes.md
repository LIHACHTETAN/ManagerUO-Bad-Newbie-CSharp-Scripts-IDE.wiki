[Українська](CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Русский](RU-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [English](EN-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Français](FR-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [Español](ES-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [日本語](JA-CSharp-Using-InjectionScript-Runtime-ObjectTypes) · [한국어](KO-CSharp-Using-InjectionScript-Runtime-ObjectTypes)

# `using InjectionScript.Runtime.ObjectTypes;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Описи типів і членів каталогу об’єктів рушія.

Основний тип `NativeObjectTypeInfo`.

## Коли використовувати

Читайте `NativeObjectTypeInfo`, коли автодоповнення або довідка мають показати фабрику та зареєстровані члени об’єкта рушія за даними каталогу.

## Підключення в рушії

- Явна директива `using InjectionScript.Runtime.ObjectTypes;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `InjectionScript.dll`

## Мінімальний приклад · .cs

```csharp
using InjectionScript.Runtime.ObjectTypes;

System.Console.WriteLine(typeof(NativeObjectTypeInfo).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using InjectionScript.Runtime.ObjectTypes;
using System;

Console.WriteLine(typeof(NativeObjectTypeInfo).GetProperties().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
