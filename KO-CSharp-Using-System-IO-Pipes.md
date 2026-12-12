[Українська](CSharp-Using-System-IO-Pipes) · [Русский](RU-CSharp-Using-System-IO-Pipes) · [English](EN-CSharp-Using-System-IO-Pipes) · [Deutsch](DE-CSharp-Using-System-IO-Pipes) · [Français](FR-CSharp-Using-System-IO-Pipes) · [Italiano](IT-CSharp-Using-System-IO-Pipes) · [Español](ES-CSharp-Using-System-IO-Pipes) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Pipes) · [日本語](JA-CSharp-Using-System-IO-Pipes) · [한국어](KO-CSharp-Using-System-IO-Pipes)

# `using System.IO.Pipes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

로컬 프로세스 간 통신에 익명 파이프와 명명된 파이프를 제공합니다.

대표 형식 `NamedPipeClientStream`.

## 사용 시점

클라이언트 프로세스가 합의한 파이프 이름으로 로컬 서비스에 연결할 때 `NamedPipeClientStream`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.IO.Pipes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.IO.Pipes.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.IO.Pipes.AccessControl.dll`, `System.IO.Pipes.dll`

## 짧은 예제 · .cs

```csharp
using System.IO.Pipes;

System.Console.WriteLine(typeof(NamedPipeClientStream).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.IO.Pipes;
using System;

using var connection = new NamedPipeClientStream(".", "example-pipe");
Console.WriteLine(connection.IsConnected);
```

## 관련 항목

- [Microsoft Learn · System.IO.Pipes](https://learn.microsoft.com/dotnet/api/system.io.pipes?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
