[Українська](CSharp-Using-System-IO-Ports) · [Русский](RU-CSharp-Using-System-IO-Ports) · [English](EN-CSharp-Using-System-IO-Ports) · [Deutsch](DE-CSharp-Using-System-IO-Ports) · [Français](FR-CSharp-Using-System-IO-Ports) · [Italiano](IT-CSharp-Using-System-IO-Ports) · [Español](ES-CSharp-Using-System-IO-Ports) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Ports) · [日本語](JA-CSharp-Using-System-IO-Ports) · [한국어](KO-CSharp-Using-System-IO-Ports)

# `using System.IO.Ports;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

COM 포트에 연결된 직렬 장치에 대한 접근을 구성합니다.

대표 형식 `SerialPort`.

## 사용 시점

로컬 직렬 장치를 `SerialPort`로 구성할 때 포트를 열기 전에 전송 속도, 패리티 및 기타 설정을 장치 문서와 맞춥니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.IO.Ports;`
- 어셈블리 `System.IO.Ports.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.IO.Ports.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.IO.Ports;

System.Console.WriteLine(typeof(SerialPort).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.IO.Ports;
using System;

using var port = new SerialPort("COM1", 9600);
Console.WriteLine(port.BaudRate);
```

## 관련 항목

- [Microsoft Learn · System.IO.Ports](https://learn.microsoft.com/dotnet/api/system.io.ports?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
