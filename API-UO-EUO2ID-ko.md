# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

A=0를 사용하여 기수 26의 리터럴 표기법 EasyUO를 디코딩합니다.

## 정확한 구문

```text
UO.EUO2ID(EUO:Any) -> Any
```

## 매개변수

- `EUO` — 문자열/값 EasyUO. 문자는 대문자로 변환됩니다. 문자가 아닌 문자는 건너뜁니다.

## 반환값

Integer — 32 비트 숫자 값을 받았습니다. 이것은 hex 문자열이 아닙니다.

## 동작

- value=value*26+(letter-A)를 순차적으로 계산합니다. uint 누산기는 unchecked를 실행하므로 오버플로는 32 비트를 둘러쌉니다. 빈 문자열과 문자가 없는 문자열은 0를 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

문자 표기법 EasyUO를 A=0를 사용하여 기본 26로 디코딩합니다. value=value*26+(letter-A)를 순차적으로 계산합니다. uint 누산기는 unchecked를 실행하므로 오버플로는 32 비트 주위에 래핑됩니다. 빈 문자열과 문자가 없는 문자열은 0를 제공합니다. 세상의 어떤 물건도 찾지 않습니다.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

`DecodeEasyUoId` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `DecodeEasyUoId`.

외부 명령의 결과: Integer - 결과 32 비트 숫자 값. 이것은 hex 문자열이 아닙니다.


## 예제

### 단일 문자 값

```vb
# 단일 문자 값
#
# A=0를 사용하여 기수 26의 리터럴 표기법 EasyUO를 디코딩합니다.
#
# Integer — 32 비트 숫자 값을 받았습니다. 이것은 hex 문자열이 아닙니다.

SUB Main()
    # B는 숫자 1를 인코딩합니다.

    # B는 숫자 1를 인코딩합니다.
    VAR value = UO.EUO2ID('B')
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- B는 숫자 1를 인코딩합니다.

### 글자가 아닌 문자

```vb
# 글자가 아닌 문자
#
# A=0를 사용하여 기수 26의 리터럴 표기법 EasyUO를 디코딩합니다.
#
# Integer — 32 비트 숫자 값을 받았습니다. 이것은 hex 문자열이 아닙니다.

SUB Main()
    # 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

    # 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.
    VAR value = UO.EUO2ID('b-!')
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- 대소문자는 중요하지 않습니다. 하이픈과 느낌표는 건너뜁니다.

### Null 항목

```vb
# Null 항목
#
# A=0를 사용하여 기수 26의 리터럴 표기법 EasyUO를 디코딩합니다.
#
# Integer — 32 비트 숫자 값을 받았습니다. 이것은 hex 문자열이 아닙니다.

SUB Main()
    # A는 0을 인코딩합니다. 결과는 발견된 개체를 나타내지 않습니다.

    # A는 0을 인코딩합니다. 결과는 발견된 개체를 나타내지 않습니다.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- A는 0을 인코딩합니다. 결과는 발견된 개체를 나타내지 않습니다.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
