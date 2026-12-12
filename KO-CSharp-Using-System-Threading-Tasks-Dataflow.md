[Українська](CSharp-Using-System-Threading-Tasks-Dataflow) · [Русский](RU-CSharp-Using-System-Threading-Tasks-Dataflow) · [English](EN-CSharp-Using-System-Threading-Tasks-Dataflow) · [Deutsch](DE-CSharp-Using-System-Threading-Tasks-Dataflow) · [Français](FR-CSharp-Using-System-Threading-Tasks-Dataflow) · [Italiano](IT-CSharp-Using-System-Threading-Tasks-Dataflow) · [Español](ES-CSharp-Using-System-Threading-Tasks-Dataflow) · [繁體中文](ZH-TW-CSharp-Using-System-Threading-Tasks-Dataflow) · [日本語](JA-CSharp-Using-System-Threading-Tasks-Dataflow) · [한국어](KO-CSharp-Using-System-Threading-Tasks-Dataflow)

# `using System.Threading.Tasks.Dataflow;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

구성 가능한 블록으로 비동기 처리 단계를 연결합니다.

대표 형식 `BufferBlock<int>`.

## 사용 시점

비동기 처리 단계 사이에서 중간 메시지가 대기해야 할 때 `BufferBlock<T>`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Threading.Tasks.Dataflow;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Threading.Tasks.Dataflow.dll`

## 짧은 예제 · .cs

```csharp
using System.Threading.Tasks.Dataflow;

System.Console.WriteLine(typeof(BufferBlock<int>).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Threading.Tasks.Dataflow;
using System;

var buffer = new BufferBlock<int>();
buffer.Post(42);
Console.WriteLine(await buffer.ReceiveAsync());
buffer.Complete();
```

## 관련 항목

- [Microsoft Learn · System.Threading.Tasks.Dataflow](https://learn.microsoft.com/dotnet/api/system.threading.tasks.dataflow?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
