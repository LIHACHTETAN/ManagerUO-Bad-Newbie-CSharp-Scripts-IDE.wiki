# UO.InJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.

## 정확한 구문

```text
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
UO.InJournal(pattern:String) -> Integer
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
```

## 매개변수

- `pattern` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `Str` — |를 통해 검색된 하위 문자열 또는 여러 대안(예: success|failed). 각 대안의 가장자리에 있는 공백은 제거되고, 빈 대안은 건너뜁니다. 이는 정규식이 아닌 일반 텍스트입니다. 비어 있지 않은 템플릿을 사용하세요.
- `maxLinesOrIgnoreCase` — 두 가지 인수 형식만 사용 가능: -1 - 사용 가능한 전체 로그, 대소문자를 구분하지 않습니다. 0 - 행을 확인하지 않습니다. 양수 - 이 마지막 줄 수 이하로 확인하세요. 대소문자를 구분합니다. 다른 음수 값은 0로 제한됩니다.
- `serial` — 세 번째 및 후속 인수에는 확장 형식이 포함됩니다. 이 형식의 두 번째 인수는 graphic/type가 아닌 메시지 작성자의 숫자 serial입니다. -1는 필터를 비활성화합니다. 0는 serial=0를 선택합니다. 숫자가 포함된 Hex 문자열도 숫자로 변환됩니다. 여기서는 개체 별칭 이름이 허용되지 않습니다.
- `color` — 확장 형식의 세 번째 인수는 숫자 UO hue입니다. -1 또는 0xFFFF는 필터를 비활성화합니다. 0는 hue=0를 선택합니다. 이것은 RGB가 아닙니다.
- `startTime` — 선택적 시작 레이블 Now(), Integer(밀리초). 양수 endTime가 지정된 경우 startTime=0 값은 실행 시작을 의미합니다. 두 표시가 모두 누락되거나 양수가 아닌 경우 시간 필터가 없습니다.
- `endTime` — 선택적 끝 레이블 Now(), Integer(밀리초). 부재 또는 0 - 현재 시간. 양수 경계의 순서는 중요하지 않습니다. 미래 라벨은 현재 시간으로 제한됩니다.
- `newestOnly` — 선택 사항 Boolean, 기본값 FALSE. TRUE는 첫 번째 일치 후 검색을 중지합니다. LineCount 다음으로 0 또는 1. FALSE는 일치하는 모든 라인을 계산하고 여전히 최신 라인을 선택합니다.
- `caseSensitive` — 선택적 확장 형식 Boolean, 기본값 FALSE. TRUE는 대소문자를 구분합니다. 반면, pattern 전용 형식은 항상 대소문자를 구분합니다.

## 반환값

Integer - 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1를 더한 것입니다(1는 최신 항목이고 2는 이전 항목입니다). 이것은 일치 횟수나 serial가 아닙니다. result > 0를 확인하세요. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이 BASIC API는 인덱스와 1를 사용합니다. 0은 일치하지 않음을 의미합니다.

## 동작

- 검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.
- 검색에서는 새 텍스트가 필요하지 않습니다. 현재 InJournal의 빈 패턴은 모든 문자열과 일치하지만 ID 대안을 지정하지 않습니다. 문자열을 확인하려면 HighJournal/LowJournal를 사용하세요.
- 두 인수 형식은 serial가 아닌 제한/레지스터를 지정합니다. serial의 경우 color도 전송해야 합니다. 단일 인수 SetJournalLine는 검색 영역을 제한할 수 있습니다.
- 기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. InJournal

로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.

등록된 양식:
```text
UO.InJournal(pattern:String) -> Integer
UO.InJournal(Str:Any) -> Any
UO.InJournal(pattern:String, maxLinesOrIgnoreCase:Integer) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any) -> Integer
UO.InJournal(pattern:Any, serial:Any, color:Any, startTime:Any, endTime:Any, newestOnly:Any, caseSensitive:Any) -> Integer
```

