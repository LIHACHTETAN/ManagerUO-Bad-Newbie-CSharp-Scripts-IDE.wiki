[Українська](CSharp-Using-System-IO-Compression) · [Русский](RU-CSharp-Using-System-IO-Compression) · [English](EN-CSharp-Using-System-IO-Compression) · [Deutsch](DE-CSharp-Using-System-IO-Compression) · [Français](FR-CSharp-Using-System-IO-Compression) · [Italiano](IT-CSharp-Using-System-IO-Compression) · [Español](ES-CSharp-Using-System-IO-Compression) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Compression) · [日本語](JA-CSharp-Using-System-IO-Compression) · [한국어](KO-CSharp-Using-System-IO-Compression)

# `using System.IO.Compression;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

스트림을 압축하고 ZIP 아카이브를 만들거나 읽습니다.

대표 형식 `ZipArchive`.

## 사용 시점

여러 파일을 하나의 ZIP으로 묶을 때 `ZipArchive.CreateEntry`로 각 항목의 이름을 지정한 다음, 아카이브를 해제하여 작성을 마칩니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.IO.Compression;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.IO.Compression.Brotli.dll`, `System.IO.Compression.ZipFile.dll`, `System.IO.Compression.dll`

## 짧은 예제 · .cs

```csharp
using System.IO.Compression;

System.Console.WriteLine(typeof(ZipArchive).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.IO.Compression;
using System;

using var memory = new System.IO.MemoryStream();
using var zip = new ZipArchive(memory, ZipArchiveMode.Create);
Console.WriteLine(zip.CreateEntry("notes.txt").Name);
```

## 관련 항목

- [Microsoft Learn · System.IO.Compression](https://learn.microsoft.com/dotnet/api/system.io.compression?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
