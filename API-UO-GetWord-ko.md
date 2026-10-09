# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

텍스트에서 단어나 필드를 가져옵니다. 좌표, 우선순위 목록, 저장한 스크립트 설정을 해석할 때 사용합니다.

## 정확한 구문

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## 매개변수

- `value` — 입력 문자열입니다. 전달한 텍스트만 해석하며 일지, 파일, 장비나 월드를 직접 읽지 않습니다.
- `wordIndex` — 0부터 시작하는 정수 단어 인덱스입니다. 0은 첫째, 1은 둘째입니다. 음수 또는 단어 수 이상의 인덱스는 빈 문자열을 반환합니다.
- `delimiter` — 선택적 구분자입니다. 생략, "" 또는 공백 하나 " "는 탭과 줄바꿈을 포함한 모든 Unicode 공백을 뜻합니다. 다른 구분자는 완전히 일치하는 연속 문자열입니다. "::"는 연속된 콜론 두 개이며 개별 콜론이 아닙니다. 빈 부분은 제거하지만 비어 있지 않은 부분의 앞뒤 공백은 자르지 않습니다.

## 반환값

String: 선택한 비어 있지 않은 부분이며 인덱스가 없으면 ""입니다. ID, type이나 숫자가 아닌 텍스트입니다. 숫자가 필요하면 IsNumeric 검사 후 별도로 변환하세요.

## 동작

- 패킷이나 게임 동작 없이 로컬에서 처리합니다. GetWord/UO.GetWord 및 GetWordCount/UO.GetWordCount는 각각 같은 구현을 사용합니다. 호출마다 전체 텍스트를 다시 나눕니다. 반복 전 개수를 저장하고 큰 텍스트를 반복 처리할 때는 분석한 필드를 배열로 보관하세요. CSV 파서가 아니므로 따옴표가 구분자를 보호하지 않으며 빈 열은 사라집니다.
- [GetWord](API-GetWord-ko) · [GetWordCount](API-GetWordCount-ko) · [IsNumeric](API-IsNumeric-ko)

### 내부 함수: 호출부터 결과까지

패킷이나 게임 동작 없이 로컬에서 처리합니다. GetWord/UO.GetWord 및 GetWordCount/UO.GetWordCount는 각각 같은 구현을 사용합니다. 호출마다 전체 텍스트를 다시 나눕니다. 반복 전 개수를 저장하고 큰 텍스트를 반복 처리할 때는 분석한 필드를 배열로 보관하세요. CSV 파서가 아니므로 따옴표가 구분자를 보호하지 않으며 빈 열은 사라집니다.

#### 1. SplitWords

입력 문자열입니다. 전달한 텍스트만 해석하며 일지, 파일, 장비나 월드를 직접 읽지 않습니다. 선택적 구분자입니다. 생략, "" 또는 공백 하나 " "는 탭과 줄바꿈을 포함한 모든 Unicode 공백을 뜻합니다. 다른 구분자는 완전히 일치하는 연속 문자열입니다. "::"는 연속된 콜론 두 개이며 개별 콜론이 아닙니다. 빈 부분은 제거하지만 비어 있지 않은 부분의 앞뒤 공백은 자르지 않습니다.

String[]

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `SplitWords`.

#### 2. GetWord

0부터 시작하는 정수 단어 인덱스입니다. 0은 첫째, 1은 둘째입니다. 음수 또는 단어 수 이상의 인덱스는 빈 문자열을 반환합니다.

String: 선택한 비어 있지 않은 부분이며 인덱스가 없으면 ""입니다. ID, type이나 숫자가 아닌 텍스트입니다. 숫자가 필요하면 IsNumeric 검사 후 별도로 변환하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `GetWord`.




## 예제

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# 텍스트에서 단어나 필드를 가져옵니다. 좌표, 우선순위 목록, 저장한 스크립트 설정을 해석할 때 사용합니다.
#
# String: 선택한 비어 있지 않은 부분이며 인덱스가 없으면 ""입니다. ID, type이나 숫자가 아닌 텍스트입니다. 숫자가 필요하면 IsNumeric 검사 후
# 별도로 변환하세요.

SUB Main()
    # ReadX는 "move   1445 1690"에서 세 단어와 move를 확인합니다. 인덱스 1이 X를 선택하며 IsNumeric 확인 후 CInt가 1445를
    # 반환합니다. 설정을 읽을 뿐 캐릭터는 움직이지 않습니다. 잘못된 형식은 -1입니다.
    # ReadX는 CInt 전에 X가 0..65535의 정수인지도 확인하며 NaN, 무한대, 소수 X를 거부합니다. 여기서는 Y를 검사하지 않습니다.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**매개변수 및 실행 설명:**

- ReadX는 "move   1445 1690"에서 세 단어와 move를 확인합니다. 인덱스 1이 X를 선택하며 IsNumeric 확인 후 CInt가 1445를 반환합니다. 설정을 읽을 뿐 캐릭터는 움직이지 않습니다. 잘못된 형식은 -1입니다.
- ReadX는 CInt 전에 X가 0..65535의 정수인지도 확인하며 NaN, 무한대, 소수 X를 거부합니다. 여기서는 Y를 검사하지 않습니다.

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# 텍스트에서 단어나 필드를 가져옵니다. 좌표, 우선순위 목록, 저장한 스크립트 설정을 해석할 때 사용합니다.
#
# String: 선택한 비어 있지 않은 부분이며 인덱스가 없으면 ""입니다. ID, type이나 숫자가 아닌 텍스트입니다. 숫자가 필요하면 IsNumeric 검사 후
# 별도로 변환하세요.

SUB Main()
    # PriorityAt는 "mage||tank|archer|"와 index=1을 받습니다. |가 빈 항목을 제거하므로 tank를 반환합니다. 이름은 자유지만
    # ClassMask를 등록하거나 옷을 검사하지 않습니다. 개수 확인과 선택에 같은 구분 규칙을 사용하세요.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**매개변수 및 실행 설명:**

- PriorityAt는 "mage||tank|archer|"와 index=1을 받습니다. |가 빈 항목을 제거하므로 tank를 반환합니다. 이름은 자유지만 ClassMask를 등록하거나 옷을 검사하지 않습니다. 개수 확인과 선택에 같은 구분 규칙을 사용하세요.

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# 텍스트에서 단어나 필드를 가져옵니다. 좌표, 우선순위 목록, 저장한 스크립트 설정을 해석할 때 사용합니다.
#
# String: 선택한 비어 있지 않은 부분이며 인덱스가 없으면 ""입니다. ID, type이나 숫자가 아닌 텍스트입니다. 숫자가 필요하면 IsNumeric 검사 후
# 별도로 변환하세요.

SUB Main()
    # ReadPlace는 "Britain::Bank:west"를 ::로 나눕니다. 인덱스 1은 Bank:west를 반환하며 단일 콜론은 남습니다. 비어 있지 않은 부분이
    # 정확히 둘이 아니면 ""를 반환합니다. 부분의 앞뒤 공백은 남습니다.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**매개변수 및 실행 설명:**

- ReadPlace는 "Britain::Bank:west"를 ::로 나눕니다. 인덱스 1은 Bank:west를 반환하며 단일 콜론은 남습니다. 비어 있지 않은 부분이 정확히 둘이 아니면 ""를 반환합니다. 부분의 앞뒤 공백은 남습니다.

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
