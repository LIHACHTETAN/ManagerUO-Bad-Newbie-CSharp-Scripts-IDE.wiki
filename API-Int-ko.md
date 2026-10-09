# Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Int(value)는 Basic 숫자를 음의 무한대 방향으로 내림합니다.

## 정확한 구문

```text
Int(value:Any) -> Integer
```

## 매개변수

- `value` — Integer/Decimal 또는 숫자 문자열 하나가 필수입니다. 소수점은 표시 언어와 관계없이 점입니다. 잘못된 문자열, Array, Object, Unit은 0으로 변환되므로 IsNumeric으로 입력을 확인하세요.

## 반환값

Integer: floor(value)입니다. 예: 2.9 -> 2, -2.9 -> -3. 내림한 값은 부호 있는 Int32 범위에 있어야 하며 비유한 값이나 범위 밖 입력을 사용하지 마세요. 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

## 동작

- 둘 다 게임 조회 없이 로컬에서 계산합니다. 인수를 생략하면 오류입니다. 능력치는 Int()/Str()가 아닌 UO.Int()/UO.Str()로 읽습니다. Int는 BasicDouble과 Math.Floor를 사용하고 Str는 종류에 맞는 InternalSubrutines.Str와 고정 문화권 형식을 사용합니다.
- 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Register

Int(value)는 숫자 Basic를 마이너스 무한대로 내림합니다. 두 기능 모두 게임을 참조하지 않고 로컬로 평가됩니다. 인수가 없으면 오류입니다. Int() 및 Str()는 특성을 읽지 않습니다. 이를 위해 UO.Int() 및 UO.Str()가 사용됩니다. Int는 ​​BasicDouble 및 Math.Floor를 통과합니다. Str는 언어 독립적 형식을 사용하여 해당 InternalSubrutines.Str를 선택합니다. 반올림 후 결과는 최종이어야 하며 -2147483648..2147483647에 위치해야 합니다. NaN, 무한대 및 이 범위를 초과하면 TRY/CATCH에서 런타임 오류가 발생합니다. FINALLY가 실행 중입니다. 오류가 발생하면 할당은 변수의 이전 값을 변경하지 않습니다. 번호는 잘리거나 최소 Integer로 대체되지 않습니다. 이 규칙은 CInt, CLng, Int 및 Fix에 공통됩니다. 잘못된 텍스트는 동일한 규칙에 따라 0로 변환됩니다.

```csharp
                    "RESULT -> rounded Decimal value" }, InjectionValueKind.Decimal));
            metadata.Add(new NativeSubrutineDefinition("Int", (Func<InjectionValue, int>)(value => BasicInteger(Math.Floor(BasicDouble(value)), "Int"))));
            metadata.Add(new NativeSubrutineDefinition("Fix", (Func<InjectionValue, int>)(value => BasicInteger(Math.Truncate(BasicDouble(value)), "Fix"))));
            metadata.Add(new NativeSubrutineDefinition("CInt", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CInt"))));
            metadata.Add(new NativeSubrutineDefinition("CDbl", 1,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Register`.

외부 명령의 결과: Integer: floor(value), 예: 2.9 -> 2, -2.9 -> -3. 반올림된 숫자는 부호 있는 Int32에 맞아야 합니다. 무한대, NaN 및 초과 범위를 사용하지 마십시오. 반올림 후 결과는 최종이어야 하며 -2147483648..2147483647에 위치해야 합니다. NaN, 무한대 및 이 범위를 초과하면 TRY/CATCH에서 런타임 오류가 발생합니다. FINALLY가 실행 중입니다. 오류가 발생하면 할당은 변수의 이전 값을 변경하지 않습니다. 숫자는 잘리거나 최소 Integer로 대체되지 않습니다. 이 규칙은 CInt, CLng, Int 및 Fix에 공통적으로 적용됩니다. 잘못된 텍스트는 동일한 규칙에 따라 0로 변환됩니다.


## 예제

### Int — 1

```vb
# Int — 1
#
# Int(value)는 Basic 숫자를 음의 무한대 방향으로 내림합니다.
#
# Integer: floor(value)입니다. 예: 2.9 -> 2, -2.9 -> -3. 내림한 값은 부호 있는 Int32 범위에 있어야 하며 비유한 값이나 범위 밖
# 입력을 사용하지 마세요. 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는
# TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소
# Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

SUB Main()
    # value=2.9입니다. 내림 결과 Integer 2를 Main이 반환합니다.

    RETURN Int(2.9)
END SUB
```

**매개변수 및 실행 설명:**

- value=2.9입니다. 내림 결과 Integer 2를 Main이 반환합니다.

### Int — 2

```vb
# Int — 2
#
# Int(value)는 Basic 숫자를 음의 무한대 방향으로 내림합니다.
#
# Integer: floor(value)입니다. 예: 2.9 -> 2, -2.9 -> -3. 내림한 값은 부호 있는 Int32 범위에 있어야 하며 비유한 값이나 범위 밖
# 입력을 사용하지 마세요. 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는
# TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소
# Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

SUB Main()
    # value=-2.9입니다. 내림은 -3이며 0 방향 버림이라면 -2입니다. Main은 Integer -3을 반환합니다.

    VAR value = -2.9
    RETURN Int(value)
END SUB
```

**매개변수 및 실행 설명:**

- value=-2.9입니다. 내림은 -3이며 0 방향 버림이라면 -2입니다. Main은 Integer -3을 반환합니다.

### Int — 3

```vb
# Int — 3
#
# Int(value)는 Basic 숫자를 음의 무한대 방향으로 내림합니다.
#
# Integer: floor(value)입니다. 예: 2.9 -> 2, -2.9 -> -3. 내림한 값은 부호 있는 Int32 범위에 있어야 하며 비유한 값이나 범위 밖
# 입력을 사용하지 마세요. 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는
# TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소
# Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

SUB Main()
    # WholeUnits는 total=27, size=5를 받습니다. size<=0이면 0, 아니면 Int(total/size)가 5.4를 내립니다. Main은 완전한 단위
    # 수 5를 반환합니다. 함수와 두 매개변수 전체가 정의되어 있습니다.

    RETURN WholeUnits(27,5)
END SUB

SUB WholeUnits(total,size)
    IF size <= 0 THEN
        RETURN 0
    END IF
    RETURN Int(total/size)
END SUB
```

**매개변수 및 실행 설명:**

- WholeUnits는 total=27, size=5를 받습니다. size<=0이면 0, 아니면 Int(total/size)가 5.4를 내립니다. Main은 완전한 단위 수 5를 반환합니다. 함수와 두 매개변수 전체가 정의되어 있습니다.

---

[ru](API-Int) · [en](API-Int-en) · [uk](API-Int-uk) · [de](API-Int-de) · [fr](API-Int-fr) · [it](API-Int-it) · [es](API-Int-es) · [zh-tw](API-Int-zh-tw) · [ja](API-Int-ja) · [ko](API-Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
