# UO.GetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.

## 정확한 구문

```text
UO.GetARStatus() -> Any
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 — 자동 reconnect가 활성화됩니다. 0 - 비활성화되었습니다.

## 동작

- SessionControl.AutoReconnect가 우선권을 갖습니다. SessionControl가 없으면 Settings.GlobalSettings.Reconnect가 사용됩니다. 이는 설정이며 현재 연결 상태나 시도 횟수가 아닙니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다. 이 단계에서는 `GetAutoReconnect`가 호출됩니다. SessionControl.AutoReconnect가 우선권을 갖습니다. SessionControl를 사용할 수 없으면 Settings.GlobalSettings.Reconnect가 사용됩니다. 이는 설정이며 현재 연결 상태나 시도 횟수가 아닙니다.

```csharp
case "getarstatus": return new InjectionValue(bridge.GetAutoReconnect());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. GetAutoReconnect

`GetAutoReconnect` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public int GetAutoReconnect() => Invoke(() =>
            (_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect) ? 1 : 0);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetAutoReconnect`.

외부 명령의 결과: Integer 1 - 자동 reconnect가 활성화됩니다. 0 - 비활성화되었습니다.


## 예제

### 설정 읽기

```vb
# 설정 읽기
#
# 현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.
#
# Integer 1 — 자동 reconnect가 활성화됩니다. 0 - 비활성화되었습니다.

SUB Main()
    # 읽기가 연결되지 않습니다.

    # 읽기가 연결되지 않습니다.
    VAR enabled = UO.GetARStatus()
    UO.Print(STR(enabled))
END SUB
```

**매개변수 및 실행 설명:**

- 읽기가 연결되지 않습니다.

### 연결과 일치

```vb
# 연결과 일치
#
# 현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.
#
# Integer 1 — 자동 reconnect가 활성화됩니다. 0 - 비활성화되었습니다.

SUB Main()
    # AR 설정과 실제 연결은 두 개의 별도 값입니다.

    # AR 설정과 실제 연결은 두 개의 별도 값입니다.
    VAR enabled = UO.GetARStatus()
    VAR online = UO.Connected
    UO.Print(STR(enabled)+' '+STR(online))
END SUB
```

**매개변수 및 실행 설명:**

- AR 설정과 실제 연결은 두 개의 별도 값입니다.

### AR가 꺼진 경우 수동 연결

```vb
# AR가 꺼진 경우 수동 연결
#
# 현재 관리자 세션 또는 글로벌 클라이언트의 자동 재연결을 위한 플래그를 읽습니다.
#
# Integer 1 — 자동 reconnect가 활성화됩니다. 0 - 비활성화되었습니다.

SUB Main()
    # 자동 reconnect가 비활성화되면 Connect 수동이 허용됩니다.

    # 자동 reconnect가 비활성화되면 Connect 수동이 허용됩니다.
    IF UO.GetARStatus() = 0 AND NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 자동 reconnect가 비활성화되면 Connect 수동이 허용됩니다.

---

[ru](API-UO-GetARStatus) · [en](API-UO-GetARStatus-en) · [uk](API-UO-GetARStatus-uk) · [de](API-UO-GetARStatus-de) · [fr](API-UO-GetARStatus-fr) · [it](API-UO-GetARStatus-it) · [es](API-UO-GetARStatus-es) · [zh-tw](API-UO-GetARStatus-zh-tw) · [ja](API-UO-GetARStatus-ja) · [ko](API-UO-GetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
