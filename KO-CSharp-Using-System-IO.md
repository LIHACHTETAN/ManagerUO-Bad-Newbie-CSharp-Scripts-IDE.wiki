[Українська](CSharp-Using-System-IO) · [Русский](RU-CSharp-Using-System-IO) · [English](EN-CSharp-Using-System-IO) · [Deutsch](DE-CSharp-Using-System-IO) · [Français](FR-CSharp-Using-System-IO) · [Italiano](IT-CSharp-Using-System-IO) · [Español](ES-CSharp-Using-System-IO) · [繁體中文](ZH-TW-CSharp-Using-System-IO) · [日本語](JA-CSharp-Using-System-IO) · [한국어](KO-CSharp-Using-System-IO)

# `using System.IO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

스트림과 파일에서 데이터를 읽고 쓰며 디렉터리를 관리합니다.

대표 형식 `MemoryStream`.

## 사용 시점

운영 코드에서 파일을 다룰 때와 같은 `Stream` 인터페이스로 바이트 읽기와 쓰기를 테스트하려면 `MemoryStream`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.IO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.IO.FileSystem.AccessControl.dll`, `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.IO.FileSystem.DriveInfo.dll`, `System.IO.FileSystem.Watcher.dll`, `System.IO.Packaging.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.IO;

System.Console.WriteLine(typeof(MemoryStream).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.IO;
using System;

using var stream = new MemoryStream();
stream.WriteByte(65);
stream.Position = 0;
Console.WriteLine(stream.ReadByte());
```

## 관련 항목

- [Microsoft Learn · System.IO](https://learn.microsoft.com/dotnet/api/system.io?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
