# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

마지막 검색에서 일치하는 행 수를 읽습니다.

## 정확한 구문

```text
UO.LineCount() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer는 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 일치하는 항목이 없으면 0; newestOnly=TRUE는 1 이하입니다. 이는 전체 로그의 줄 수, 한 메시지의 하위 문자열 발생 횟수, 발견된 텍스트의 위치가 아닙니다.

## 동작

- 검색에서는 제한, 시간, serial, hue 및 단일 인수 SetJournalLine를 고려합니다. Direct Journal/GetJournal는 카운터를 다시 계산하지 않습니다. 청소하면 재설정됩니다. 카운터는 현재 스크립트의 브리지에 속합니다.
- 기본 디렉터리: 

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

마지막 검색에서 일치하는 행 수를 읽습니다.

등록된 양식:
```text
UO.LineCount() -> Any
```

검색에서는 제한, 시간, serial, hue 및 단일 인수 SetJournalLine를 고려합니다. Direct Journal/GetJournal는 카운터를 다시 계산하지 않습니다. 청소하면 재설정됩니다. 카운터는 현재 스크립트의 브리지에 속합니다.

테스트된 조각 C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

기본 디렉터리: 

테스트된 조각 C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `JournalMatchCount`.

Integer는 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 일치하는 항목이 없으면 0; newestOnly=TRUE는 1 이하입니다. 이는 전체 로그의 줄 수, 한 메시지의 하위 문자열 발생 횟수, 발견된 텍스트의 위치가 아닙니다.


## 예제

### 모든 경기

```vb
# 모든 경기
#
# 마지막 검색에서 일치하는 행 수를 읽습니다.
#
# Integer는 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 부재 중 0
# 우연의 일치; newestOnly=TRUE는 1 이하입니다. 이는 전체 로그의 행 수가 아닌 숫자입니다.
# 발견된 텍스트의 위치가 아니라 하나의 메시지에서 하위 문자열이 발생합니다.

SUB Main()
    # 무제한으로 검색하고 등록하세요. 행 내부의 ore 수가 아닌 행 수를 계산합니다.
    # result - 위치 + 1; matches - 별도 수량.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**매개변수 및 실행 설명:**

- 무제한으로 검색하고 등록하세요. 행 내부의 ore 수가 아닌 행 수를 계산합니다.
- result - 위치 + 1; matches - 별도 수량.

### 마지막 10개 라인 중 일치 항목

```vb
# 마지막 10개 라인 중 일치 항목
#
# 마지막 검색에서 일치하는 행 수를 읽습니다.
#
# Integer는 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 부재 중 0
# 우연의 일치; newestOnly=TRUE는 1 이하입니다. 이는 전체 로그의 행 수가 아닌 숫자입니다.
# 발견된 텍스트의 위치가 아니라 하나의 메시지에서 하위 문자열이 발생합니다.

SUB Main()
    # 10 — 확인할 최대 줄 수; 경우가 고려됩니다.
    # 이전 일치 항목이 더 많더라도 숫자는 0부터 10까지 가능합니다.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**매개변수 및 실행 설명:**

- 10 — 확인할 최대 줄 수; 경우가 고려됩니다.
- 이전 일치 항목이 더 많더라도 숫자는 0부터 10까지 가능합니다.

### 조기 완료 검색

```vb
# 조기 완료 검색
#
# 마지막 검색에서 일치하는 행 수를 읽습니다.
#
# Integer는 마지막으로 확인한 영역에서 일치하는 레코드 수입니다. 부재 중 0
# 우연의 일치; newestOnly=TRUE는 1 이하입니다. 이는 전체 로그의 행 수가 아닌 숫자입니다.
# 발견된 텍스트의 위치가 아니라 하나의 메시지에서 하위 문자열이 발생합니다.

SUB Main()
    # serial/color=-1, 시간=0/0 - 필터가 비활성화됩니다. TRUE는 첫 번째 적합한 항목에서 검색을 중지합니다.
    # 라인.
    # checkedMatches는 0 또는 1와 동일하며 전체 로그의 총 일치 수를 나타내지 않습니다.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**매개변수 및 실행 설명:**

- serial/color=-1, 시간=0/0 - 필터가 비활성화됩니다. TRUE는 일치하는 첫 번째 줄에서 검색을 중지합니다.
- checkedMatches는 0 또는 1와 동일하며 전체 로그의 총 일치 수를 나타내지 않습니다.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
