# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

UseRec에 대해 로거 SetRec에 저장된 작업 하나를 확인합니다.

## 정확한 구문

```text
remain() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer Boolean: 1 - 저장된 작업 문자열이 비어 있지 않으며, 0 - 기록이 없습니다. 이것은 대기열 카운터, 남은 플레이 수 또는 시간이 아닙니다. UseRec를 호출하면 레코드가 소비되지 않습니다. remain를 호출한 후에도 1가 유지됩니다.

## 동작

- SetRec는 이전 항목을 지우고 지원되는 다음 legacy 명령 캡처를 활성화합니다. 한 번 캡처하면 녹음이 비활성화됩니다. 작업의 이름과 입력된 인수는 유지됩니다.
- remain는 레코드의 존재만 읽습니다. 디렉토리에 별도의 이름 UO.Remain가 없습니다. remain()를 호출하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. Remain

UseRec에 대해 로거 SetRec에 저장된 작업 하나를 확인합니다. SetRec는 이전 항목을 지우고 지원되는 다음 legacy 명령 캡처를 활성화합니다. 한 번 캡처하면 녹음이 비활성화됩니다. 작업의 이름과 입력된 인수는 유지됩니다. remain는 레코드의 존재만 읽습니다. 디렉토리에 별도의 이름 UO.Remain가 없습니다. remain()를 호출하세요.

```csharp
public int Remain() => UO.RecordedActionRemain();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; 기능 `Remain`.

외부 명령의 결과: Integer Boolean: 1 - 저장된 작업 라인이 비어 있지 않습니다. 0 - 레코드가 없습니다. 이것은 대기열 카운터, 남은 플레이 수 또는 시간이 아닙니다. UseRec를 호출하면 레코드가 소비되지 않습니다. remain를 호출한 후에도 1가 유지됩니다.


## 예제

### 이용 가능 여부 보기

```vb
# 이용 가능 여부 보기
#
# UseRec에 대해 로거 SetRec에 저장된 작업 하나를 확인합니다.
#
# Integer Boolean: 1 - 저장된 작업 문자열이 비어 있지 않으며, 0 - 기록이 없습니다. 이것은 대기열 카운터, 남은 플레이 수 또는 시간이 아닙니다.
# UseRec를 호출하면 레코드가 소비되지 않습니다. remain를 호출한 후에도 1가 유지됩니다.

SUB Main()
    # 논쟁이 없습니다. 이 runtime의 저장된 동작이 확인됩니다.
    # 1는 비어 있지 않은 레코드를 의미하고, 0는 레코드가 없음을 의미합니다.

    # 논쟁이 없습니다. 이 runtime의 저장된 동작이 확인됩니다.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다. 이 runtime의 저장된 동작이 확인됩니다.
- 1는 비어 있지 않은 레코드를 의미하고, 0는 레코드가 없음을 의미합니다.

### 로컬 개체 이름 설정을 기록하고 반복합니다.

```vb
# 로컬 개체 이름 설정을 기록하고 반복합니다.
#
# UseRec에 대해 로거 SetRec에 저장된 작업 하나를 확인합니다.
#
# Integer Boolean: 1 - 저장된 작업 문자열이 비어 있지 않으며, 0 - 기록이 없습니다. 이것은 대기열 카운터, 남은 플레이 수 또는 시간이 아닙니다.
# UseRec를 호출하면 레코드가 소비되지 않습니다. remain를 호출한 후에도 1가 유지됩니다.

SUB Main()
    # SetRec는 이전 작업을 먼저 삭제합니다. 다음 SetDefault는 saved_bag라는 이름과 backpack 인수로 저장됩니다.
    # UseRec는 저장된 SetDefault를 반복합니다. 녹음은 계속 사용 가능합니다. 이것은 물건의 양도가 아닙니다.

    # SetRec는 이전 작업을 먼저 삭제합니다. 다음 SetDefault는 saved_bag라는 이름과 backpack 인수로 저장됩니다.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- SetRec는 이전 작업을 먼저 삭제합니다. 다음 SetDefault는 saved_bag라는 이름과 backpack 인수로 저장됩니다.
- UseRec는 저장된 SetDefault를 반복합니다. 녹음은 계속 사용 가능합니다. 이것은 물건의 양도가 아닙니다.

### 기록을 재설정하고 캡처 전 상태를 확인하세요

```vb
# 기록을 재설정하고 캡처 전 상태를 확인하세요
#
# UseRec에 대해 로거 SetRec에 저장된 작업 하나를 확인합니다.
#
# Integer Boolean: 1 - 저장된 작업 문자열이 비어 있지 않으며, 0 - 기록이 없습니다. 이것은 대기열 카운터, 남은 플레이 수 또는 시간이 아닙니다.
# UseRec를 호출하면 레코드가 소비되지 않습니다. remain를 호출한 후에도 1가 유지됩니다.

SUB Main()
    # SetRec 바로 뒤에는 항목 라인이 비어 있습니다.
    # available는 0를 수신합니다. 레코더는 다음 호환 가능한 legacy 명령이 실행될 때까지 켜져 있습니다. remain 자체를 읽는 것은 아무것도 쓰지 않습니다.

    # SetRec 바로 뒤에는 항목 라인이 비어 있습니다.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**매개변수 및 실행 설명:**

- SetRec 바로 뒤에는 항목 라인이 비어 있습니다.
- available는 0를 수신합니다. 레코더는 다음 호환 가능한 legacy 명령이 실행될 때까지 켜져 있습니다. remain 자체를 읽는 것은 아무것도 쓰지 않습니다.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
