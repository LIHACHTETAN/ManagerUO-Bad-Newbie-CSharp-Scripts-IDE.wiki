[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Знімки змінних, спостережувані виклики й точки зупинки налагоджувача.

Основний тип `DebugVariableSnapshot`.

## Коли використовувати

Використовуйте `DebugVariableSnapshot` у вікні налагоджувача, коли треба показати значення змінної, зафіксоване на точці зупинки.

## Підключення в рушії

- Явна директива `using InjectionScript.Debugging;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `InjectionScript.dll`

## Мінімальний приклад · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## Дивіться також

- [UO API](Runtime-API-Alphabetical-Index)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
