[Українська](CSharp-Using-System-Transactions) · [Русский](RU-CSharp-Using-System-Transactions) · [English](EN-CSharp-Using-System-Transactions) · [Deutsch](DE-CSharp-Using-System-Transactions) · [Français](FR-CSharp-Using-System-Transactions) · [Italiano](IT-CSharp-Using-System-Transactions) · [Español](ES-CSharp-Using-System-Transactions) · [繁體中文](ZH-TW-CSharp-Using-System-Transactions) · [日本語](JA-CSharp-Using-System-Transactions) · [한국어](KO-CSharp-Using-System-Transactions)

# `using System.Transactions;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

작업을 트랜잭션으로 묶어 함께 커밋하거나 롤백합니다.

대표 형식 `TransactionScope`.

## 사용 시점

트랜잭션을 지원하는 저장소에서 관련 작업이 모두 성공해야 하면 `TransactionScope`를 사용하고 성공 후 `Complete`를 호출합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Transactions;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Transactions.Local.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Permissions.dll`, `System.Transactions.Local.dll`

## 짧은 예제 · .cs

```csharp
using System.Transactions;

System.Console.WriteLine(typeof(TransactionScope).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Transactions;
using System;

using var scope = new TransactionScope();
Console.WriteLine(Transaction.Current != null);
scope.Complete();
```

## 관련 항목

- [Microsoft Learn · System.Transactions](https://learn.microsoft.com/dotnet/api/system.transactions?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
