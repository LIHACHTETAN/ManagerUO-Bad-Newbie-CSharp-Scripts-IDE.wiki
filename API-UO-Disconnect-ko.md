# UO.Disconnect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.

## 정확한 구문

```text
UO.Disconnect() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 자동 reconnect가 꺼지면 BeginScriptControlledDisconnect는 후속 UO.Connect에 대해 호출 worker를 저장합니다. 관리자 세션은 RequestDisconnect를 수신합니다.
- 독립 실행형 클라이언트는 Socket.Disconnect 및 PrepareForReconnect를 호출합니다. 글로벌이 활성화되면 reconnect는 저장된 장면 전환을 명시적으로 예약합니다. LoginScene는 popup를 지우고 Main를 반환합니다.
- Unit를 반환하면 다시 연결 결과가 보고되지 않습니다. 연결 상태는 별도로 읽혀집니다. 자동 reconnect 설정은 새 항목을 시작할 수 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다. 이 단계에서는 `DisconnectClient`가 호출됩니다. 자동 reconnect가 꺼지면 BeginScriptControlledDisconnect는 나중에 UO.Connect를 위해 호출 worker를 저장합니다. 관리자 세션은 RequestDisconnect를 수신합니다. 독립형 클라이언트는 Socket.Disconnect 및 PrepareForReconnect를 호출합니다. 글로벌이 활성화되면 reconnect는 저장된 장면 전환을 명시적으로 예약합니다. LoginScene는 popup를 지우고 Main를 반환합니다. Return Unit는 재연결 결과를 보고하지 않습니다. 연결 상태는 별도로 읽혀집니다. 자동 reconnect 설정은 새 항목을 시작할 수 있습니다.

```csharp
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. DisconnectClient

`DisconnectClient` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `BeginScriptControlledDisconnect`, `PrepareForReconnect`가 호출됩니다.

```csharp
public void DisconnectClient() => Invoke(() =>
        {
            // With AR enabled, let the automatic disconnect pause resume on
            // login. With AR disabled, this worker must reach its own Connect.
            if (!(_world.SessionControl?.AutoReconnect ?? Settings.GlobalSettings.Reconnect))
                _manager.BeginScriptControlledDisconnect(_scriptKey);
            if (_world.SessionControl is { } session)
            {
                session.RequestDisconnect();
                _manager.PrepareForReconnect();
                return;
            }
            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            // Disconnect also cancels any active or in-flight transport.
            NetClient.Socket.Disconnect();
            _manager.PrepareForReconnect();

            // Socket.Disconnect detaches its callback, so it does not trigger
            // GameScene's normal connection-loss handler. Schedule the same
            // preserving transition explicitly when automatic reconnect is on.
            // With AR off, keep the worker alive for a later UO.Connect call.
            if (Settings.GlobalSettings.Reconnect)
                Client.Game?.GetScene<GameScene>()?.RequestReconnectPreservingYoko();
            if (loginScene != null)
            {
                loginScene.Reconnect = Settings.GlobalSettings.Reconnect;
                loginScene.PopupMessage = null;
                loginScene.CurrentLoginStep = LoginSteps.Main;
            }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `DisconnectClient`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 세션 비활성화

```vb
# 세션 비활성화
#
# 현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이 명령은 활성 전송과 설치된 전송을 모두 취소합니다.

    # 이 명령은 활성 전송과 설치된 전송을 모두 취소합니다.
    UO.Disconnect()
END SUB
```

**매개변수 및 실행 설명:**

- 이 명령은 활성 전송과 설치된 전송을 모두 취소합니다.

### 명시적 재연결

```vb
# 명시적 재연결
#
# 현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # AR가 꺼지면 worker의 발신자는 Connect에 직접 연결할 수 있습니다.

    # AR가 꺼지면 worker의 발신자는 Connect에 직접 연결할 수 있습니다.
    UO.Disconnect()
    WAIT(1000)
    UO.Connect()
END SUB
```

**매개변수 및 실행 설명:**

- AR가 꺼지면 worker의 발신자는 Connect에 직접 연결할 수 있습니다.

### 연결된 세션만 연결 끊기

```vb
# 연결된 세션만 연결 끊기
#
# 현재 또는 설치된 클라이언트 전송의 연결을 끊고 다시 연결하기 위한 스크립트를 준비합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 조건은 현재 세션에 대한 로컬 플래그를 사용합니다.

    # 조건은 현재 세션에 대한 로컬 플래그를 사용합니다.
    IF UO.Connected THEN
        UO.Disconnect()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 조건은 현재 세션에 대한 로컬 플래그를 사용합니다.

---

[ru](API-UO-Disconnect) · [en](API-UO-Disconnect-en) · [uk](API-UO-Disconnect-uk) · [de](API-UO-Disconnect-de) · [fr](API-UO-Disconnect-fr) · [it](API-UO-Disconnect-it) · [es](API-UO-Disconnect-es) · [zh-tw](API-UO-Disconnect-zh-tw) · [ja](API-UO-Disconnect-ja) · [ko](API-UO-Disconnect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
