# UO.WaitingForJournalText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.

## 정확한 구문

```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

## 매개변수

- `startTime` — 필수 레이블 Now(), Integer runtime 시작부터 밀리초입니다. startTime 이상의 라벨이 있는 라인이 검사됩니다. 0에는 레이블이 0인 항목이 포함되어 있습니다.
- `maxDelay` — 필수 최대 대기 시간(밀리초)입니다. 0 및 음수 값은 무한 대기가 아닌 즉시 1회 통과를 의미합니다.
- `text` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `equals` — 선택적 Integer: 0(기본값) - 하위 문자열; 0이 아닌 값 - 모든 텍스트는 하나의 대안과 일치해야 합니다.
- `ignoreCase` — 선택적 Integer: 0(기본값) - 대소문자를 구분합니다. 0이 아님 - 무시합니다.
- `skillNameOrObjectId` — 이름별 선택적 스킬, serial/hex-문자열 또는 확인 가능한 개체 별칭. 스킬의 이름이 먼저 인식되고, 그렇지 않으면 개체가 사용됩니다. 0/빈 문자열은 작업을 비활성화합니다. 해당 스킬/아이템은 검색 전 1회 발동됩니다.

## 반환값

Unit - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료 후 GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록이 삭제되었습니다. GetFoundedTextID는 선택이 성공한 경우에만 일치하는 대안을 표시합니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. WaitingForJournalText

추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.

등록된 양식:
```text
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer) -> Unit
UO.WaitingForJournalText(startTime:Integer, maxDelay:Integer, text:String, equals:Integer, ignoreCase:Integer, skillNameOrObjectId:Any) -> Unit
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text)
            => WaitingForJournalText(startTime, maxDelay, text, 0, 0, InjectionValue.Zero);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingForJournalText`.

#### 2. WaitingForJournalText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

테스트된 조각 C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals)
            => WaitingForJournalText(startTime, maxDelay, text, equals, 0, InjectionValue.Zero);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingForJournalText`.

#### 3. WaitingForJournalText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

