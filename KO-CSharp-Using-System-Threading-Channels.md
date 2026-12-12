[Українська](CSharp-Using-System-Threading-Channels) · [Русский](RU-CSharp-Using-System-Threading-Channels) · [English](EN-CSharp-Using-System-Threading-Channels) · [Deutsch](DE-CSharp-Using-System-Threading-Channels) · [Français](FR-CSharp-Using-System-Threading-Channels) · [Italiano](IT-CSharp-Using-System-Threading-Channels) · [Español](ES-CSharp-Using-System-Threading-Channels) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Channels) · [日本語](JA-CSharp-Using-System-Threading-Channels) · [한국어](KO-CSharp-Using-System-Threading-Channels)

# `using System.Threading.Channels;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

용량 한도가 있거나 없는 비동기 생산자·소비자 큐를 제공합니다.

대표 형식 `Channel`.

## 사용 시점

생산자가 소비자보다 빠를 수 있어 메모리의 대기 항목 수를 제한해야 하면 `Channel.CreateBounded`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Threading.Channels;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Threading.Channels.dll`

## 짧은 예제 · .cs

```csharp
using System.Threading.Channels;

System.Console.WriteLine(typeof(Channel).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Threading.Channels;
using System;

var queue = Channel.CreateBounded<int>(2);
await queue.Writer.WriteAsync(42);
queue.Writer.Complete();
Console.WriteLine(await queue.Reader.ReadAsync());
```

## 관련 항목

- [Microsoft Learn · System.Threading.Channels](https://learn.microsoft.com/dotnet/api/system.threading.channels?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
