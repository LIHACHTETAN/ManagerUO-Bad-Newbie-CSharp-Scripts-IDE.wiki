# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

비어 있지 않은 텍스트 필드를 셉니다. 좌표 개수를 확인하거나 목록 반복문의 범위를 정할 수 있습니다.

## 정확한 구문

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## 매개변수

- `value` — 입력 문자열입니다. 전달한 텍스트만 해석하며 일지, 파일, 장비나 월드를 직접 읽지 않습니다.
- `delimiter` — 선택적 구분자입니다. 생략, "" 또는 공백 하나 " "는 탭과 줄바꿈을 포함한 모든 Unicode 공백을 뜻합니다. 다른 구분자는 완전히 일치하는 연속 문자열입니다. "::"는 연속된 콜론 두 개이며 개별 콜론이 아닙니다. 빈 부분은 제거하지만 비어 있지 않은 부분의 앞뒤 공백은 자르지 않습니다.

## 반환값

Integer: 비어 있지 않은 부분의 수입니다. 빈 입력이나 구분자뿐인 입력은 0입니다. Boolean이 아닌 개수이므로 2도 유효합니다. count > 0 또는 필요한 정확한 수로 비교하세요.

## 동작

- 패킷이나 게임 동작 없이 로컬에서 처리합니다. GetWord/UO.GetWord 및 GetWordCount/UO.GetWordCount는 각각 같은 구현을 사용합니다. 호출마다 전체 텍스트를 다시 나눕니다. 반복 전 개수를 저장하고 큰 텍스트를 반복 처리할 때는 분석한 필드를 배열로 보관하세요. CSV 파서가 아니므로 따옴표가 구분자를 보호하지 않으며 빈 열은 사라집니다.
- [GetWord](API-GetWord-ko) · [GetWordCount](API-GetWordCount-ko) · [IsNumeric](API-IsNumeric-ko)

### 내부 함수: 호출부터 결과까지

패킷이나 게임 동작 없이 로컬에서 처리합니다. GetWord/UO.GetWord 및 GetWordCount/UO.GetWordCount는 각각 같은 구현을 사용합니다. 호출마다 전체 텍스트를 다시 나눕니다. 반복 전 개수를 저장하고 큰 텍스트를 반복 처리할 때는 분석한 필드를 배열로 보관하세요. CSV 파서가 아니므로 따옴표가 구분자를 보호하지 않으며 빈 열은 사라집니다.

#### 1. SplitWords

입력 문자열입니다. 전달한 텍스트만 해석하며 일지, 파일, 장비나 월드를 직접 읽지 않습니다. 선택적 구분자입니다. 생략, "" 또는 공백 하나 " "는 탭과 줄바꿈을 포함한 모든 Unicode 공백을 뜻합니다. 다른 구분자는 완전히 일치하는 연속 문자열입니다. "::"는 연속된 콜론 두 개이며 개별 콜론이 아닙니다. 빈 부분은 제거하지만 비어 있지 않은 부분의 앞뒤 공백은 자르지 않습니다.

String[]

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `SplitWords`.

#### 2. GetWordCount

선택적 구분자입니다. 생략, "" 또는 공백 하나 " "는 탭과 줄바꿈을 포함한 모든 Unicode 공백을 뜻합니다. 다른 구분자는 완전히 일치하는 연속 문자열입니다. "::"는 연속된 콜론 두 개이며 개별 콜론이 아닙니다. 빈 부분은 제거하지만 비어 있지 않은 부분의 앞뒤 공백은 자르지 않습니다.

Integer: 비어 있지 않은 부분의 수입니다. 빈 입력이나 구분자뿐인 입력은 0입니다. Boolean이 아닌 개수이므로 2도 유효합니다. count > 0 또는 필요한 정확한 수로 비교하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `GetWordCount`.




## 예제

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# 비어 있지 않은 텍스트 필드를 셉니다. 좌표 개수를 확인하거나 목록 반복문의 범위를 정할 수 있습니다.
#
# Integer: 비어 있지 않은 부분의 수입니다. 빈 입력이나 구분자뿐인 입력은 0입니다. Boolean이 아닌 개수이므로 2도 유효합니다. count > 0 또는
# 필요한 정확한 수로 비교하세요.

SUB Main()
    # HasPoint는 "1445 1690 0"에 숫자인 단어 세 개를 요구하며 맞으면 1, 아니면 0을 반환합니다. 형식만 확인하며 지도, 좌표 범위, 통행 가능성은
    # 검사하지 않습니다. GetWordCount는 3을 반환하고 Boolean은 보조 함수가 만듭니다.
    # HasPoint는 IsNumeric이 허용할 수 있는 NaN과 무한대도 거부합니다. 유한 소수는 허용하므로 이동 전에 정수 게임 좌표를 별도로 검사하세요.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**매개변수 및 실행 설명:**

- HasPoint는 "1445 1690 0"에 숫자인 단어 세 개를 요구하며 맞으면 1, 아니면 0을 반환합니다. 형식만 확인하며 지도, 좌표 범위, 통행 가능성은 검사하지 않습니다. GetWordCount는 3을 반환하고 Boolean은 보조 함수가 만듭니다.
- HasPoint는 IsNumeric이 허용할 수 있는 NaN과 무한대도 거부합니다. 유한 소수는 허용하므로 이동 전에 정수 게임 좌표를 별도로 검사하세요.

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# 비어 있지 않은 텍스트 필드를 셉니다. 좌표 개수를 확인하거나 목록 반복문의 범위를 정할 수 있습니다.
#
# Integer: 비어 있지 않은 부분의 수입니다. 빈 입력이나 구분자뿐인 입력은 0입니다. Boolean이 아닌 개수이므로 2도 유효합니다. count > 0 또는
# 필요한 정확한 수로 비교하세요.

SUB Main()
    # JoinPriorities는 "mage||tank|archer|"의 비어 있지 않은 세 항목을 한 번 세고 0..2를 순회해 "mage > tank > archer"를
    # 반환합니다. 처음, 끝, 반복된 |는 추가 우선순위를 만들지 않습니다.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**매개변수 및 실행 설명:**

- JoinPriorities는 "mage||tank|archer|"의 비어 있지 않은 세 항목을 한 번 세고 0..2를 순회해 "mage > tank > archer"를 반환합니다. 처음, 끝, 반복된 |는 추가 우선순위를 만들지 않습니다.

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# 비어 있지 않은 텍스트 필드를 셉니다. 좌표 개수를 확인하거나 목록 반복문의 범위를 정할 수 있습니다.
#
# Integer: 비어 있지 않은 부분의 수입니다. 빈 입력이나 구분자뿐인 입력은 0입니다. Boolean이 아닌 개수이므로 2도 유효합니다. count > 0 또는
# 필요한 정확한 수로 비교하세요.

SUB Main()
    # CountPlaces는 "Britain::Bank:west::"를 받습니다. ::가 두 필드를 만들고 끝의 빈 부분은 지워져 결과는 2입니다. Bank:west 안의
    # 단일 :는 구분하지 않습니다. 직접 만든 설정 형식이며 내장 도시 목록이 아닙니다.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**매개변수 및 실행 설명:**

- CountPlaces는 "Britain::Bank:west::"를 받습니다. ::가 두 필드를 만들고 끝의 빈 부분은 지워져 결과는 2입니다. Bank:west 안의 단일 :는 구분하지 않습니다. 직접 만든 설정 형식이며 내장 도시 목록이 아닙니다.

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
