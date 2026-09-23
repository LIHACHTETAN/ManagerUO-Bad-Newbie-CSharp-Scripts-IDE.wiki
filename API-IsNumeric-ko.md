# IsNumeric

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

입력을 수량, 간격, 한도로 쓰기 전에 숫자인지 검사합니다.

## 정확한 구문

```text
IsNumeric(value:Any) -> Integer
```

## 매개변수

- `value` — 모든 런타임 종류를 허용하는 필수 인수 하나입니다. Integer/Decimal은 항상 통과합니다. String은 부호, 소수점, 앞뒤 공백, 지수를 허용합니다. 쉼표, 16진수 텍스트, 빈 텍스트, Array, Object, Unit은 통과하지 않습니다.

## 반환값

숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

## 동작

- 모든 런타임 종류를 허용하는 필수 인수 하나입니다. Integer/Decimal은 항상 통과합니다. String은 부호, 소수점, 앞뒤 공백, 지수를 허용합니다. 쉼표, 16진수 텍스트, 빈 텍스트, Array, Object, Unit은 통과하지 않습니다.
- 숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

### 내부 함수: 호출부터 결과까지

입력을 수량, 간격, 한도로 쓰기 전에 숫자인지 검사합니다.

#### 1. BasicIsNumeric

모든 런타임 종류를 허용하는 필수 인수 하나입니다. Integer/Decimal은 항상 통과합니다. String은 부호, 소수점, 앞뒤 공백, 지수를 허용합니다. 쉼표, 16진수 텍스트, 빈 텍스트, Array, Object, Unit은 통과하지 않습니다.

숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicIsNumeric`.




## 예제

### IsNumeric — 1

```vb
# IsNumeric — 1
#
# 입력을 수량, 간격, 한도로 쓰기 전에 숫자인지 검사합니다.
#
# 숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을
# 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

SUB Main()
    # 부호와 지수가 있는 " -1.5e2 "는 1을 반환합니다. 게임 동작이 음수 수량을 허용한다는 뜻은 아닙니다.

    RETURN IsNumeric(" -1.5e2 ")
END SUB
```

**매개변수 및 실행 설명:**

- 부호와 지수가 있는 " -1.5e2 "는 1을 반환합니다. 게임 동작이 음수 수량을 허용한다는 뜻은 아닙니다.

### IsNumeric — 2

```vb
# IsNumeric — 2
#
# 입력을 수량, 간격, 한도로 쓰기 전에 숫자인지 검사합니다.
#
# 숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을
# 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

SUB Main()
    # "0x0EED"는 0입니다. 16진수 그래픽 텍스트는 적절한 ID/type 변환을 사용하세요.

    RETURN IsNumeric("0x0EED")
END SUB
```

**매개변수 및 실행 설명:**

- "0x0EED"는 0입니다. 16진수 그래픽 텍스트는 적절한 ID/type 변환을 사용하세요.

### IsNumeric — 3

```vb
# IsNumeric — 3
#
# 입력을 수량, 간격, 한도로 쓰기 전에 숫자인지 검사합니다.
#
# 숫자 또는 해석 가능한 숫자 텍스트이면 Integer 1(True), 아니면 0(False)입니다. IF result, result = True, result = 1을
# 쓸 수 있습니다. NaN, Infinity, 넘치는 지수도 통과할 수 있으므로 유한값이나 게임 범위 검사가 아닙니다.

SUB Main()
    # ReadQuantity는 text="25", maximum=100을 받아 Integer 25를 반환합니다. 1..maximum의 유한 정수만 허용하며 빈 텍스트,
    # NaN, 소수, 상한 초과는 아이템 동작 전에 -1로 거부합니다.

    RETURN ReadQuantity("25",100)
END SUB

SUB ReadQuantity(text,maximum)
    IF NOT IsNumeric(text) THEN
        RETURN -1
    END IF
    IF NOT IsNumeric(maximum) THEN
        RETURN -1
    END IF
    VAR limit = CDbl(maximum)
    IF CStr(limit) = "NaN" OR limit < 1 OR limit > 2147483647 THEN
        RETURN -1
    END IF
    VAR quantity = CDbl(text)
    IF CStr(quantity) = "NaN" OR quantity < 1 OR quantity > limit THEN
        RETURN -1
    END IF
    IF quantity <> Fix(quantity) THEN
        RETURN -1
    END IF
    RETURN CInt(quantity)
END SUB
```

**매개변수 및 실행 설명:**

- ReadQuantity는 text="25", maximum=100을 받아 Integer 25를 반환합니다. 1..maximum의 유한 정수만 허용하며 빈 텍스트, NaN, 소수, 상한 초과는 아이템 동작 전에 -1로 거부합니다.

[Русский](API-IsNumeric) · [English](API-IsNumeric-en) · [Українська](API-IsNumeric-uk) · [Français](API-IsNumeric-fr) · [Deutsch](API-IsNumeric-de) · [Italiano](API-IsNumeric-it) · [Español](API-IsNumeric-es) · [繁體中文](API-IsNumeric-zh-tw) · [日本語](API-IsNumeric-ja) · [한국어](API-IsNumeric-ko)
