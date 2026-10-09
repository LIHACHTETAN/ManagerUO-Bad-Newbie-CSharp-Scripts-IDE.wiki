# UO.TargetID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 대상 커서의 ID를 읽습니다.

## 정확한 구문

```text
UO.TargetID() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer는 마지막 개체의 serial가 아니라 커서 ID의 32 비트입니다. 커서가 없으면 0가 반환됩니다. 최상위 비트가 설정되면 Integer는 음수입니다. Int2Hex는 비트를 절약합니다. 실제 cursorID=0 및 로컬 범위에서는 0도 제공할 수 있습니다. TargetPresent의 활동을 확인하세요. 이 클라이언트에서는 0 ID에 대한 0이 아닌 특수 대체가 사용되지 않습니다.

## 동작

- LastTarget/GetSerial("lasttarget")는 선택된 개체를 참조하고, TargetID는 대상 요청을 참조합니다. 이 값은 서로 대체될 수 없습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteClientApiCompatibility

현재 대상 커서의 ID를 읽습니다.

등록된 양식:
```text
UO.TargetID() -> Any
```

LastTarget/GetSerial("lasttarget")는 선택된 개체를 참조하고, TargetID는 대상 요청을 참조합니다. 이 값은 서로 대체될 수 없습니다.

테스트된 조각 C#:
```csharp
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetTargetCursorId

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

LastTarget/GetSerial("lasttarget")는 선택된 개체를 참조하고, TargetID는 대상 요청을 참조합니다. 이 값은 서로 대체될 수 없습니다.

테스트된 조각 C#:
```csharp
public int GetTargetCursorId() => Invoke(() => unchecked((int)_world.TargetManager.CurrentCursorId));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetTargetCursorId`.

Integer는 마지막 개체의 serial가 아니라 커서 ID의 32 비트입니다. 커서가 없으면 0가 반환됩니다. 최상위 비트가 설정되면 Integer는 음수입니다. Int2Hex는 비트를 절약합니다. 실제 cursorID=0 및 로컬 범위에서는 0도 제공할 수 있습니다. TargetPresent의 활동을 확인하세요. 이 클라이언트에서는 0 ID에 대한 0이 아닌 특수 대체가 사용되지 않습니다.


## 예제

### 활성 커서의 ID를 인쇄합니다.

```vb
# 활성 커서의 ID를 인쇄합니다.
#
# 현재 대상 커서의 ID를 읽습니다.
#
# Integer는 마지막 개체의 serial가 아니라 커서 ID의 32 비트입니다. 커서가 없을 때
# 0가 반환됩니다. 최상위 비트가 설정된 경우 Integer는 음수입니다. Int2Hex는 비트를 저장합니다.
# 실제 cursorID=0 및 현지 시력도 0를 제공할 수 있습니다. TargetPresent를 확인하세요.
# 활동 결정. 이 클라이언트에서는 0 ID에 대한 0이 아닌 특수 대체가 없습니다.
# 사용.

SUB Main()
    # 논쟁이 없습니다.
    # Int2Hex를 사용하면 최상위 비트를 포함하여 ID의 모든 비트를 볼 수 있습니다.

    IF UO.TargetPresent() THEN
        UO.Print(UO.Int2Hex(UO.TargetID()))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- Int2Hex를 사용하면 최상위 비트를 포함하여 ID의 모든 비트를 볼 수 있습니다.

### ID의 두 가지 유형을 구별

```vb
# ID의 두 가지 유형을 구별
#
# 현재 대상 커서의 ID를 읽습니다.
#
# Integer는 마지막 개체의 serial가 아니라 커서 ID의 32 비트입니다. 커서가 없을 때
# 0가 반환됩니다. 최상위 비트가 설정된 경우 Integer는 음수입니다. Int2Hex는 비트를 저장합니다.
# 실제 cursorID=0 및 현지 시력도 0를 제공할 수 있습니다. TargetPresent를 확인하세요.
# 활동 결정. 이 클라이언트에서는 0 ID에 대한 0이 아닌 특수 대체가 없습니다.
# 사용.

SUB Main()
    # cursor - ID 조준경, object - serial 개체.
    # TargetToObject에서는 cursor가 아닌 object가 전송됩니다.

    VAR cursor = UO.TargetID()
    VAR object = UO.GetSerial('lasttarget')
    UO.Print('Cursor: ' + UO.Int2Hex(cursor))
    UO.Print('Object: ' + object)
END SUB
```

**매개변수 및 실행 설명:**

- cursor - ID 조준경, object - serial 개체.
- TargetToObject에서는 cursor가 아닌 object가 전송됩니다.

### 대기 후 확인

```vb
# 대기 후 확인
#
# 현재 대상 커서의 ID를 읽습니다.
#
# Integer는 마지막 개체의 serial가 아니라 커서 ID의 32 비트입니다. 커서가 없을 때
# 0가 반환됩니다. 최상위 비트가 설정된 경우 Integer는 음수입니다. Int2Hex는 비트를 저장합니다.
# 실제 cursorID=0 및 현지 시력도 0를 제공할 수 있습니다. TargetPresent를 확인하세요.
# 활동 결정. 이 클라이언트에서는 0 ID에 대한 0이 아닌 특수 대체가 없습니다.
# 사용.

SUB Main()
    # 1000 — 대기 시간 초과(밀리초).
    # 발생 부호는 결과 WaitForTarget입니다. 이를 위해 cursor의 부호가 확인되지 않습니다.

    IF UO.WaitForTarget(1000) THEN
        VAR cursor = UO.TargetID()
        UO.Print('Request: ' + UO.Int2Hex(cursor))
    ELSE
        UO.Print('No cursor arrived')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 1000 — 대기 시간 초과(밀리초).
- 발생 부호는 결과 WaitForTarget입니다. 이를 위해 cursor의 부호가 확인되지 않습니다.

---

[ru](API-UO-TargetID) · [en](API-UO-TargetID-en) · [uk](API-UO-TargetID-uk) · [de](API-UO-TargetID-de) · [fr](API-UO-TargetID-fr) · [it](API-UO-TargetID-it) · [es](API-UO-TargetID-es) · [zh-tw](API-UO-TargetID-zh-tw) · [ja](API-UO-TargetID-ja) · [ko](API-UO-TargetID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
