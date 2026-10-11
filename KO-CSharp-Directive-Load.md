[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# .csx 출력 연결

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

스크립트 지시어는 또 다른 .csx 파일을 로드합니다. 일반 프로젝트의 경우 컴파일 또는 ProjectReference을 사용하세요.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.csx)

이 예제를 `Example.csx`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
#load "helper.csx"
```

## 별도의 보조 기능

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

파일 `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## 구성 파일

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

파일 `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
