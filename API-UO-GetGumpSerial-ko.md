# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버 검프 인덱스를 기준으로 창 인스턴스/소유자의 serial를 읽습니다.

## 정확한 구문

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## 매개변수

- `GumpIndex` — 필수 Integer는 0에서 GetGumpsCount()-1까지 활성 서버 검프의 인덱스입니다. 이것은 GumpID/serial가 아닙니다. 목록 외부의 음수와 인덱스는 유효하지 않습니다. 창을 열고 닫고 재정렬하면 색인이 변경될 수 있습니다. 진행하기 전에 GetGumpID/GetGumpSerial를 확인하세요.

## 반환값

Integer - 창 인스턴스/소유자의 32 비트 serial입니다. 0는 유효하지 않은 인덱스입니다(serial=0가 창 자체에 존재할 수도 있음). 최상위 비트가 설정되면 Integer는 음수입니다. 표시하려면 Hex(value)를 사용하세요. 이것은 아이템의 type나 인덱스가 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 일치하는 쌍 serial/GumpID의 경우 하나의 GetGumpInfo(info[0] 및 info[1] 필드)를 사용합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

서버 검프 인덱스를 기준으로 창 인스턴스/소유자의 serial를 읽습니다. 이 단계에서는 `GetGumpSerial`가 호출됩니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다. 일치하는 serial/GumpID 쌍의 경우 하나의 GetGumpInfo(info[0] 및 info[1] 필드)를 사용합니다.

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

`GetGumpSerial` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpSerial`.

외부 명령의 결과: 창 인스턴스/소유자의 Integer - 32-비트 serial. 0는 유효하지 않은 인덱스입니다(serial=0가 창 자체에 존재할 수도 있음). 최상위 비트가 설정되면 Integer는 음수입니다. 표시하려면 Hex(value)를 사용하세요. 이것은 아이템의 type나 인덱스가 아닙니다.


## 예제

### ID를 hex에 표시

```vb
# ID를 hex에 표시
#
# 서버 검프 인덱스를 기준으로 창 인스턴스/소유자의 serial를 읽습니다.
#
# Integer - 창 인스턴스/소유자의 32 비트 serial입니다. 0는 유효하지 않은 인덱스입니다(serial=0가 창 자체에 존재할 수도 있음). 최상위 비트가
# 설정되면 Integer는 음수입니다. 표시하려면 Hex(value)를 사용하세요. 이것은 아이템의 type나 인덱스가 아닙니다.

SUB Main()
    # 0는 서버 목록의 첫 번째 인덱스입니다. Hex는 음수 Integer의 비트 표현을 저장합니다.

    # 0는 서버 목록의 첫 번째 인덱스입니다. Hex는 음수 Integer의 비트 표현을 저장합니다.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**매개변수 및 실행 설명:**

- 0는 서버 목록의 첫 번째 인덱스입니다. Hex는 음수 Integer의 비트 표현을 저장합니다.

### 스냅샷에서 필드 읽기

```vb
# 스냅샷에서 필드 읽기
#
# 서버 검프 인덱스를 기준으로 창 인스턴스/소유자의 serial를 읽습니다.
#
# Integer - 창 인스턴스/소유자의 32 비트 serial입니다. 0는 유효하지 않은 인덱스입니다(serial=0가 창 자체에 존재할 수도 있음). 최상위 비트가
# 설정되면 Integer는 음수입니다. 표시하려면 Hex(value)를 사용하세요. 이것은 아이템의 type나 인덱스가 아닙니다.

SUB Main()
    # [0] 필드에는 창 인스턴스/소유자의 serial가 포함됩니다. 스냅샷에는 ID와 창 요소가 동시에 포함됩니다.

    # [0] 필드에는 창 인스턴스/소유자의 serial가 포함됩니다. 스냅샷에는 ID와 창 요소가 동시에 포함됩니다.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- [0] 필드에는 창 인스턴스/소유자의 serial가 포함됩니다. 스냅샷에는 ID와 창 요소가 동시에 포함됩니다.

### 체크리스트 경계

```vb
# 체크리스트 경계
#
# 서버 검프 인덱스를 기준으로 창 인스턴스/소유자의 serial를 읽습니다.
#
# Integer - 창 인스턴스/소유자의 32 비트 serial입니다. 0는 유효하지 않은 인덱스입니다(serial=0가 창 자체에 존재할 수도 있음). 최상위 비트가
# 설정되면 Integer는 음수입니다. 표시하려면 Hex(value)를 사용하세요. 이것은 아이템의 type나 인덱스가 아닙니다.

SUB Main()
    # 불변 목록의 경우 count는 마지막 인덱스 뒤에 있으므로 missing=0입니다. 마지막 유효한 인덱스는 count-1입니다.

    # 불변 목록의 경우 count는 마지막 인덱스 뒤에 있으므로 missing=0입니다. 마지막 유효한 인덱스는 count-1입니다.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**매개변수 및 실행 설명:**

- 불변 목록의 경우 count는 마지막 인덱스 뒤에 있으므로 missing=0입니다. 마지막 유효한 인덱스는 count-1입니다.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
