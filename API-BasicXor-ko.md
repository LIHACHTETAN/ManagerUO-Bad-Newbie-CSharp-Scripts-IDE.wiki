# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

두 숫자 조건의 논리적 배타적 OR입니다. 이것은 비트별 XOR 마스크가 아닙니다.

## 정확한 구문

```text
BasicXor(left:Any, right:Any) -> Integer
```

## 매개변수

- `left` — 숫자 Integer/Decimal 또는 점과 선택적 지수가 포함된 숫자 문자열(예: "-1.25e2") 변환은 인터페이스 언어와 무관합니다. 인식할 수 없는 문자열 Unit, Array 및 Object는 0로 변환됩니다. 사용자 입력의 경우 먼저 IsNumeric를 확인하세요.
- `right` — 숫자 Integer/Decimal 또는 점과 선택적 지수가 포함된 숫자 문자열(예: "-1.25e2") 변환은 인터페이스 언어와 무관합니다. 인식할 수 없는 문자열 Unit, Array 및 Object는 0로 변환됩니다. 사용자 입력의 경우 먼저 IsNumeric를 확인하세요.

## 반환값

Integer 1 변환된 두 인수 중 정확히 하나가 0이 아닌 경우. 다른 경우에는 0. BasicXor(2,4)=0: 두 인수가 모두 true이고 비트별 결과 6는 ​​여기에 없습니다.

## 동작

- 서버 응답을 기다리지 않고 로컬로 계산됩니다.
- Decimal는 이 언어에서 double로 저장됩니다. 이진 산술 오류가 있을 수 있습니다. 이는 소수 금융 유형 .NET decimal가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicXor

두 숫자 조건의 논리적 배타적 OR입니다. 이것은 비트별 XOR 마스크가 아닙니다. 서버 응답을 기다리지 않고 로컬로 계산됩니다. Decimal는 이 언어에서 double로 저장됩니다. 이진 산술 오류가 있을 수 있습니다. 이는 소수 금융 유형 .NET decimal가 아닙니다.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicXor`.

변환된 두 인수 중 정확히 하나가 0이 아닌 경우 외부 명령의 결과는 Integer 1입니다. 다른 경우에는 0. BasicXor(2,4)=0: 두 인수가 모두 true이고 비트별 결과 6는 ​​여기에 없습니다.


## 예제

### 하나의 참 조건

```vb
# 하나의 참 조건
#
# 두 숫자 조건의 논리적 배타적 OR입니다. 이것은 비트별 XOR 마스크가 아닙니다.
#
# Integer 1 변환된 두 인수 중 정확히 하나가 0이 아닌 경우. 다른 경우에는 0. BasicXor(2,4)=0: 두 인수가 모두 true이고 비트별 결과 6는
# ​​여기에 없습니다.

SUB Main()
    # left=1는 참이고, right=0는 거짓입니다.
    # 예상 결과: 1. value는 반환된 값을 저장합니다. Print만 출력합니다.

    # left=1는 참이고, right=0는 거짓입니다.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- left=1는 참이고, right=0는 거짓입니다.
- 예상 결과: 1. value는 반환된 값을 저장합니다. Print만 출력합니다.

### 0이 아닌 두 개의 숫자

```vb
# 0이 아닌 두 개의 숫자
#
# 두 숫자 조건의 논리적 배타적 OR입니다. 이것은 비트별 XOR 마스크가 아닙니다.
#
# Integer 1 변환된 두 인수 중 정확히 하나가 0이 아닌 경우. 다른 경우에는 0. BasicXor(2,4)=0: 두 인수가 모두 true이고 비트별 결과 6는
# ​​여기에 없습니다.

SUB Main()
    # 두 값 모두 참으로 간주됩니다.
    # 예상 결과: 0. value는 반환된 값을 저장합니다. Print만 출력합니다.

    # 두 값 모두 참으로 간주됩니다.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- 두 값 모두 참으로 간주됩니다.
- 예상 결과: 0. value는 반환된 값을 저장합니다. Print만 출력합니다.

### 정확히 하나의 모드 허용

```vb
# 정확히 하나의 모드 허용
#
# 두 숫자 조건의 논리적 배타적 OR입니다. 이것은 비트별 XOR 마스크가 아닙니다.
#
# Integer 1 변환된 두 인수 중 정확히 하나가 0이 아닌 경우. 다른 경우에는 0. BasicXor(2,4)=0: 두 인수가 모두 true이고 비트별 결과 6는
# ​​여기에 없습니다.

SUB Main()
    # left=buyMode 및 right=sellMode는 스크립트 플래그입니다.
    # 0 또는 0이 아닌 둘 다 ELSE에 속합니다. 이 기능은 구매 또는 판매를 트리거하지 않습니다.

    # left=buyMode 및 right=sellMode는 스크립트 플래그입니다.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- left=buyMode 및 right=sellMode는 스크립트 플래그입니다.
- 0 또는 0이 아닌 둘 다 ELSE에 속합니다. 이 기능은 구매 또는 판매를 트리거하지 않습니다.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
