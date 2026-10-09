# UO.GetPauseScriptOnDisconnectStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

관리자가 비활성화되면 스크립트 일시 중지 설정을 읽습니다.

## 정확한 구문

```text
UO.GetPauseScriptOnDisconnectStatus() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 — PauseScriptsOnDisconnect 활성화; 0 - 비활성화되었습니다.

## 동작

- 개별 스크립트의 현재 일시 중지가 아닌 관리자 플래그를 읽습니다. 통화 자체는 일시 중지되거나 일시 중지 해제되지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

관리자가 비활성화되면 스크립트 일시 중지 설정을 읽습니다. 이 단계에서는 `GetPauseScriptOnDisconnectStatus`가 호출됩니다. 개별 스크립트의 현재 일시 중지가 아닌 관리자 플래그를 읽습니다. 통화 자체는 일시 중지되거나 일시 중지 해제되지 않습니다.

```csharp
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetPauseScriptOnDisconnectStatus

`GetPauseScriptOnDisconnectStatus` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetPauseScriptOnDisconnectStatus() => _manager.PauseScriptsOnDisconnect ? 1 : 0;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetPauseScriptOnDisconnectStatus`.

외부 명령의 결과: Integer 1 - PauseScriptsOnDisconnect 활성화됨; 0 - 비활성화되었습니다.


## 예제

### 설정 읽기

```vb
# 설정 읽기
#
# 관리자가 비활성화되면 스크립트 일시 중지 설정을 읽습니다.
#
# Integer 1 — PauseScriptsOnDisconnect 활성화; 0 - 비활성화되었습니다.

SUB Main()
    # 값은 관리자 설정을 설명합니다.

    # 값은 관리자 설정을 설명합니다.
    VAR enabled = UO.GetPauseScriptOnDisconnectStatus()
    UO.Print(STR(enabled))
END SUB
```

**매개변수 및 실행 설명:**

- 값은 관리자 설정을 설명합니다.

### 별도로 연결을 확인하세요.

```vb
# 별도로 연결을 확인하세요.
#
# 관리자가 비활성화되면 스크립트 일시 중지 설정을 읽습니다.
#
# Integer 1 — PauseScriptsOnDisconnect 활성화; 0 - 비활성화되었습니다.

SUB Main()
    # 구성 플래그와 연결은 독립적으로 읽혀집니다.

    # 구성 플래그와 연결은 독립적으로 읽혀집니다.
    VAR pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus()
    VAR online = UO.Connected
    UO.Print(STR(pauseOnDisconnect)+' '+STR(online))
END SUB
```

**매개변수 및 실행 설명:**

- 구성 플래그와 연결은 독립적으로 읽혀집니다.

### 값 저장

```vb
# 값 저장
#
# 관리자가 비활성화되면 스크립트 일시 중지 설정을 읽습니다.
#
# Integer 1 — PauseScriptsOnDisconnect 활성화; 0 - 비활성화되었습니다.

SUB Main()
    # 변수에는 읽는 시점의 설정에 대한 스냅샷이 포함되어 있습니다.

    # 변수에는 읽는 시점의 설정에 대한 스냅샷이 포함되어 있습니다.
    VAR saved = UO.GetPauseScriptOnDisconnectStatus()
    WAIT(100)
    UO.Print(STR(saved))
END SUB
```

**매개변수 및 실행 설명:**

- 변수에는 읽는 시점의 설정에 대한 스냅샷이 포함되어 있습니다.

---

[ru](API-UO-GetPauseScriptOnDisconnectStatus) · [en](API-UO-GetPauseScriptOnDisconnectStatus-en) · [uk](API-UO-GetPauseScriptOnDisconnectStatus-uk) · [de](API-UO-GetPauseScriptOnDisconnectStatus-de) · [fr](API-UO-GetPauseScriptOnDisconnectStatus-fr) · [it](API-UO-GetPauseScriptOnDisconnectStatus-it) · [es](API-UO-GetPauseScriptOnDisconnectStatus-es) · [zh-tw](API-UO-GetPauseScriptOnDisconnectStatus-zh-tw) · [ja](API-UO-GetPauseScriptOnDisconnectStatus-ja) · [ko](API-UO-GetPauseScriptOnDisconnectStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
