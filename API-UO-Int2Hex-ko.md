# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Integer를 hexadecimal serial 문자열로 형식화합니다.

## 정확한 구문

```text
UO.Int2Hex(value:Any) -> String
```

## 매개변수

- `value` — Integer 또는 숫자/hex-텍스트; Decimal는 오버플로 검사를 통해 0으로 잘립니다. 개체 별칭을 찾을 수 없습니다.

## 반환값

String "0xXXXXXXXX": 8개의 hex 자리, 모두 32 비트 Integer. 음수 값은 2의 보수로 표시됩니다.

## 동작

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.
- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Int2Hex

Integer를 hexadecimal serial 문자열로 형식화합니다.

NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.

숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 기능 `ToInt`.

#### 3. ToHex

숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.

String "0xXXXXXXXX": 8개의 hex 자리, 모두 32 비트 Integer. 음수 값은 2의 보수로 표시됩니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 기능 `ToHex`.

숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# Integer를 hexadecimal serial 문자열로 형식화합니다.
#
# String "0xXXXXXXXX": 8개의 hex 자리, 모두 32 비트 Integer. 음수 값 표시
# 추가 코드에서.

Sub Main()
    # Integer를 hexadecimal serial 문자열로 형식화합니다.

    # Integer를 hexadecimal serial 문자열로 형식화합니다.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**매개변수 및 실행 설명:**

- Integer를 hexadecimal serial 문자열로 형식화합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# Integer를 hexadecimal serial 문자열로 형식화합니다.
#
# String "0xXXXXXXXX": 8개의 hex 자리, 모두 32 비트 Integer. 음수 값 표시
# 추가 코드에서.

Sub Main()
    # NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어
    # -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 존재 확인이 아닙니다
    # serial.

    # NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**매개변수 및 실행 설명:**

- NumberConversions.ToInt가 변환을 수행한 다음 ToHex가 X8 형식을 사용합니다. 예를 들어 -1는 "0xFFFFFFFF"를 제공합니다. 잘못된 숫자 텍스트로 인해 오류가 발생합니다. 이것은 serial의 존재 여부를 테스트하는 것이 아닙니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# Integer를 hexadecimal serial 문자열로 형식화합니다.
#
# String "0xXXXXXXXX": 8개의 hex 자리, 모두 32 비트 Integer. 음수 값 표시
# 추가 코드에서.

Sub Main()
    # 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부를 확인합니다. UO.Exists
    # 별도로.

    # 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**매개변수 및 실행 설명:**

- 숫자를 표현하려면 변환만으로 충분합니다. 물체의 존재 여부는 UO.Exists에 의해 별도로 확인됩니다.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
