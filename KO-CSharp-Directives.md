[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# 지시문, 언어 버전 및 컴파일 옵션

함께 제공되는 Roslyn 5.9는 엔진의 개별 `.cs` 및 `.csx` 파일에서 `LanguageVersion.Latest`를 C# 14로 해석합니다. `.csproj`에서는 SDK가 프로젝트에 대해 평가한 `LangVersion` 값을 사용합니다. 파일 기반 프로그램의 `#:` 지시문은 `dotnet run --file` 명령이 처리합니다. [C# 14 기능](KO-CSharp-14-Examples) · [컴파일러 옵션](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

지시문은 줄 시작 부분에서 `#`로 시작합니다: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. 컴파일이나 진단을 제어합니다. `#region` 편집기를 구성하지만 범위를 생성하지는 않습니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

결과:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

일반적인 프로젝트는 `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` 및 기타 속성을 `.csproj`에 정의합니다. 구문은 컴파일러에 의해 결정되며 사용 가능한 API도 대상 플랫폼 및 종속성에 따라 결정됩니다.

C#의 최신 기능 중에서 원시 문자열, 컬렉션 표현식, 기본 생성자, 목록 패턴, `required`, 고급 참조 기능, `field`을 사용한 확장 및 속성이 중요합니다. 특정 버전의 정확한 용어를 보려면 해당 언어의 공식 역사를 사용하세요. 미리보기 기능은 별도의 프로젝트 매개변수로 활성화됩니다.

공식 문서: [지시문, 언어 버전 및 컴파일 옵션 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
