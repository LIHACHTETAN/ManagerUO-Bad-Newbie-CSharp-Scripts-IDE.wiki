[Українська](CSharp-Operators) · [Русский](RU-CSharp-Operators) · [English](EN-CSharp-Operators) · [Deutsch](DE-CSharp-Operators) · [Français](FR-CSharp-Operators) · [Italiano](IT-CSharp-Operators) · [Español](ES-CSharp-Operators) · [繁體中文](ZH-TW-CSharp-Operators) · [日本語](JA-CSharp-Operators) · [한국어](KO-CSharp-Operators)

# 연산자 및 평가 순서

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

| 그룹 | 운영자 |
| --- | --- |
| 산수 | `+ - * / % ++ --` |
| 비교 | `== != < > <= >=` |
| 논리 | `! && ||` |
| 비트 | `~ & | ^ << >> >>>` |
| 프리바이바니 | `= += -= *= /= %= &= |= ^= <<= >>= >>>= ??=` |
| 조건 및 null | `?: ?? ?. ?[]` |
| 유형 및 개체 | `is as typeof sizeof new default` |
| 접근 및 범위 | `. [] ^ ..` |

정수 나누기는 소수 부분을 버립니다. `&&` 및 `||`는 필요한 경우에만 두 번째 피연산자를 평가합니다. 괄호는 표현 순서를 명시적으로 만듭니다. `&` 및 `|`를 `bool`에도 적용하여 두 피연산자를 모두 평가할 수 있습니다.

```csharp
int hp = 50;
int maximum = 100;
bool shouldWait = maximum > 0 && hp * 100 / maximum < 60;
string state = shouldWait ? "low" : "ready";
UO.Print(state);
```

```csharp
int flags = 0b0010;
flags |= 0b0100;
bool hasFlag = (flags & 0b0100) != 0;
UO.Print($"Mask={flags}, enabled={hasFlag}");
```

공식 문서: [운영자 및 평가 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