검색 및 Journal/GetJournal/LastJournalMessage는 현재 스크립트에 있는 한 레코드의 텍스트와 필드를 저장합니다. 새 메시지는 이 필드를 대체하지 않습니다. 제한된 저널에서 레코드가 제거되면 유지된 필드는 유지되지만 LineIndex/GetFoundedTextIndex는 -1를 반환합니다. 다음 검색 또는 읽기에서는 다른 항목이 선택됩니다. 실패한 검색, 유효하지 않은 색인 및 이 스크립트를 통한 삭제는 선택을 재설정합니다.

테스트된 조각 C#:
```csharp
public int InJournal(string pattern)
            => InJournalCore(pattern, -1, ignoreCase: false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InJournal`.

#### 2. InJournal

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

검색에서는 새 텍스트가 필요하지 않습니다. 현재 InJournal의 빈 패턴은 모든 문자열과 일치하지만 ID 대안을 지정하지 않습니다. 문자열을 확인하려면 HighJournal/LowJournal를 사용하세요.

테스트된 조각 C#:
```csharp
public int InJournal(string pattern, int maxLinesOrIgnoreCase)
            => InJournalCore(pattern,
                maxLinesOrIgnoreCase == -1 ? -1 : Math.Max(0, maxLinesOrIgnoreCase),
                ignoreCase: maxLinesOrIgnoreCase == -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InJournal`.

#### 3. ExecuteClientApiCompatibility

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

두 인수 형식은 serial가 아닌 제한/레지스터를 지정합니다. serial의 경우 color도 전송해야 합니다. 단일 인수 SetJournalLine는 검색 영역을 제한할 수 있습니다.

테스트된 조각 C#:
```csharp
case "injournal": return new InjectionValue(InJournal(Text(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 4. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

확인된 조각 C#:
```csharp

            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 5. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

