# Fix

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

소수 부분을 0 방향으로 버립니다.

## 정확한 구문

```text
Fix(value:Any) -> Integer
```

## 매개변수

- `value` — 필수: Integer/Decimal 또는 소수점과 선택적 지수가 있는 십진 텍스트(예: "-1.25e2"). UI 언어와 무관합니다. 잘못된/16진 텍스트, Unit, Array, Object는 0입니다. 숫자 16진 리터럴은 이미 Integer입니다. NaN/Infinity도 가능합니다. 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의 -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다.

## 반환값

Integer — truncate(value). 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의 -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다. 숫자이며 ID나 성공 플래그가 아닙니다. 1/0을 성공/실패로 해석하지 마세요. 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

## 동작

- 스크립트 스레드에서 로컬 계산하며 서버 요청, 이동, 대상, 대기, 전역 변수 변경이 없습니다.
- Decimal은 이진 Double이며 .NET decimal이 아닙니다. 유한 근삿값은 오차 허용치로 비교합니다. NaN/Infinity를 좌표나 수량으로 쓰지 마세요.
- 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의 -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다.
- 반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

### 내부 함수: 호출부터 결과까지

실제 등록/변환 단계입니다. 완전한 보조 함수는 스크립트 수식을 보여 주며 플랫폼 수학 구현을 대체하지 않습니다.

#### 1. Register

Register는 한 인수 BASIC 이름을 네이티브 계산에 연결하고 변환 후 System.Math를 호출합니다. 숨은 스크립트나 서버 프로시저는 실행하지 않습니다.

Integer — truncate(value). 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의 -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다. 숫자이며 ID나 성공 플래그가 아닙니다. 1/0을 성공/실패로 해석하지 마세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `Register`.

#### 2. BasicDouble

BasicDouble은 Integer/Decimal을 유지하고 고정 문화권의 NumberStyles.Float로 텍스트를 읽으며 그 밖의 값은 0입니다. Abs는 일반 Integer를 직접 처리한 뒤 Double로 전환합니다.

필수: Integer/Decimal 또는 소수점과 선택적 지수가 있는 십진 텍스트(예: "-1.25e2"). UI 언어와 무관합니다. 잘못된/16진 텍스트, Unit, Array, Object는 0입니다. 숫자 16진 리터럴은 이미 Integer입니다. NaN/Infinity도 가능합니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicDouble`.

#### 3. BasicInteger

반올림 또는 버림 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng, Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

Integer / TRY / CATCH / FINALLY

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicInteger`.

스크립트 스레드에서 로컬 계산하며 서버 요청, 이동, 대상, 대기, 전역 변수 변경이 없습니다.


## 예제

### 직접 계산

```vb
# 직접 계산
#
# 소수 부분을 0 방향으로 버립니다.
#
# Integer — truncate(value). 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의
# -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다. 숫자이며 ID나 성공 플래그가 아닙니다. 1/0을 성공/실패로 해석하지 마세요. 반올림 또는 버림
# 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를
# 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng,
# Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

SUB Main()
    # value = 2.9; 예상 결과 2(~는 근사). value가 결과를 저장하며 CStr은 Print용으로 형식화합니다.

    VAR value = Fix(2.9)
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- value = 2.9; 예상 결과 2(~는 근사). value가 결과를 저장하며 CStr은 Print용으로 형식화합니다.

### 변수로 다른 입력 전달

```vb
# 변수로 다른 입력 전달
#
# 소수 부분을 0 방향으로 버립니다.
#
# Integer — truncate(value). 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의
# -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다. 숫자이며 ID나 성공 플래그가 아닙니다. 1/0을 성공/실패로 해석하지 마세요. 반올림 또는 버림
# 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를
# 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng,
# Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

SUB Main()
    # value = -2.9; 예상 결과 -2(~는 근사). value가 결과를 저장하며 CStr은 Print용으로 형식화합니다.

    VAR inputValue = -2.9
    VAR value = Fix(inputValue)
    UO.Print(CStr(value))
END SUB
```

**매개변수 및 실행 설명:**

- value = -2.9; 예상 결과 -2(~는 근사). value가 결과를 저장하며 CStr은 Print용으로 형식화합니다.

### 완전한 재사용 보조 함수

```vb
# 완전한 재사용 보조 함수
#
# 소수 부분을 0 방향으로 버립니다.
#
# Integer — truncate(value). 유한 입력이며 버린 결과가 -2147483648..2147483647 안에 있어야 합니다. -2.9는 -2로 floor의
# -3과 다릅니다. 범위 밖/NaN/Infinity는 유효하지 않습니다. 숫자이며 ID나 성공 플래그가 아닙니다. 1/0을 성공/실패로 해석하지 마세요. 반올림 또는 버림
# 후 결과는 유한하고 -2147483648..2147483647 범위 안이어야 합니다. NaN, 무한대, 범위 밖 결과는 TRY/CATCH로 처리할 수 있는 실행 오류를
# 발생시키며 FINALLY는 실행됩니다. 대입이 실패하면 변수의 이전 값이 유지됩니다. 값을 제한하거나 최소 Integer로 바꾸지 않습니다. CInt, CLng,
# Int, Fix에 공통으로 적용되며 잘못된 문자열은 기존 규칙대로 0으로 변환됩니다.

# manual-check: scalar-math Fix
SUB Main()
    # total>=0, size>0은 완전한 묶음 수입니다. 27/5는 5입니다. 잘못된 입력의 대체값 0은 묶음이 없어도 나옵니다. 몫은 Integer 범위 안이어야
    # 합니다.

    VAR value = WholeBatches(27,5)
    UO.Print(CStr(value))
END SUB

SUB WholeBatches(total,size)
    IF total < 0 OR size <= 0 THEN
        RETURN 0
    END IF
    RETURN Fix(CDbl(total)/CDbl(size))
END SUB
```

**매개변수 및 실행 설명:**

- total>=0, size>0은 완전한 묶음 수입니다. 27/5는 5입니다. 잘못된 입력의 대체값 0은 묶음이 없어도 나옵니다. 몫은 Integer 범위 안이어야 합니다.

---

[ru](API-Fix) · [en](API-Fix-en) · [uk](API-Fix-uk) · [de](API-Fix-de) · [fr](API-Fix-fr) · [it](API-Fix-it) · [es](API-Fix-es) · [zh-tw](API-Fix-zh-tw) · [ja](API-Fix-ja) · [ko](API-Fix-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
