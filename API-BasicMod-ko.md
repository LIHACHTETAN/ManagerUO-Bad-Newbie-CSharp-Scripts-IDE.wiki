# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

정수 나누기의 나머지를 계산합니다. BASIC는 Mod 연산자도 사용합니다.

## 정확한 구문

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## 매개변수

- `numerator` — 부호 있는 정수 int32는 피제수입니다.
- `denominator` — 부호 있는 정수 int32는 제수입니다. 0은 오류 BASIC Mod cannot divide by zero를 유발합니다.

## 반환값

Integer - 나머지. 0이 아닌 나머지의 부호는 배당금의 부호와 일치합니다. 제수 -1는 최소 int32를 포함하여 0를 제공합니다.

## 동작

- 서버 응답을 기다리지 않고 로컬로 계산됩니다.
- Decimal는 이 언어에서 double로 저장됩니다. 이진 산술 오류가 있을 수 있습니다. 이는 소수 금융 유형 .NET decimal가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. BasicMod

정수 나누기의 나머지를 계산합니다. BASIC는 Mod 연산자도 사용합니다. 오류 분기에서는 NativeSubrutineException가 발생합니다. 조건은 코드에 나와 있습니다. 서버 응답을 기다리지 않고 로컬로 계산됩니다. Decimal는 이 언어에서 double로 저장됩니다. 이진 산술 오류가 있을 수 있습니다. 이는 소수 금융 유형 .NET decimal가 아닙니다.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `BasicMod`.

외부 명령의 결과: Integer - 나머지. 0이 아닌 나머지의 부호는 배당금의 부호와 일치합니다. 제수 -1는 최소 int32를 포함하여 0를 제공합니다.


## 예제

### 나눗셈의 나머지

```vb
# 나눗셈의 나머지
#
# 정수 나누기의 나머지를 계산합니다. BASIC는 Mod 연산자도 사용합니다.
#
# Integer - 나머지. 0이 아닌 나머지의 부호는 배당금의 부호와 일치합니다. 제수 -1는 최소 int32를 포함하여 0를 제공합니다.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # 예상 결과: 2. value는 반환된 값을 저장합니다. Print만 출력합니다.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- numerator=17, denominator=5: 17=3*5+2.
- 예상 결과: 2. value는 반환된 값을 저장합니다. Print만 출력합니다.

### 마이너스 배당

```vb
# 마이너스 배당
#
# 정수 나누기의 나머지를 계산합니다. BASIC는 Mod 연산자도 사용합니다.
#
# Integer - 나머지. 0이 아닌 나머지의 부호는 배당금의 부호와 일치합니다. 제수 -1는 최소 int32를 포함하여 0를 제공합니다.

SUB Main()
    # numerator=-17, denominator=5. 이는 나머지이며 항상 양수인 modulo는 아닙니다.
    # 예상 결과: -2. value는 반환된 값을 저장합니다. Print만 출력합니다.

    # numerator=-17, denominator=5. 이는 나머지이며 항상 양수인 modulo는 아닙니다.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- numerator=-17, denominator=5. 이는 나머지이며 항상 양수인 modulo는 아닙니다.
- 예상 결과: -2. value는 반환된 값을 저장합니다. Print만 출력합니다.

### 5주기마다 한 번씩 작업을 수행합니다.

```vb
# 5주기마다 한 번씩 작업을 수행합니다.
#
# 정수 나누기의 나머지를 계산합니다. BASIC는 Mod 연산자도 사용합니다.
#
# Integer - 나머지. 0이 아닌 나머지의 부호는 배당금의 부호와 일치합니다. 제수 -1는 최소 int32를 포함하여 0를 제공합니다.

SUB Main()
    # numerator=i - 반복 횟수, denominator=5 - 기간.
    # i=5 및 i=10인 경우 메시지가 나타납니다. 루프는 유한하며 게임에서 아무것도 움직이지 않습니다.

    # numerator=i - 반복 횟수, denominator=5 - 기간.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**매개변수 및 실행 설명:**

- numerator=i - 반복 횟수, denominator=5 - 기간.
- i=5 및 i=10인 경우 메시지가 나타납니다. 루프는 유한하며 게임에서 아무것도 움직이지 않습니다.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