확인된 조각 C#:
```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int>)InJournal));
            metadata.Add(new NativeSubrutineDefinition("UO.InJournal", (Func<string, int, int>)InJournal));
            // Compact journal search keeps the historical 1/2-argument meanings intact and
            // extends arities 3..7 with real serial/color/time/newest/case filters.
            for (int arity = 3; arity <= 7; arity++)
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

#### 6. Register

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉토리: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

확인된 조각 C#:
```csharp
                string[] names = { "pattern", "serial", "color", "startTime", "endTime", "newestOnly", "caseSensitive" };
                metadata.Add(new NativeSubrutineDefinition("UO.InJournal", capturedArity,
                    values => new InjectionValue(CompactInJournal(values)),
                    names.Take(capturedArity).ToArray(),
                    CompactRoute("CompactInJournal", names, capturedArity,
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Register`.

Integer - 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1를 더한 것입니다(1는 최신 항목이고 2는 이전 항목입니다). 이것은 일치 횟수나 serial가 아닙니다. result > 0를 확인하세요. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이 BASIC API는 인덱스와 1를 사용합니다. 0은 일치하지 않음을 의미합니다.


## 예제

### 대소문자를 구분하여 메시지 확인

```vb
# 대소문자를 구분하여 메시지 확인
#
# 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # pattern=You see는 하위 문자열이며 대소문자가 중요합니다. found=0는 부재를 의미합니다.
    # 찾은 항목에서 텍스트가 복사됩니다. 새 메시지 도착은 이를 대체하지 않습니다.

    VAR found = UO.InJournal('You see')
    IF found > 0 THEN
        VAR text = UO.GetFoundedText()
        UO.Print(text)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- pattern=You see는 하위 문자열이며 대소문자가 중요합니다. found=0는 부재를 의미합니다.
- 찾은 항목에서 텍스트가 복사됩니다. 새 메시지 도착은 이를 대체하지 않습니다.

### 다중 선택은 대소문자를 구분하지 않습니다.

```vb
# 다중 선택은 대소문자를 구분하지 않습니다.
#
# 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # 두 번째 인수 -1는 줄 제한을 제거하고 대소문자 구분을 비활성화합니다.
    # success의 경우 outcome=0, failed의 경우 1; 이는 스피커의 ID가 아닌 대안의 번호입니다.

    VAR found = UO.InJournal('success|failed', -1)
    IF found > 0 THEN
        VAR outcome = UO.GetFoundedTextID()
        UO.Print('Alternative: ' + STR(outcome))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 두 번째 인수 -1는 줄 제한을 제거하고 대소문자 구분을 비활성화합니다.
- success의 경우 outcome=0, failed의 경우 1; 이는 스피커의 ID가 아닌 대안의 번호입니다.

### 마지막 20줄만 확인하세요

```vb
# 마지막 20줄만 확인하세요
#
# 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # 20 - 확인할 최대 줄 수, 대소문자가 중요합니다. matches - 적합한 라인 수
    # 체크된 지역.
    # found에는 matches가 아닌 위치와 1가 포함됩니다. 진단 텍스트를 기록할 수도 있습니다.
    # 잡지를 보충하세요.

    VAR found = UO.InJournal('bank', 20)
    VAR matches = UO.LineCount()
    UO.Print('Matches: ' + STR(matches))
END SUB
```

**매개변수 및 실행 설명:**

- 20 - 확인할 최대 줄 수, 대소문자가 중요합니다. matches는 체크된 영역에서 일치하는 행의 수입니다.
- found에는 matches가 아닌 위치와 1가 포함됩니다. 진단 텍스트를 작성하면 로그에 추가될 수도 있습니다.

### 모든 고급 옵션

```vb
# 모든 고급 옵션
#
# 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # serial=0x00001234 - 작성자의 예, color=0x0044 - hue. 실제 값으로 바꿉니다.
    # started/endTime - 밀리초 표시.
    # TRUE는 첫 번째 줄에서 검색을 중지합니다. FALSE는 대소문자를 구분하지 않습니다. 350 ms를 기다리는 중
    # 별도로 InJournal 자신은 기다리지 않습니다.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournal('hello', 0x00001234, 0x0044, started, Now(), TRUE, FALSE)
    IF found > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- serial=0x00001234 - 작성자의 예, color=0x0044 - hue. 실제 값으로 바꿉니다. started/endTime - 밀리초 표시.
- TRUE는 첫 번째 줄에서 검색을 중지합니다. FALSE는 대소문자를 구분하지 않습니다. 350는 ms를 별도로 기다리지만, InJournal는 자체적으로 기다리지 않습니다.

### 시간으로만 필터링

```vb
# 시간으로만 필터링
#
# 로컬 로그에서 메시지를 검색하고 찾은 레코드를 해당 필드와 함께 저장합니다.
#
# Integer — 0, 일치하는 항목이 없는 경우; 그렇지 않으면 가장 최근에 일치하는 행의 현재 인덱스에 1(1)를 더한 값입니다.
# - 최신 항목, 2 - 이전 항목). 이는 일치 횟수나 serial가 아닙니다. 확인
# result > 0. 텍스트의 경우 GetFoundedText()를 사용하고 수량의 경우 LineCount()를 사용합니다. 이에
# BASIC API 인덱스와 1가 사용됩니다. 0은 일치하지 않음을 의미합니다.

SUB Main()
    # serial=-1 및 color=-1는 두 필터를 모두 비활성화합니다. 두 개의 마커가 시간을 제한합니다.
    # newestOnly 및 caseSensitive는 생략됩니다: FALSE 및 FALSE. 일치하는 항목이 없으면 0가 반환됩니다.

    VAR started = Now()
    UO.Wait(100)
    VAR found = UO.InJournal('notice', -1, -1, started, Now())
    IF found = 0 THEN
        UO.Print('No matching message')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- serial=-1 및 color=-1는 두 필터를 모두 비활성화합니다. 두 개의 마커가 시간을 제한합니다.
- newestOnly 및 caseSensitive는 생략됩니다: FALSE 및 FALSE. 일치하는 항목이 없으면 0가 반환됩니다.

---

[ru](API-UO-InJournal) · [en](API-UO-InJournal-en) · [uk](API-UO-InJournal-uk) · [de](API-UO-InJournal-de) · [fr](API-UO-InJournal-fr) · [it](API-UO-InJournal-it) · [es](API-UO-InJournal-es) · [zh-tw](API-UO-InJournal-zh-tw) · [ja](API-UO-InJournal-ja) · [ko](API-UO-InJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
