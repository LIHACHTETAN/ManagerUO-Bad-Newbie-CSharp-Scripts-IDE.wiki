# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.

## 정확한 구문

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## 매개변수

- `pattern` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `startTime` — 필수 레이블 Now(): runtime 시작부터 Integer 밀리초입니다. 0 - 실행 시작. 이는 레코드의 나이 또는 소수 날짜 LineTime가 아닙니다.
- `endTime` — 선택적 끝 레이블 Now(). 생략되거나 양수가 아닌 경우 현재 시간이 사용됩니다. 양의 경계는 역순으로 전달될 수 있습니다. 미래 경계는 현재 시간으로 제한됩니다.
- `limit` — 선택적 네 번째 인수: -1 - 제한이 없으며 대소문자를 구분하지 않습니다. 양수 — 간격의 최대 줄, 대소문자를 구분합니다. 0 및 -1를 제외한 음수 값 - 행을 확인하지 않습니다.
- `maxLinesOrIgnoreCase` — 호환 등록에서 limit의 네 번째 인수에 대한 또 다른 이름은 다음과 같습니다. -1는 제한과 대소문자 구분을 비활성화하고, 그렇지 않으면 음수가 아닌 행 제한을 비활성화합니다.

## 반환값

Integer - 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1를 더한 것입니다(1는 최신 항목이고 2는 이전 항목입니다). 이것은 일치 횟수나 serial가 아닙니다. result > 0를 확인하세요. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이 BASIC API는 인덱스와 1를 사용합니다. 0은 일치하지 않음을 의미합니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 2개 또는 3개의 인수가 있는 양식은 대소문자를 구분합니다. 테두리가 포함되어 있습니다. 간격을 계산해도 스크립트는 일시 중지되지 않습니다.
- 여기에서는 전체 레이블을 Now()에 전달합니다. LineTime는 다른 장치를 반환합니다. 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. InJournalBetweenTimes

두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.

등록된 양식:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

2개 또는 3개의 인수가 있는 양식은 대소문자를 구분합니다. 테두리가 포함되어 있습니다. 간격을 계산해도 스크립트는 일시 중지되지 않습니다.

테스트된 조각 C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

여기에서는 전체 레이블을 Now()에 전달합니다. LineTime는 다른 단위를 반환합니다. 기본 디렉터리: 

테스트된 조각 C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

여기에서는 전체 레이블을 Now()에 전달합니다. LineTime는 다른 단위를 반환합니다. 기본 디렉터리: 

테스트된 조각 C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

Integer - 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1를 더한 것입니다(1는 최신 항목이고 2는 이전 항목입니다). 이것은 일치 횟수나 serial가 아닙니다. result > 0를 확인하세요. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이 BASIC API는 인덱스와 1를 사용합니다. 0은 일치하지 않음을 의미합니다.


## 예제

### 조치 후 메시지 확인

```vb
# 조치 후 메시지 확인
#
# 두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # started는 UseSkill까지 저장됩니다. endTime 생략 - 현재 시간까지; hidden - 예
    # 서버 텍스트.
    # 사례가 고려됩니다. 메시지는 현재 상태를 증명하지 않습니다. UO.Hidden()는 상태를 읽습니다.
    # 성격.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- started는 UseSkill까지 저장됩니다. endTime 생략 - 현재 시간까지; hidden는 서버 텍스트의 예입니다.
- 사례가 고려됩니다. 메시지는 현재 상태를 증명하지 않습니다. UO.Hidden()는 캐릭터의 상태를 읽습니다.

### 시작부터 고정 간격

```vb
# 시작부터 고정 간격
#
# 두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # startTime=0 — 실행 시작; ended는 저장된 끝 레이블(밀리초)입니다.
    # ended 이후의 새 메시지는 포함되지 않습니다. runtime 출시 전의 이전 항목도 나와 있습니다.
    # 간격.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**매개변수 및 실행 설명:**

- startTime=0 — 실행 시작; ended는 저장된 끝 레이블(밀리초)입니다.
- ended 이후의 새 메시지는 포함되지 않습니다. runtime 출시 이전의 오래된 기록도 간격을 벗어났습니다.

### 간격 및 대소문자를 구분하지 않는 대안

```vb
# 간격 및 대소문자를 구분하지 않는 대안
#
# 두 실행 타임스탬프 사이의 문자열을 검색하고 일치하는 최신 항목을 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # 마지막 -1는 행 제한을 제거하고 대소문자를 비활성화합니다. 세 번째 인수는 끝 레이블입니다.
    # 지연이 아닙니다.
    # 결과 ID: success의 경우 0, failed의 경우 1. found > 0 확인이 필요합니다.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 마지막 -1는 행 제한을 제거하고 대소문자를 비활성화합니다. 세 번째 인수는 지연이 아닌 종료 레이블입니다.
- 결과 ID: success의 경우 0, failed의 경우 1. found > 0 확인이 필요합니다.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
