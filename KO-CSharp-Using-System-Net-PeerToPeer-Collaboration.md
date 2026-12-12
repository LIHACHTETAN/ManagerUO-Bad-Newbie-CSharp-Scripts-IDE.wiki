[Українська](CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Русский](RU-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [English](EN-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Deutsch](DE-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Français](FR-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Italiano](IT-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [Español](ES-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [繁體中文](ZH-TW-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [日本語](JA-CSharp-Using-System-Net-PeerToPeer-Collaboration) · [한국어](KO-CSharp-Using-System-Net-PeerToPeer-Collaboration)

# `using System.Net.PeerToPeer.Collaboration;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

이전에 사용한 피어 간 협업 권한을 담습니다.

대표 형식 `PeerCollaborationPermission`.

## 사용 시점

피어 연락처와 초대에 쓰이던 Windows 연동을 검토할 때 `PeerCollaborationPermission`을 참고합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Net.PeerToPeer.Collaboration;`
- 어셈블리 `System.Security.Permissions.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Permissions.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Net.PeerToPeer.Collaboration;

System.Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.PeerToPeer.Collaboration;
using System;

Console.WriteLine(typeof(PeerCollaborationPermission).Name);
```

## 관련 항목

- [Microsoft Learn · System.Net.PeerToPeer.Collaboration](https://learn.microsoft.com/dotnet/api/system.net.peertopeer.collaboration?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
