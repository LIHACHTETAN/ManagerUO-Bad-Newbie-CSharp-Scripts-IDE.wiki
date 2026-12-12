[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# C# 엔진 라이브러리

[C# 네임스페이스](KO-CSharp-Using-Index)

스크립트는 .NET 10에서 실행됩니다. 사용할 수 있는 어셈블리는 컴파일을 요청하는 프로세스에 따라 달라집니다. 독립 실행형 클라이언트, 백그라운드 세션, 오프라인 편집기의 참조 집합이 다를 수 있습니다.

게임 동작에는 `ClassicUO.CSharp.dll`의 공개 API `UO.*`를 사용합니다. 오프라인 편집기는 구문과 형식을 검사할 수 있습니다. 게임 동작에는 활성 세션이 필요합니다. `InjectionScript.dll`에는 `InjectionScript.Runtime` 호환 계층이 있습니다.

- [`UO` 게임 명령](KO-Runtime-API-Alphabetical-Index)
- [어셈블리와 NuGet](KO-CSharp-Libraries-NuGet)

엔진은 `.csx` 스크립트에서 다음 네임스페이스를 자동으로 가져옵니다.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using`은 이미 참조된 어셈블리의 이름을 사용할 수 있게 합니다. DLL을 추가하려면 호스트가 지원하는 경우 `#r`을 사용하거나 `.csproj`에 참조를 추가합니다. `System.Globalization`과 `System.Text.RegularExpressions`는 일반적으로 `using` 지시문만 추가하면 됩니다.

## 표준 라이브러리 예제

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

스크립트 출력에 `123`을 표시합니다.

## 배포본의 내부 어셈블리

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll`, `ClassicUO.Utility.dll`은 클라이언트와 엔진에 속합니다. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll`, `ClassicUO.SessionTools.dll`은 Manager, 백그라운드 세션, 편집기를 지원합니다. 내부 형식은 빌드마다 변경될 수 있습니다.

## 라이브러리 참고 문서

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
