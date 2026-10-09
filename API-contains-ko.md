# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.

## 정확한 구문

```text
contains(collection:Any, flag:Any) -> Integer
```

## 매개변수

- `collection` — 비트마스크의 경우 Integer, 하위 문자열의 경우 String, 요소의 경우 Array입니다.
- `flag` — 각각 Integer-마스크, String-하위 문자열 또는 원하는 배열 값.

## 반환값

Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 - Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지 않습니다.

## 동작

- 외부 요소를 비교해도 컬렉션은 변경되지 않습니다. Integer 1는 Decimal 1.0와 동일하지만 문자열 "1"는 동일하지 않습니다.
- 서로 다른 두 배열의 내용을 비교하려면 해당 요소를 명시적으로 반복합니다. 동일한 형식의 Array는 평등을 의미하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Contains

인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다. 외부 요소를 비교해도 컬렉션은 변경되지 않습니다. Integer 1는 Decimal 1.0와 동일하지만 문자열 "1"는 동일하지 않습니다. 서로 다른 두 배열의 내용을 비교하려면 해당 요소를 명시적으로 반복합니다. 동일한 외관 Array는 평등을 의미하지 않습니다.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Contains`.

외부 명령의 결과: Integer Boolean: 1 - 조건이 충족됨, 0 - 충족되지 않음. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 - Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지 않습니다.


## 예제

### 체크리스트 항목

```vb
# 체크리스트 항목
#
# 인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.
#
# Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로
# 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 -
# Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지
# 않습니다.

SUB Main()
    # DIM values(1)는 두 개의 요소를 생성합니다. 명령의 첫 번째 인수는 Array이고 두 번째 인수는 숫자 20입니다.
    # 외부 수준에서의 일치는 1를 제공합니다. 요소 인덱스는 반환되지 않습니다.

    # DIM values(1)는 두 개의 요소를 생성합니다. 명령의 첫 번째 인수는 Array이고 두 번째 인수는 숫자 20입니다.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- DIM values(1)는 두 개의 요소를 생성합니다. 명령의 첫 번째 인수는 Array이고 두 번째 인수는 숫자 20입니다.
- 외부 수준에서의 일치는 1를 제공합니다. 요소 인덱스는 반환되지 않습니다.

### 숫자 텍스트와 숫자를 혼동하지 마세요.

```vb
# 숫자 텍스트와 숫자를 혼동하지 마세요.
#
# 인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.
#
# Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로
# 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 -
# Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지
# 않습니다.

SUB Main()
    # DIM values(0)는 하나의 요소를 생성합니다. 검색 문자열 "10"는 Integer 10와 모양이 다릅니다.
    # 결과 0; 이 명령은 문자열에서 암시적 val를 수행하지 않습니다.

    # DIM values(0)는 하나의 요소를 생성합니다. 검색 문자열 "10"는 Integer 10와 모양이 다릅니다.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**매개변수 및 실행 설명:**

- DIM values(0)는 하나의 요소를 생성합니다. 검색 문자열 "10"는 Integer 10와 모양이 다릅니다.
- 결과 0; 이 명령은 문자열에서 암시적 val를 수행하지 않습니다.

### 중첩 배열에 대한 참조 확인

```vb
# 중첩 배열에 대한 참조 확인
#
# 인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.
#
# Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로
# 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 -
# Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지
# 않습니다.

SUB Main()
    # outer[0]에는 동일한 배열 child가 포함되어 있습니다. 두 DIM는 모두 단일 인덱스 0를 정의합니다.
    # 결과 1. 동일한 숫자로 별도로 생성된 또 다른 배열은 0를 생성합니다.

    # outer[0]에는 동일한 배열 child가 포함되어 있습니다. 두 DIM는 모두 단일 인덱스 0를 정의합니다.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**매개변수 및 실행 설명:**

- outer[0]에는 동일한 배열 child가 포함되어 있습니다. 두 DIM는 모두 단일 인덱스 0를 정의합니다.
- 결과 1. 동일한 숫자로 별도로 생성된 또 다른 배열은 0를 생성합니다.

### 비트 세트 확인

```vb
# 비트 세트 확인
#
# 인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.
#
# Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로
# 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 -
# Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지
# 않습니다.

SUB Main()
    # 7에는 비트 1, 2, 4가 있습니다. 3 마스크에는 1 및 2 비트가 동시에 필요합니다.
    # 결과 1. 이는 두 개의 실제 숫자로 구성된 논리적 AND가 아닙니다.

    # 7에는 비트 1, 2, 4가 있습니다. 3 마스크에는 1 및 2 비트가 동시에 필요합니다.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**매개변수 및 실행 설명:**

- 7에는 비트 1, 2, 4가 있습니다. 3 마스크에는 1 및 2 비트가 동시에 필요합니다.
- 결과 1. 이는 두 개의 실제 숫자로 구성된 논리적 AND가 아닙니다.

### 문자열의 일부 찾기

```vb
# 문자열의 일부 찾기
#
# 인수 유형에 따라 마스크, 하위 문자열 또는 배열 요소의 모든 비트가 있는지 확인합니다.
#
# Integer Boolean: 1 - 조건이 충족되고, 0 - 충족되지 않습니다. Integer 쌍의 경우 (collection AND mask)=mask가 선택되므로
# 널 마스크는 항상 1를 제공합니다. 문자열의 경우 빈 부분 문자열이 일치합니다. 중첩된 Array 및 참조 Object는 참조 ID로 비교됩니다. 예외 -
# Structure: 동일한 필드가 있는 동일한 선언 유형의 값은 동일합니다. Array/Object 필드는 비교 규칙을 유지합니다. 검색은 중첩된 배열을 탐색하지
# 않습니다.

SUB Main()
    # 두 인수 모두 String이므로 정확한 하위 문자열이 검색됩니다.
    # 결과 1; 검색은 대소문자를 구분하며 위치를 반환하지 않습니다.

    # 두 인수 모두 String이므로 정확한 하위 문자열이 검색됩니다.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**매개변수 및 실행 설명:**

- 두 인수 모두 String이므로 정확한 하위 문자열이 검색됩니다.
- 결과 1; 검색은 대소문자를 구분하며 위치를 반환하지 않습니다.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
