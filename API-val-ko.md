# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

전체 문자열을 정수 또는 분수로 구문 분석합니다.

## 정확한 구문

```text
val(str:String) -> Any
```

## 매개변수

- `str` — 선택적 기호, 공백, 소수점 및 지수가 포함된 숫자 텍스트입니다. Hex 0x는 지원되지 않습니다. ASC(text,fallback) 또는 UO.Hex2Int를 사용하세요.

## 반환값

Integer, Int32를 분해한 경우; 그렇지 않으면 Decimal, double를 분해할 수 있는 경우; 그렇지 않으면 Integer 0. 잘못된 입력은 숫자 0의 하나의 결과로 구별할 수 없습니다. Decimal 내에서는 금융 유형 decimal가 아닌 double가 사용됩니다.

## 동작

- 로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.
- 라인 위치와 길이는 UTF-16 단위로 계산됩니다. emoji와 같이 BMP 외부의 기호는 두 단위를 차지합니다. 이는 UTF-8 바이트 수가 아닙니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Val

전체 문자열을 정수 또는 분수로 구문 분석합니다.

등록된 양식:
```text
val(str:String) -> Any
```

로컬로 실행되며 게임 서버에 액세스하지 않습니다. 원래 문자열은 변경되지 않습니다. 결과를 저장하거나 전달해야 합니다.

테스트된 조각 C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; 기능 `Val`.

Integer, Int32를 분해한 경우; 그렇지 않으면 Decimal, double를 분해할 수 있는 경우; 그렇지 않으면 Integer 0. 잘못된 입력은 숫자 0의 하나의 결과로 구별할 수 없습니다. Decimal 내에서는 금융 유형 decimal가 아닌 double가 사용됩니다.


## 예제

### 전량

```vb
# 전량
#
# 전체 문자열을 정수 또는 분수로 구문 분석합니다.
#
# Integer, Int32를 분해한 경우; 그렇지 않으면 Decimal, double를 분해할 수 있는 경우; 그렇지 않으면
# Integer 0. 잘못된 입력은 숫자 0의 하나의 결과로 구별할 수 없습니다. Decimal 내부
# 금융 유형 decimal가 아닌 double가 사용됩니다.

SUB Main()
    # 전체 라인이 Int32에 맞습니다.
    # 예상 결과: 350(Integer). result는 표현식의 결과를 저장합니다. Print 전용
    # 보여줍니다.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 전체 라인이 Int32에 맞습니다.
- 예상 결과: 350(Integer). result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 지수가 있는 분수

```vb
# 지수가 있는 분수
#
# 전체 문자열을 정수 또는 분수로 구문 분석합니다.
#
# Integer, Int32를 분해한 경우; 그렇지 않으면 Decimal, double를 분해할 수 있는 경우; 그렇지 않으면
# Integer 0. 잘못된 입력은 숫자 0의 하나의 결과로 구별할 수 없습니다. Decimal 내부
# 금융 유형 decimal가 아닌 double가 사용됩니다.

SUB Main()
    # 지수는 분수 구문 분석에 허용됩니다. 점이 사용됩니다.
    # 예상 결과: 125(Decimal). result는 표현식의 결과를 저장합니다. Print 전용
    # 보여줍니다.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 지수는 분수 구문 분석에 허용됩니다. 점이 사용됩니다.
- 예상 결과: 125(Decimal). result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

### 관련 없는 접미사가 있는 텍스트

```vb
# 관련 없는 접미사가 있는 텍스트
#
# 전체 문자열을 정수 또는 분수로 구문 분석합니다.
#
# Integer, Int32를 분해한 경우; 그렇지 않으면 Decimal, double를 분해할 수 있는 경우; 그렇지 않으면
# Integer 0. 잘못된 입력은 숫자 0의 하나의 결과로 구별할 수 없습니다. Decimal 내부
# 금융 유형 decimal가 아닌 double가 사용됩니다.

SUB Main()
    # 일부 BASIC 구현과 달리 50 접두사는 별도로 추출되지 않습니다.
    # 예상 결과: 0(Integer). result는 표현식의 결과를 저장합니다. Print 전용
    # 보여줍니다.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**매개변수 및 실행 설명:**

- 일부 BASIC 구현과 달리 50 접두사는 별도로 추출되지 않습니다.
- 예상 결과: 0(Integer). result는 표현식의 결과를 저장합니다. Print만 보여줍니다.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
