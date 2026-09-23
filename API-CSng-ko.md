# CSng

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Basic](Basic-Language-Manual)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

계산에 사용할 숫자 설정을 읽습니다. 예를 들어 초 단위의 대기 시간입니다.

## 정확한 구문

```text
CSng(value:Any) -> Decimal
```

## 매개변수

- `value` — Integer/Decimal 또는 숫자 String 하나가 필수입니다. 문자열은 언어와 무관하게 소수점과 선택적 지수를 쓰며 "0x0EED"는 여기서 숫자 텍스트가 아닙니다. 잘못된 텍스트, Array, Object, Unit은 0이 됩니다. 입력을 IsNumeric으로 먼저 검사하세요.

## 반환값

64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

## 동작

- Integer/Decimal 또는 숫자 String 하나가 필수입니다. 문자열은 언어와 무관하게 소수점과 선택적 지수를 쓰며 "0x0EED"는 여기서 숫자 텍스트가 아닙니다. 잘못된 텍스트, Array, Object, Unit은 0이 됩니다. 입력을 IsNumeric으로 먼저 검사하세요.
- 64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

### 내부 함수: 호출부터 결과까지

계산에 사용할 숫자 설정을 읽습니다. 예를 들어 초 단위의 대기 시간입니다.

#### 1. BasicDouble

Integer/Decimal 또는 숫자 String 하나가 필수입니다. 문자열은 언어와 무관하게 소수점과 선택적 지수를 쓰며 "0x0EED"는 여기서 숫자 텍스트가 아닙니다. 잘못된 텍스트, Array, Object, Unit은 0이 됩니다. 입력을 IsNumeric으로 먼저 검사하세요.

64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicDouble`.




## 예제

### CSng — 1

```vb
# CSng — 1
#
# 계산에 사용할 숫자 설정을 읽습니다. 예를 들어 초 단위의 대기 시간입니다.
#
# 64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은
# 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

SUB Main()
    # value="0.35"는 소수점이 있는 텍스트입니다. Main은 Decimal 0.35초를 반환하며 기다리지 않습니다.

    RETURN CSng("0.35")
END SUB
```

**매개변수 및 실행 설명:**

- value="0.35"는 소수점이 있는 텍스트입니다. Main은 Decimal 0.35초를 반환하며 기다리지 않습니다.

### CSng — 2

```vb
# CSng — 2
#
# 계산에 사용할 숫자 설정을 읽습니다. 예를 들어 초 단위의 대기 시간입니다.
#
# 64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은
# 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

SUB Main()
    # value="3e1"은 30입니다. 4로 나누면 Decimal 7.5이며 지수 표기는 UI 언어와 무관합니다.

    VAR total = CSng("3e1")
    RETURN total / 4
END SUB
```

**매개변수 및 실행 설명:**

- value="3e1"은 30입니다. 4로 나누면 Decimal 7.5이며 지수 표기는 UI 언어와 무관합니다.

### CSng — 3

```vb
# CSng — 3
#
# 계산에 사용할 숫자 설정을 읽습니다. 예를 들어 초 단위의 대기 시간입니다.
#
# 64비트 double로 저장하는 Decimal입니다. CDbl과 CSng는 같은 변환과 정밀도를 쓰며 CSng도 32비트 Single로 줄이지 않습니다. 잘못된 입력은
# 0이므로 0만으로 성공을 판정할 수 없습니다. NaN이나 Infinity도 반환할 수 있어 범위를 따로 검사해야 합니다.

SUB Main()
    # Milliseconds는 secondsText="0.35"를 받습니다. 숫자가 아닌 텍스트, NaN, 0.1..5초 밖의 값은 -1입니다. 나머지는 1000을 곱해
    # 나중에 기다릴 때 쓸 Decimal 350을 반환합니다. 여기서는 Wait를 호출하지 않습니다.

    RETURN Milliseconds("0.35")
END SUB

SUB Milliseconds(secondsText)
    IF NOT IsNumeric(secondsText) THEN
        RETURN -1
    END IF
    VAR seconds = CSng(secondsText)
    IF CStr(seconds) = "NaN" OR seconds < 0.1 OR seconds > 5 THEN
        RETURN -1
    END IF
    RETURN seconds * 1000
END SUB
```

**매개변수 및 실행 설명:**

- Milliseconds는 secondsText="0.35"를 받습니다. 숫자가 아닌 텍스트, NaN, 0.1..5초 밖의 값은 -1입니다. 나머지는 1000을 곱해 나중에 기다릴 때 쓸 Decimal 350을 반환합니다. 여기서는 Wait를 호출하지 않습니다.

[Русский](API-CSng) · [English](API-CSng-en) · [Українська](API-CSng-uk) · [Français](API-CSng-fr) · [Deutsch](API-CSng-de) · [Italiano](API-CSng-it) · [Español](API-CSng-es) · [繁體中文](API-CSng-zh-tw) · [日本語](API-CSng-ja) · [한국어](API-CSng-ko)
