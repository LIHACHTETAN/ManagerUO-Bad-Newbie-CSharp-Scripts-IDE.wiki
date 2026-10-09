# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

정수를 16진수 텍스트로 형식화합니다.

## 정확한 구문

```text
Hex(value:Integer) -> String
```

## 매개변수

- `value` — 부호 있는 정수 Int32. 음수 값은 2의 보수 32 비트로 표시됩니다.

## 반환값

String - 0x 접두사가 없고 고정된 최소 너비가 없는 숫자 0..9/A..F. Hex(0)는 "0", Hex(-1) - "FFFFFFFF"를 제공합니다. 이는 graphic나 serial 자체가 아닌 텍스트입니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

정수를 16진수 텍스트로 형식화합니다. 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다. 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: String - 0x 접두사가 없고 고정된 최소 너비가 없는 숫자 0..9/A..F. Hex(0)는 "0", Hex(-1) - "FFFFFFFF"를 제공합니다. 이는 graphic나 serial 자체가 아닌 텍스트입니다.


## 예제

### 그래픽 type를 hex로

```vb
# 그래픽 type를 hex로
#
# 정수를 16진수 텍스트로 형식화합니다.
#
# String - 0x 접두사가 없고 고정된 최소 너비가 없는 숫자 0..9/A..F. Hex(0)는 "0", Hex(-1) - "FFFFFFFF"를 제공합니다. 이는
# graphic나 serial 자체가 아닌 텍스트입니다.

SUB Main()
    # 3821는 0x0EED의 10진수 값입니다.
    # 예상 결과: 문자열 EED. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 3821는 0x0EED의 10진수 값입니다.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 3821는 0x0EED의 10진수 값입니다.
- 예상 결과: 문자열 EED. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 출력 serial에 대한 접두사 추가

```vb
# 출력 serial에 대한 접두사 추가
#
# 정수를 16진수 텍스트로 형식화합니다.
#
# String - 0x 접두사가 없고 고정된 최소 너비가 없는 숫자 0..9/A..F. Hex(0)는 "0", Hex(-1) - "FFFFFFFF"를 제공합니다. 이는
# graphic나 serial 자체가 아닌 텍스트입니다.

SUB Main()
    # 접두사는 명시적으로 추가됩니다. 숫자는 모든 32 비트를 저장합니다.
    # 예상 결과: 문자열 0x40001234. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # 접두사는 명시적으로 추가됩니다. 숫자는 모든 32 비트를 저장합니다.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 접두사는 명시적으로 추가됩니다. 숫자는 모든 32 비트를 저장합니다.
- 예상 결과: 문자열 0x40001234. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 부호 있는 음수 값

```vb
# 부호 있는 음수 값
#
# 정수를 16진수 텍스트로 형식화합니다.
#
# String - 0x 접두사가 없고 고정된 최소 너비가 없는 숫자 0..9/A..F. Hex(0)는 "0", Hex(-1) - "FFFFFFFF"를 제공합니다. 이는
# graphic나 serial 자체가 아닌 텍스트입니다.

SUB Main()
    # -1는 쌍보 Int32의 8자리 hex로 표시됩니다.
    # 예상 결과: 문자열 FFFFFFFF. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

    # -1는 쌍보 Int32의 8자리 hex로 표시됩니다.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- -1는 쌍보 Int32의 8자리 hex로 표시됩니다.
- 예상 결과: 문자열 FFFFFFFF. result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
