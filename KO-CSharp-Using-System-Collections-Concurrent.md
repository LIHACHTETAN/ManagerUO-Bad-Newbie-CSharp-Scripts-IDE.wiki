[Українська](CSharp-Using-System-Collections-Concurrent) · [Русский](RU-CSharp-Using-System-Collections-Concurrent) · [English](EN-CSharp-Using-System-Collections-Concurrent) · [Deutsch](DE-CSharp-Using-System-Collections-Concurrent) · [Français](FR-CSharp-Using-System-Collections-Concurrent) · [Italiano](IT-CSharp-Using-System-Collections-Concurrent) · [Español](ES-CSharp-Using-System-Collections-Concurrent) · [繁體中文](ZH-TW-CSharp-Using-System-Collections-Concurrent) · [日本語](JA-CSharp-Using-System-Collections-Concurrent) · [한국어](KO-CSharp-Using-System-Collections-Concurrent)

# `using System.Collections.Concurrent;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

동시 접근에 안전한 컬렉션입니다.

대표 형식 `ConcurrentQueue<T>`.

## 사용 시점

ConcurrentQueue로 동시에 실행되는 작업 간에 메시지를 전달합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Collections.Concurrent;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Collections.Concurrent.dll`, `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Collections.Concurrent;

System.Console.WriteLine(typeof(ConcurrentQueue<int>).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Collections.Concurrent;

var queue = new ConcurrentQueue<string>();
queue.Enqueue("Inventory refreshed");
if (queue.TryDequeue(out var message)) Console.WriteLine(message);
```

## 관련 항목

- [Microsoft Learn · System.Collections.Concurrent](https://learn.microsoft.com/dotnet/api/system.collections.concurrent?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent?view=net-10.0`