테스트된 조각 C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase)
            => WaitingForJournalText(startTime, maxDelay, text, equals, ignoreCase, InjectionValue.Zero);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingForJournalText`.

#### 4. WaitingForJournalText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

테스트된 조각 C#:
```csharp
public void WaitingForJournalText(int startTime, int maxDelay, string text, int equals, int ignoreCase, InjectionValue skillNameOrObjectId)
        {
            int timeout = Math.Max(0, maxDelay);
            bool exactMatch = equals != 0;
            bool caseInsensitive = ignoreCase != 0;
            string pattern = text ?? string.Empty;
            DateTime deadline = timeSource.Now.AddMilliseconds(timeout);
            SelectJournalEntry(null);

            TriggerWaitAction(skillNameOrObjectId);

            do
            {
                int journalCount = Math.Max(0, bridge.JournalEntryCount());
                for (int index = 0; index < journalCount; index++)
                {
                    JournalEntrySnapshot entry = ReadJournalSnapshot(index);
                    int lineTime = entry == null ? -1 : JournalEntryTime(entry.Timestamp);
                    if (lineTime < 0 || lineTime < startTime)
                        continue;

                    string journalText = entry.Text;
                    int matchId = FindJournalPatternId(journalText, pattern, exactMatch, caseInsensitive);
                    if (matchId >= 0)
                    {
                        SelectJournalEntry(entry);
                        foundedTextId = matchId;
                        return;
                    }
                }
                if (timeSource.Now >= deadline)
                    break;
                bridge.Wait(Math.Min(25, Math.Max(1, timeout)));
            }
            while (true);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `WaitingForJournalText`.

#### 5. JournalEntryCount

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

테스트된 조각 C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `JournalEntryCount`.

#### 6. Wait

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

최대 25 ms까지 일시 중지하여 폴링합니다. 스크립트를 중지하면 스크립트가 중단됩니다. 빈 대안 목록에서는 텍스트를 찾을 수 없습니다. Boolean 결과의 경우 자체 매개변수와 제로 타임아웃의 의미가 있는 WaitJournalLine를 사용하십시오.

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

Unit - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료 후 GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록이 삭제되었습니다. GetFoundedTextID는 선택이 성공한 경우에만 일치하는 대안을 표시합니다.


## 예제

### 하나의 하위 문자열이 필요합니다.

```vb
# 하나의 하위 문자열이 필요합니다.
#
# 추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.
#
# Unit - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료 후
# GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록 없음
# 삭제되었습니다. GetFoundedTextID는 선택이 성공한 경우에만 일치하는 대안을 표시합니다.

SUB Main()
    # startTime — 기다리기 전에 표시합니다. maxDelay=2000 ms; 대소문자를 구분하는 하위 문자열 비교.
    # 이 명령은 TRUE/FALSE를 반환하지 않습니다. 선택한 항목이 확인됩니다.

    VAR started = Now()
    UO.WaitingForJournalText(started, 2000, 'notice')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- startTime — 기다리기 전에 표시합니다. maxDelay=2000 ms; 대소문자를 구분하는 하위 문자열 비교.
- 이 명령은 TRUE/FALSE를 반환하지 않습니다. 선택한 항목이 확인됩니다.

### 대소문자 없이 정확히 일치

```vb
# 대소문자 없이 정확히 일치
#
# 추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.
#
# Unit - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료 후
# GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록 없음
# 삭제되었습니다. GetFoundedTextID는 선택이 성공한 경우에만 일치하는 대안을 표시합니다.

SUB Main()
    # startTime=0; maxDelay=0 - 1회 통과. equals=1 - 모든 텍스트, ignoreCase=1 - 대소문자 없음.
    # 대체 번호 0 또는 1가 표시됩니다. 추가 단어가 포함된 긴 줄은 작동하지 않습니다.

    UO.WaitingForJournalText(0, 0, 'success|failed', 1, 1)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- startTime=0; maxDelay=0 - 1회 통과. equals=1 - 모든 텍스트, ignoreCase=1 - 대소문자 없음.
- 대체 번호 0 또는 1가 표시됩니다. 추가 단어가 포함된 긴 줄은 작동하지 않습니다.

### 스킬을 실행하고 결과를 기대하세요

```vb
# 스킬을 실행하고 결과를 기대하세요
#
# 추가 비교 모드와 선택적 스킬/아이템 실행이 포함된 텍스트가 필요합니다.
#
# Unit - 반환 값이 없습니다. 호출을 변수에 할당하지 않습니다. 완료 후
# GetFoundedTextIndex >= 0는 선택한 항목을 계속 사용할 수 있음을 의미합니다. -1 - 찾을 수 없음/기록 없음
# 삭제되었습니다. GetFoundedTextID는 선택이 성공한 경우에만 일치하는 대안을 표시합니다.

SUB Main()
    # 여섯 번째 인수 Hiding는 스킬을 한 번 실행합니다. equals=0 - 하위 문자열, ignoreCase=1 - 제외
    # 등록하십시오.
    # hidden/failed라는 단어는 예시이므로 서버의 텍스트로 바꾸세요. 스킬 대신 지정할 수 있습니다.
    # serial 또는 lastobject 아이템을 사용합니다.

    VAR started = Now()
    UO.WaitingForJournalText(started, 3000, 'hidden|failed', 0, 1, 'Hiding')
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 여섯 번째 인수 Hiding는 스킬을 한 번 실행합니다. equals=0 - 하위 문자열, ignoreCase=1 - 대소문자 없음.
- hidden/failed라는 단어는 예시이므로 서버의 텍스트로 바꾸세요. 스킬 대신 serial 또는 lastobject를 지정하여 아이템을 사용할 수 있습니다.

---

[ru](API-UO-WaitingForJournalText) · [en](API-UO-WaitingForJournalText-en) · [uk](API-UO-WaitingForJournalText-uk) · [de](API-UO-WaitingForJournalText-de) · [fr](API-UO-WaitingForJournalText-fr) · [it](API-UO-WaitingForJournalText-it) · [es](API-UO-WaitingForJournalText-es) · [zh-tw](API-UO-WaitingForJournalText-zh-tw) · [ja](API-UO-WaitingForJournalText-ja) · [ko](API-UO-WaitingForJournalText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
