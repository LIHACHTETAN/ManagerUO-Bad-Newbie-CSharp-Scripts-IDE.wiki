# UCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

문자를 대문자로 변환합니다.

## 정확한 구문

```text
UCase(value:String) -> String
```

## 매개변수

- `value` — 소스 문자열; 원래 변수는 변경되지 않습니다.

## 반환값

String - 변환된 텍스트. 빈 줄은 비어 있습니다. 대소문자 변경은 invariant Unicode 규칙을 사용합니다. Trim/LTrim/RTrim Unicode whitespace를 제거하여 텍스트 내의 공백을 유지합니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

문자를 대문자로 변환합니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: String - 변환된 텍스트. 빈 줄은 비어 있습니다. 대소문자 변경은 invariant Unicode 규칙을 사용합니다. Trim/LTrim/RTrim Unicode whitespace를 제거하여 텍스트 내의 공백을 유지합니다.


## 예제

### 텍스트 변환

```vb
# 텍스트 변환
#
# 문자를 대문자로 변환합니다.
#
# String - 변환된 텍스트. 빈 줄은 비어 있습니다. 대소문자 변경은 invariant Unicode 규칙을 사용합니다. Trim/LTrim/RTrim Unicode
# whitespace를 제거하여 텍스트 내의 공백을 유지합니다.

SUB Main()
    # value에는 표시된 소스 텍스트가 포함되어 있습니다.
    # 예상 결과: 'ABC'. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # value에는 표시된 소스 텍스트가 포함되어 있습니다.
    VAR result = UCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- value에는 표시된 소스 텍스트가 포함되어 있습니다.
- 예상 결과: 'ABC'. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 빈 값 처리

```vb
# 빈 값 처리
#
# 문자를 대문자로 변환합니다.
#
# String - 변환된 텍스트. 빈 줄은 비어 있습니다. 대소문자 변경은 invariant Unicode 규칙을 사용합니다. Trim/LTrim/RTrim Unicode
# whitespace를 제거하여 텍스트 내의 공백을 유지합니다.

SUB Main()
    # 빈 문자열이 허용됩니다.
    # 예상 결과: 빈 문자열. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 빈 문자열이 허용됩니다.
    VAR result = UCase('')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 빈 문자열이 허용됩니다.
- 예상 결과: 빈 문자열. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 원래 변수를 변경하지 않고 확인

```vb
# 원래 변수를 변경하지 않고 확인
#
# 문자를 대문자로 변환합니다.
#
# String - 변환된 텍스트. 빈 줄은 비어 있습니다. 대소문자 변경은 invariant Unicode 규칙을 사용합니다. Trim/LTrim/RTrim Unicode
# whitespace를 제거하여 텍스트 내의 공백을 유지합니다.

SUB Main()
    # 함수 결과는 나머지 공백을 포함하여 예상 문자열과 비교됩니다.
    # 예상 결과: 1. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 함수 결과는 나머지 공백을 포함하여 예상 문자열과 비교됩니다.
    VAR result = UCase('AbC') = 'ABC'
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 함수 결과는 나머지 공백을 포함하여 예상 문자열과 비교됩니다.
- 예상 결과: 1. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-UCase) · [en](API-UCase-en) · [uk](API-UCase-uk) · [de](API-UCase-de) · [fr](API-UCase-fr) · [it](API-UCase-it) · [es](API-UCase-es) · [zh-tw](API-UCase-zh-tw) · [ja](API-UCase-ja) · [ko](API-UCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
