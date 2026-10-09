# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

숫자 값이나 숫자 텍스트를 Integer로 변환합니다.

## 정확한 구문

```text
UO.Hex2Int(value:Any) -> Integer
```

## 매개변수

- `value` — 0x가 포함된 Integer, Decimal, decimal-텍스트 또는 hex-텍스트. 가장자리와 기호 주변에 공백이 허용됩니다. 여기서는 별칭 문자열 "self"/"lasttarget"가 허용되지 않습니다.

## 반환값

32 비트가 있는 Integer; hex 0xFFFFFFFF는 ​​-1를 제공합니다. Decimal는 범위 검사를 통해 0으로 잘립니다. NumberConversions.ToInt의 Array 및 Unit는 0를 제공합니다.

## 동작

- 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException, 지원되지 않는 유형 - InvalidCastException를 제공합니다. 오버플로 Decimal - 변환 오류.
- 역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Hex2Int

숫자 값이나 숫자 텍스트를 Integer로 변환합니다.

이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException, 지원되지 않는 유형 - InvalidCastException를 제공합니다. 오버플로 Decimal - 변환 오류.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Hex2Int`.

#### 2. ToInt

이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException, 지원되지 않는 유형 - InvalidCastException를 제공합니다. 오버플로 Decimal - 변환 오류.

역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 기능 `ToInt`.

#### 3. TryStr2Int

역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.

32 비트가 있는 Integer; hex 0xFFFFFFFF는 ​​-1를 제공합니다. Decimal는 범위 검사를 통해 0으로 잘립니다. NumberConversions.ToInt의 Array 및 Unit는 0를 제공합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; 기능 `TryStr2Int`.

역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.
#
# 32 비트가 있는 Integer; hex 0xFFFFFFFF는 -1를 제공합니다. Decimal는 범위 검사를 통해 0으로 잘립니다.
# NumberConversions.ToInt의 Array 및 Unit는 0를 제공합니다.

Sub Main()
    # 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.

    # 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**매개변수 및 실행 설명:**

- 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.
#
# 32 비트가 있는 Integer; hex 0xFFFFFFFF는 -1를 제공합니다. Decimal는 범위 검사를 통해 0으로 잘립니다.
# NumberConversions.ToInt의 Array 및 Unit는 0를 제공합니다.

Sub Main()
    # 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException를 제공합니다.
    # 지원되지 않는 유형 - InvalidCastException; 오버플로 Decimal - 변환 오류.

    # 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException, 지원되지 않는 유형 - InvalidCastException를 제공합니다. 오버플로 Decimal - 변환 오류.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**매개변수 및 실행 설명:**

- 이름에도 불구하고 10진수 텍스트가 허용됩니다. 잘못된 텍스트는 FormatException, 지원되지 않는 유형 - InvalidCastException를 제공합니다. 오버플로 Decimal - 변환 오류.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 숫자 값이나 숫자 텍스트를 Integer로 변환합니다.
#
# 32 비트가 있는 Integer; hex 0xFFFFFFFF는 -1를 제공합니다. Decimal는 범위 검사를 통해 0으로 잘립니다.
# NumberConversions.ToInt의 Array 및 Unit는 0를 제공합니다.

Sub Main()
    # 역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.

    # 역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**매개변수 및 실행 설명:**

- 역방향 서식 - UO.Int2Hex. 변환은 객체의 존재를 증명하지 않습니다.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
