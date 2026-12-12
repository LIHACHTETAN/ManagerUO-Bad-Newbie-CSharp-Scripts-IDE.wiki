[Українська](CSharp-Using-Microsoft-Win32-SafeHandles) · [Русский](RU-CSharp-Using-Microsoft-Win32-SafeHandles) · [English](EN-CSharp-Using-Microsoft-Win32-SafeHandles) · [Deutsch](DE-CSharp-Using-Microsoft-Win32-SafeHandles) · [Français](FR-CSharp-Using-Microsoft-Win32-SafeHandles) · [Italiano](IT-CSharp-Using-Microsoft-Win32-SafeHandles) · [Español](ES-CSharp-Using-Microsoft-Win32-SafeHandles) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32-SafeHandles) · [日本語](JA-CSharp-Using-Microsoft-Win32-SafeHandles) · [한국어](KO-CSharp-Using-Microsoft-Win32-SafeHandles)

# `using Microsoft.Win32.SafeHandles;`

[Простори імен C#](CSharp-Using-Index)

## Призначення

Керовані обгортки дескрипторів операційної системи.

Основний тип `SafeFileHandle`.

## Коли використовувати

Явне зазначення власника нативного дескриптора. Передавайте ownsHandle за наявності права керувати його життєвим циклом.

## Підключення в рушії

- Явна директива `using Microsoft.Win32.SafeHandles;`
- Графічний клієнт, Фоновий сеанс, Офлайн-редактор
- Збірки `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- Збірка перенаправляє типи до іншої DLL `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

## Мінімальний приклад · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

## Практичний приклад · .cs

Кожен блок запускайте окремо.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

## Дивіться також

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](CSharp-Keyword-using)
- [DLL · NuGet](CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`
