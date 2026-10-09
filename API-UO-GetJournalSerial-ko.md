# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.

## 정확한 구문

```text
UO.GetJournalSerial(index:Integer) -> String
```

## 매개변수

- `index` — 필수 Integer는 현재 인덱스입니다. 0는 최신 행을 의미하고 1는 이전 행을 의미합니다. 메시지가 도착하면 인덱스가 이동됩니다. 이는 serial도 아니고 템플릿의 ID 변형도 아니며 InJournal의 긍정적인 결과도 아닙니다.

## 반환값

String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

## 동작

- 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일관된 텍스트 및 필드의 경우 먼저 Journal(index), 그 다음 GetFoundedText/Line*입니다. Null 값은 실제 데이터일 수 있습니다.
- 제품군 Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . 밀리초 표시는 이 runtime의 Now()에 대한 적응입니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. JournalSerial

선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다. 이 단계에서는 `JournalSerial`가 호출됩니다. 각 호출은 현재 위치를 읽습니다. 동일한 레코드의 일관된 텍스트 및 필드의 경우 먼저 Journal(index), 그 다음 GetFoundedText/Line*입니다. Null 값은 실제 데이터일 수 있습니다. 제품군 Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . 밀리초 표시는 이 runtime의 Now()에 대한 적응입니다.

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `JournalSerial`.

#### 2. JournalSerial

`JournalSerial` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `JournalSerial`.

외부 명령의 결과: String - serial 작성자는 0x00001234입니다. 인덱스 0x00000000가 잘못된 경우.


## 예제

### 새 입력 필드

```vb
# 새 입력 필드
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.
#
# String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

SUB Main()
    # 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
    # String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

    # 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0는 새 줄의 인덱스입니다. 버퍼의 존재가 확인됩니다.
- String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

### 이전 게시물 필드

```vb
# 이전 게시물 필드
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.
#
# String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

SUB Main()
    # 1는 serial=1가 아닌 이전 줄입니다.
    # 검색으로 선택한 항목 GetFoundedText/Line*는 변경되지 않습니다.

    # 1는 serial=1가 아닌 이전 줄입니다.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1는 serial=1가 아닌 이전 줄입니다.
- 검색으로 선택한 항목 GetFoundedText/Line*는 변경되지 않습니다.

### 다음 작업 전에 값 저장

```vb
# 다음 작업 전에 값 저장
#
# 선택한 항목을 변경하지 않고 현재 인덱스에 있는 행의 serial 필드를 읽습니다.
#
# String - serial 작성자는 0x00001234로 작성했습니다. 인덱스 0x00000000가 잘못된 경우.

SUB Main()
    # value는 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
    # 현재 행 0를 다시 읽으려면 명령을 다시 호출하십시오. 이것은 이미 다른 항목일 수 있습니다.

    # value는 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**매개변수 및 실행 설명:**

- value는 호출 시 필드를 복사합니다. 기다리는 동안 변수가 업데이트되지 않습니다.
- 현재 행 0를 다시 읽으려면 명령을 다시 호출하십시오. 이것은 이미 다른 항목일 수 있습니다.

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
