[Українська](CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Русский](RU-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [English](EN-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Deutsch](DE-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Français](FR-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Italiano](IT-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [Español](ES-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [日本語](JA-CSharp-Using-System-Runtime-Intrinsics-Wasm) · [한국어](KO-CSharp-Using-System-Runtime-Intrinsics-Wasm)

# `using System.Runtime.Intrinsics.Wasm;`

[Пространства имён C#](RU-CSharp-Using-Index)

## Назначение

Упакованные SIMD-инструкции WebAssembly.

Основной тип `PackedSimd`.

## Когда использовать

При оптимизации браузерного WebAssembly проверяйте `PackedSimd.IsSupported` перед выбором операций с упакованными векторами.

## Подключение в движке

- Явная директива `using System.Runtime.Intrinsics.Wasm;`
- Графический клиент, Фоновый сеанс, Офлайн-редактор
- Сборки `System.Private.CoreLib.dll`
- Сборка перенаправляет типы в другую DLL `System.Private.CoreLib.dll`

## Короткий пример · .cs

```csharp
using System.Runtime.Intrinsics.Wasm;

System.Console.WriteLine(typeof(PackedSimd).Name);
```

## Практический пример · .cs

Запускайте каждый блок отдельно.

```csharp
using System.Runtime.Intrinsics.Wasm;
using System;

Console.WriteLine(PackedSimd.IsSupported);
```

## См. также

- [Microsoft Learn · System.Runtime.Intrinsics.Wasm](https://learn.microsoft.com/dotnet/api/system.runtime.intrinsics.wasm?view=net-10.0)
- [C# · using](RU-CSharp-Keyword-using)
- [DLL · NuGet](RU-CSharp-Libraries-NuGet)
