[Українська](CSharp-Variables) · [Русский](RU-CSharp-Variables) · [English](EN-CSharp-Variables) · [Deutsch](DE-CSharp-Variables) · [Français](FR-CSharp-Variables) · [Italiano](IT-CSharp-Variables) · [Español](ES-CSharp-Variables) · [繁體中文](ZH-TW-CSharp-Variables) · [日本語](JA-CSharp-Variables) · [한국어](KO-CSharp-Variables)

# 변수, 상수 및 범위

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

변수는 사용하기 전에 선언해야 하며 읽기 전에 값을 지정해야 합니다. 로컬 이름은 해당 블록 내에 표시됩니다. 매개변수 - 메소드 내부. `const`는 컴파일 타임 값을 지정하고, `readonly`는 필드 할당을 생성자 또는 선언으로 제한합니다.

```csharp
const int MaximumAttempts = 3;
int completed = 0;
for (int attempt = 0; attempt < MaximumAttempts; attempt++)
{
    completed++;
}
UO.Print($"Completed: {completed}");
```

스크립트에서는 일반 변수와 개별 클래스 인스턴스가 선호됩니다. 정적 필드는 유형별로 소유되므로 캐시된 컴파일 스크립트는 실행 간에 해당 필드를 유지할 수 있습니다. 특정 문자 데이터에는 `static`를 사용하지 마세요.

```csharp
sealed class Options
{
    public readonly int Delay;
    public Options(int delay) => Delay = delay;
}

var options = new Options(100);
await WaitAsync(options.Delay);
```

공식 문서: [변수, 상수 및 범위 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations).
