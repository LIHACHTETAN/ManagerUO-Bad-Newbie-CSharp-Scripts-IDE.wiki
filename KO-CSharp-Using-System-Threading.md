[Українська](CSharp-Using-System-Threading) · [Русский](RU-CSharp-Using-System-Threading) · [English](EN-CSharp-Using-System-Threading) · [Deutsch](DE-CSharp-Using-System-Threading) · [Français](FR-CSharp-Using-System-Threading) · [Italiano](IT-CSharp-Using-System-Threading) · [Español](ES-CSharp-Using-System-Threading) · [繁體中文](ZH-TW-CSharp-Using-System-Threading) · [日本語](JA-CSharp-Using-System-Threading) · [한국어](KO-CSharp-Using-System-Threading)

# `using System.Threading;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

취소, 동기화 및 스레드 조정을 위한 기본 연산을 제공합니다.

대표 형식 `CancellationTokenSource`.

## 사용 시점

창 닫기 또는 취소 버튼으로 긴 작업을 중단할 수 있게 `CancellationTokenSource.Token`을 전달합니다.

## 엔진에서 사용 가능 여부

- .csx에서 자동으로 가져옴 `using System.Threading;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`, `System.Threading.AccessControl.dll`, `System.Threading.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Threading.Overlapped.dll`, `System.Threading.Thread.dll`, `System.Threading.ThreadPool.dll`, `System.Threading.dll`

## 짧은 예제 · .cs

```csharp
using System.Threading;

System.Console.WriteLine(typeof(CancellationTokenSource).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Threading;
using System;

using var request = new CancellationTokenSource();
request.Cancel();
Console.WriteLine(request.Token.IsCancellationRequested);
```

## 관련 항목

- [Microsoft Learn · System.Threading](https://learn.microsoft.com/dotnet/api/system.threading?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
