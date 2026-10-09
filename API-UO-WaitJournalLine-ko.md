# UO.WaitJournalLine

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 로그에서 적절한 메시지를 기다립니다.

## 정확한 구문

```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

## 매개변수

- `StartTime` — 필수 시작 레이블: Integer Now()(밀리초), 0는 실행 시작입니다. LineTime(현대 날짜 20000...100000 일)의 Decimal OLE date도 허용됩니다. 정수 20000...100000는 항상 날짜가 아니라 밀리초입니다. 참가 연령을 알려주지 마세요.
- `Str` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요. 대소문자를 구분하지 않는 검색.
- `MaxWaitTimeMS` — 필수 Integer 시간 초과(밀리초). 양수 값은 대기를 제한하고, 0는 제한 없는 대기를 의미합니다. 음수 값은 0로 제한됩니다. 스크립트를 중지하면 대기가 중단됩니다.

## 반환값

Boolean - 텍스트가 발견되면 TRUE이고, 일치 항목이 없는 긍정적인 시간 초과가 있는 경우 FALSE입니다. 이것은 지수나 양이 아닙니다. 부울 값은 스크립트에 1/0로 나타날 수도 있습니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 호출 시 초기 경계는 고정되며 폴링은 대략 25 ms마다 발생합니다. 기대 자체가 스킬이나 아이템을 발동시키지는 않습니다. 대기 후 LineCount는 마지막 검색을 의미합니다.
- 시스템 문자열만 필터링하려면 WaitJournalLineSystem를 사용하세요.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

로컬 로그에서 적절한 메시지를 기다립니다.

등록된 양식:
```text
UO.WaitJournalLine(StartTime:Any, Str:Any, MaxWaitTimeMS:Any) -> Any
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
case "waitjournalline": return WaitJournalLine(arguments, false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. WaitJournalLine

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

호출 시 초기 경계는 고정되며 폴링은 대략 25 ms마다 발생합니다. 기대 자체가 스킬이나 아이템을 발동시키지는 않습니다. 대기 후 LineCount는 마지막 검색을 의미합니다.

테스트된 조각 C#:
```csharp
private InjectionValue WaitJournalLine(InjectionValue[] arguments, bool systemOnly)
        {
            string pattern = arguments.Length > 1 ? arguments[1].ToString() : string.Empty;
            int timeout = arguments.Length > 2 ? Math.Max(0, NumberConversions.ToInt(arguments[2])) : 0;
            int startAge = GetJournalStartAge(arguments.Length > 0 ? arguments[0] : InjectionValue.Zero);
            DateTime startedAt = timeSource.Now;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);

            do
            {
                int currentStartAge = (int)Math.Min(int.MaxValue,
                    startAge + Math.Max(0d, (timeSource.Now - startedAt).TotalMilliseconds));
                int result = systemOnly
                    ? bridge.InJournalSystemBetweenTimes(pattern, currentStartAge, 0, -1)
                    : bridge.InJournalBetweenTimes(pattern, currentStartAge, 0, -1);
                SelectJournalSearchResult(result, pattern, ignoreCase: true);
                if (result > 0)
                {
                    return InjectionValue.True;
                }
                if (timeout > 0 && timeSource.Now >= deadline)
                {
                    return InjectionValue.False;
                }
                bridge.Wait(25);
            }
            while (true);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitJournalLine`.

#### 3. InJournalSystemBetweenTimes

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

시스템 문자열만 필터링하려면 WaitJournalLineSystem를 사용하세요.

테스트된 조각 C#:
```csharp
public int InJournalSystemBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, true, true);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `InJournalSystemBetweenTimes`.

#### 4. InJournalBetweenTimes

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉터리: 

테스트된 조각 C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
        {
            DateTime now = DateTime.Now;
            DateTime start = now.AddMilliseconds(-Math.Max(startTime, endTime));
            DateTime end = now.AddMilliseconds(-Math.Min(startTime, endTime));
            return FindJournal(pattern, start, end, limit, false, true);
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `InJournalBetweenTimes`.

#### 5. Wait

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉터리: 

테스트된 조각 C#:
```csharp
public void Wait(int ms)
        {
            if (ms <= 0)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                return;
            }

            if (_cancellationToken.WaitHandle.WaitOne(ms))
            {
                _cancellationToken.ThrowIfCancellationRequested();
            }
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Wait`.

Boolean - 텍스트가 발견되면 TRUE이고, 일치 항목이 없는 긍정적인 시간 초과가 있는 경우 FALSE입니다. 이것은 지수나 양이 아닙니다. 부울 값은 스크립트에 1/0로 나타날 수도 있습니다.


## 예제

### 저장된 태그 후 대기 중

```vb
# 저장된 태그 후 대기 중
#
# 로컬 로그에서 적절한 메시지를 기다립니다.
#
# Boolean - 텍스트가 발견되면 TRUE이고, 일치 항목이 없는 긍정적인 시간 초과가 있는 경우 FALSE입니다. 이것은 아니다
# 수량은 아니고 지수입니다. 부울 값은 스크립트에 1/0로 나타날 수도 있습니다.

SUB Main()
    # started — 기다리기 전의 경계. 3000 - 최대 대기 시간(밀리초)입니다. 템플릿에는 두 가지가 포함되어 있습니다.
    # 결과.
    # FALSE - 이 기간 동안 텍스트를 찾을 수 없습니다. 서버가 다른 표현을 사용했을 수도 있습니다.

    VAR started = Now()
    VAR found = UO.WaitJournalLine(started, 'success|failed', 3000)
    IF found THEN
        UO.Print(UO.GetFoundedText())
    ELSE
        UO.Print('Timeout')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- started — 기다리기 전의 경계. 3000 - 최대 대기 시간(밀리초)입니다. 패턴에는 두 가지 결과가 포함됩니다.
- FALSE - 이 기간 동안 텍스트를 찾을 수 없습니다. 서버가 다른 표현을 사용했을 수도 있습니다.

### 실행 시작부터 간단한 점검

```vb
# 실행 시작부터 간단한 점검
#
# 로컬 로그에서 적절한 메시지를 기다립니다.
#
# Boolean - 텍스트가 발견되면 TRUE이고, 일치 항목이 없는 긍정적인 시간 초과가 있는 경우 FALSE입니다. 이것은 아니다
# 수량은 아니고 지수입니다. 부울 값은 스크립트에 1/0로 나타날 수도 있습니다.

SUB Main()
    # 0는 타임아웃이 아닌 runtime의 시작입니다. 100 - 시간 초과.
    # 찾은 줄은 통화 전에 이미 로그에 있을 수 있습니다.

    IF UO.WaitJournalLine(0, 'notice', 100) THEN
        VAR author = UO.LineName()
        UO.Print(author)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0는 타임아웃이 아닌 runtime의 시작입니다. 100 - 시간 초과.
- 찾은 줄은 통화 전에 이미 로그에 있을 수 있습니다.

### 선택한 행의 달력 경계

```vb
# 선택한 행의 달력 경계
#
# 로컬 로그에서 적절한 메시지를 기다립니다.
#
# Boolean - 텍스트가 발견되면 TRUE이고, 일치 항목이 없는 긍정적인 시간 초과가 있는 경우 FALSE입니다. 이것은 아니다
# 수량은 아니고 지수입니다. 부울 값은 스크립트에 1/0로 나타날 수도 있습니다.

SUB Main()
    # stamp는 CInt/STR 없이 Decimal LineTime를 저장합니다. 이는 Now()가 아닌 달력 날짜입니다. 1500 —
    # 밀리초 동안 기다려야 합니다.
    # 테두리가 켜져 있습니다. 선택한 문자열 자체에 response가 포함되어 있으면 적합할 수 있습니다.

    VAR text = UO.Journal(0)
    IF UO.LineIndex() >= 0 THEN
        VAR stamp = UO.LineTime()
        VAR found = UO.WaitJournalLine(stamp, 'response', 1500)
        UO.Print(STR(found))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- stamp는 CInt/STR 없이 Decimal LineTime를 저장합니다. 이는 Now()가 아닌 달력 날짜입니다. 1500 - 대기 시간은 밀리초입니다.
- 테두리가 켜져 있습니다. 선택한 문자열 자체에 response가 포함되어 있으면 적합할 수 있습니다.

---

[ru](API-UO-WaitJournalLine) · [en](API-UO-WaitJournalLine-en) · [uk](API-UO-WaitJournalLine-uk) · [de](API-UO-WaitJournalLine-de) · [fr](API-UO-WaitJournalLine-fr) · [it](API-UO-WaitJournalLine-it) · [es](API-UO-WaitJournalLine-es) · [zh-tw](API-UO-WaitJournalLine-zh-tw) · [ja](API-UO-WaitJournalLine-ja) · [ko](API-UO-WaitJournalLine-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
