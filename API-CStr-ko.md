# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

스크립트 값을 텍스트로 변환합니다.

## 정확한 구문

```text
CStr(value:Any) -> String
```

## 매개변수

- `value` — BASIC의 모든 값: 숫자, String, Array, Object 또는 Unit.

## 반환값

String: 숫자는 언어 Windows에 관계없이 분수에 점이 있는 형식으로 지정됩니다. 라인이 저장되었습니다. Array는 요소의 텍스트를 | 기호로 연결하고, Object는 객체 유형의 이름을 제공하고, Unit는 <unit> 텍스트를 제공합니다. 이는 배열의 가역적 직렬화가 아닌 출력 표현입니다.

## 동작

- 숫자 형식은 현지화와 무관합니다. 접두사가 없는 명시적 hex의 경우 Hex를 사용합니다.
- 구분자 | 내부 배열 요소는 이스케이프되지 않습니다. 구조화된 데이터를 저장하려면 CStr(Array)를 구문 분석하는 대신 명시적 필드를 사용하세요.
- 원형 배열(직접 또는 간접적으로 자신을 포함)과 256 수준 이상의 중첩으로 인해 스크립트 오류가 발생합니다. 두 개의 독립 요소가 있는 동일한 중첩 배열이 허용됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

스크립트 값을 텍스트로 변환합니다. 숫자 형식은 현지화와 무관합니다. 접두사가 없는 명시적 hex의 경우 Hex를 사용합니다. 구분자 | 내부 배열 요소는 이스케이프되지 않습니다. 구조화된 데이터를 저장하려면 CStr(Array)를 구문 분석하는 대신 명시적 필드를 사용하세요. 원형 배열(직접 또는 간접적으로 자신을 포함)과 256 수준 이상의 중첩으로 인해 스크립트 오류가 발생합니다. 두 개의 독립 요소가 있는 동일한 중첩 배열이 허용됩니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: String: 숫자는 언어 Windows에 관계없이 분수에 점이 표시되어 형식화됩니다. 라인이 저장되었습니다. Array는 요소의 텍스트를 | 기호로 연결하고, Object는 객체 유형의 이름을 제공하고, Unit는 <unit> 텍스트를 제공합니다. 이는 배열의 가역적 직렬화가 아닌 출력 표현입니다.


## 예제

### 모든 인터페이스 언어의 분수

```vb
# 모든 인터페이스 언어의 분수
#
# 스크립트 값을 텍스트로 변환합니다.
#
# String: 숫자는 언어 Windows에 관계없이 분수에 점이 있는 형식으로 지정됩니다. 라인이 저장되었습니다. Array는 요소의 텍스트를 | 기호로 연결하고,
# Object는 객체 유형의 이름을 제공하고, Unit는 <unit> 텍스트를 제공합니다. 이는 배열의 가역적 직렬화가 아닌 출력 표현입니다.

SUB Main()
    # value-Decimal. 소수 구분 기호는 항상 점입니다.
    # 예상 결과: 문자열 -1.25. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # value-Decimal. 소수 구분 기호는 항상 점입니다.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- value-Decimal. 소수 구분 기호는 항상 점입니다.
- 예상 결과: 문자열 -1.25. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 숫자로 메시지 작성하기

```vb
# 숫자로 메시지 작성하기
#
# 스크립트 값을 텍스트로 변환합니다.
#
# String: 숫자는 언어 Windows에 관계없이 분수에 점이 있는 형식으로 지정됩니다. 라인이 저장되었습니다. Array는 요소의 텍스트를 | 기호로 연결하고,
# Object는 객체 유형의 이름을 제공하고, Unit는 <unit> 텍스트를 제공합니다. 이는 배열의 가역적 직렬화가 아닌 출력 표현입니다.

SUB Main()
    # CStr는 Integer를 변환하여 서명에 연결합니다.
    # 예상 결과: 문자열 Amount: 50. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # CStr는 Integer를 변환하여 서명에 연결합니다.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- CStr는 Integer를 변환하여 서명에 연결합니다.
- 예상 결과: 문자열 Amount: 50. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 다시 구문 분석하지 않고 문자열을 저장합니다.

```vb
# 다시 구문 분석하지 않고 문자열을 저장합니다.
#
# 스크립트 값을 텍스트로 변환합니다.
#
# String: 숫자는 언어 Windows에 관계없이 분수에 점이 있는 형식으로 지정됩니다. 라인이 저장되었습니다. Array는 요소의 텍스트를 | 기호로 연결하고,
# Object는 객체 유형의 이름을 제공하고, Unit는 <unit> 텍스트를 제공합니다. 이는 배열의 가역적 직렬화가 아닌 출력 표현입니다.

SUB Main()
    # 입력은 이미 String입니다. hex는 10진수로 변환되지 않습니다.
    # 예상 결과: 문자열 0x0EED. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 입력은 이미 String입니다. hex는 10진수로 변환되지 않습니다.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 입력은 이미 String입니다. hex는 10진수로 변환되지 않습니다.
- 예상 결과: 문자열 0x0EED. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
