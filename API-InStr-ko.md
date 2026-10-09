# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

텍스트가 처음 나타나는 위치를 찾습니다. 설정 이름과 값의 구분자 또는 이미 읽은 메시지의 단어를 찾을 때 사용합니다.

## 정확한 구문

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## 매개변수

- `value` — 설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다.
- `search` — 검색할 부분 문자열로 ""도 가능합니다. 대소문자를 무시하려면 먼저 두 문자열에 LCase를 적용할 수 있습니다. 함수의 별도 모드가 아닙니다.
- `start` — InStr(start,value,search)의 선택적 첫 인자로 1부터 시작하고 해당 위치를 포함합니다. 생략하거나 start <= 1이면 처음부터입니다. start > Len(value)+1이면 0입니다.

## 반환값

Integer: 1부터 시작하는 첫 일치 위치이며 없으면 0입니다. 빈 검색은 선택한 위치에 일치하고 Len(value)+1도 포함합니다. Boolean이 아닌 위치이므로 5는 True(1)와 다릅니다. result > 0을 확인하세요.

## 동작

- 로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.
- [InStr](API-InStr-ko) · [InStrRev](API-InStrRev-ko) · [mid](API-mid-ko)

### 내부 함수: 호출부터 결과까지

로컬 텍스트 처리로 패킷이나 게임 동작이 없고 입력도 바꾸지 않습니다. 위치와 길이는 UTF-16 단위입니다. emoji는 두 단위일 수 있으며 UTF-8 바이트나 보이는 문자 수와 다릅니다. 대소문자를 구분하는 정확한 검색이며 추가 비교 모드나 정규식 인자는 없습니다.

#### 1. BasicInStr

설정 또는 이미 읽은 일지 줄 등의 입력 문자열입니다. 함수 자체는 일지를 읽지 않습니다. 검색할 부분 문자열로 ""도 가능합니다. 대소문자를 무시하려면 먼저 두 문자열에 LCase를 적용할 수 있습니다. 함수의 별도 모드가 아닙니다. InStr(start,value,search)의 선택적 첫 인자로 1부터 시작하고 해당 위치를 포함합니다. 생략하거나 start <= 1이면 처음부터입니다. start > Len(value)+1이면 0입니다.

Integer: 1부터 시작하는 첫 일치 위치이며 없으면 0입니다. 빈 검색은 선택한 위치에 일치하고 Len(value)+1도 포함합니다. Boolean이 아닌 위치이므로 5는 True(1)와 다릅니다. result > 0을 확인하세요.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 함수 `BasicInStr`.




## 예제

### InStr — 1

```vb
# InStr — 1
#
# 텍스트가 처음 나타나는 위치를 찾습니다. 설정 이름과 값의 구분자 또는 이미 읽은 메시지의 단어를 찾을 때 사용합니다.
#
# Integer: 1부터 시작하는 첫 일치 위치이며 없으면 0입니다. 빈 검색은 선택한 위치에 일치하고 Len(value)+1도 포함합니다. Boolean이 아닌
# 위치이므로 5는 True(1)와 다릅니다. result > 0을 확인하세요.

SUB Main()
    # ReadSetting은 "loot=gold"를 받습니다. InStr가 =를 5에서 찾고 p < 2는 = 없음이나 빈 이름을 거부합니다. Mid(text,p+1)은 위치
    # 6부터 gold를 반환합니다. 빈 값은 허용하며 설정을 저장하지 않습니다.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**매개변수 및 실행 설명:**

- ReadSetting은 "loot=gold"를 받습니다. InStr가 =를 5에서 찾고 p < 2는 = 없음이나 빈 이름을 거부합니다. Mid(text,p+1)은 위치 6부터 gold를 반환합니다. 빈 값은 허용하며 설정을 저장하지 않습니다.

### InStr — 2

```vb
# InStr — 2
#
# 텍스트가 처음 나타나는 위치를 찾습니다. 설정 이름과 값의 구분자 또는 이미 읽은 메시지의 단어를 찾을 때 사용합니다.
#
# Integer: 1부터 시작하는 첫 일치 위치이며 없으면 0입니다. 빈 검색은 선택한 위치에 일치하고 Len(value)+1도 포함합니다. Boolean이 아닌
# 위치이므로 5는 True(1)와 다릅니다. result > 0을 확인하세요.

SUB Main()
    # CountMatches는 text="aaaa", needle="aa"를 받아 겹치지 않는 일치 두 개를 반환합니다. 다음 시작은 p + Len(needle)입니다. 빈
    # needle은 멈추지 않는 반복을 막기 위해 0이며 일치가 없어도 0입니다.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**매개변수 및 실행 설명:**

- CountMatches는 text="aaaa", needle="aa"를 받아 겹치지 않는 일치 두 개를 반환합니다. 다음 시작은 p + Len(needle)입니다. 빈 needle은 멈추지 않는 반복을 막기 위해 0이며 일치가 없어도 0입니다.

### InStr — 3

```vb
# InStr — 3
#
# 텍스트가 처음 나타나는 위치를 찾습니다. 설정 이름과 값의 구분자 또는 이미 읽은 메시지의 단어를 찾을 때 사용합니다.
#
# Integer: 1부터 시작하는 첫 일치 위치이며 없으면 0입니다. 빈 검색은 선택한 위치에 일치하고 Len(value)+1도 포함합니다. Boolean이 아닌
# 위치이므로 5는 True(1)와 다릅니다. result > 0을 확인하세요.

SUB Main()
    # MentionsBackpack은 이미 읽은 "You put logs in your backpack."를 받습니다. LCase 후 backpack 위치 > 0이면 보조
    # 함수가 1을 반환합니다. 이동 성공 증거가 아니며 같은 단어를 포함한 부정 메시지도 일치합니다. 다른 언어는 검색어를 바꾸세요.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**매개변수 및 실행 설명:**

- MentionsBackpack은 이미 읽은 "You put logs in your backpack."를 받습니다. LCase 후 backpack 위치 > 0이면 보조 함수가 1을 반환합니다. 이동 성공 증거가 아니며 같은 단어를 포함한 부정 메시지도 일치합니다. 다른 언어는 검색어를 바꾸세요.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
