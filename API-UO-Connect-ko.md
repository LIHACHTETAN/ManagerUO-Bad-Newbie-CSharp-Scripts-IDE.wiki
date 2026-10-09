# UO.Connect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.

## 정확한 구문

```text
UO.Connect() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 관리자 세션에서 SessionControl.RequestConnect를 호출합니다. 독립 실행형 클라이언트에서는 활성/준비된 연결이 변경되지 않은 상태로 유지됩니다.
- GameScene의 경우 Update 중에 scene가 변경되지 않도록 저장된 재연결을 계획합니다. LoginScene에서는 현재 계정과 저장된 비밀번호를 사용하여 Reconnect를 켜고 자동 reconnect가 꺼진 경우에도 기억된 shard/character로 Connect를 호출합니다.
- 팀은 세상에 들어가기를 기다리고 있지 않습니다. 추가 작업에 연결이 필요한 경우 별도의 대기 후 UO.Connected를 확인하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

현재 클라이언트 세션의 연결 또는 재연결을 요청합니다. 이 단계에서는 `ConnectClient`가 호출됩니다. 관리자 세션에서 SessionControl.RequestConnect를 호출합니다. 독립 실행형 클라이언트에서는 활성/준비된 연결이 변경되지 않은 상태로 유지됩니다. GameScene의 경우 Update 중에 scene를 변경하지 않도록 저장된 재연결을 계획합니다. LoginScene에서는 현재 계정과 저장된 비밀번호를 사용하고 Reconnect를 켜고 자동 reconnect가 꺼진 경우에도 저장된 shard/character로 Connect를 호출합니다. 팀은 세상에 들어가기를 기다리고 있지 않습니다. 추가 작업에 연결이 필요한 경우 별도의 대기 후 UO.Connected를 확인하십시오.

```csharp
case "connect": bridge.ConnectClient(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. ConnectClient

`ConnectClient` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ConnectClient() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
            {
                session.RequestConnect();
                return;
            }
            if (NetClient.Socket.IsConnected || NetClient.Socket.IsConnecting)
                return;

            LoginScene loginScene = Client.Game.GetScene<LoginScene>();

            if (loginScene == null)
            {
                GameScene gameScene = Client.Game.GetScene<GameScene>();
                if (gameScene != null)
                {
                    // This API normally runs from YokoScripts.Update inside
                    // GameScene.Update. Replacing the scene reentrantly would
                    // clear the world underneath the remainder of that frame.
                    gameScene.RequestReconnectPreservingYoko();
                    return;
                }

                loginScene = new LoginScene(_world);
                Client.Game.SetScene(loginScene);
            }

            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string password = LoginScene.ResolveReconnectPassword(account);

            // UO.Connect means reconnect the current character, including the
            // remembered shard/character selection, even when global automatic
            // reconnect is disabled.
            loginScene.Reconnect = true;
            loginScene.Connect(
                account,
                password
            );
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ConnectClient`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 연결하다

```vb
# 연결하다
#
# 현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 호출은 연결을 시작하기만 합니다.

    # 호출은 연결을 시작하기만 합니다.
    UO.Connect()
END SUB
```

**매개변수 및 실행 설명:**

- 호출은 연결을 시작하기만 합니다.

### 연결이 없을 때 연결

```vb
# 연결이 없을 때 연결
#
# 현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 검증을 통해 재요청을 피할 수 있습니다.

    # 검증을 통해 재요청을 피할 수 있습니다.
    IF NOT UO.Connected THEN
        UO.Connect()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 검증을 통해 재요청을 피할 수 있습니다.

### 나중에 상태 확인

```vb
# 나중에 상태 확인
#
# 현재 클라이언트 세션의 연결 또는 재연결을 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 1000 ms를 기다린다고 해서 진입이 보장되는 것은 아닙니다. 출력에는 실제 현재 플래그가 표시됩니다.

    # 1000 ms를 기다린다고 해서 진입이 보장되는 것은 아닙니다. 출력에는 실제 현재 플래그가 표시됩니다.
    UO.Connect()
    WAIT(1000)
    UO.Print(STR(UO.Connected))
END SUB
```

**매개변수 및 실행 설명:**

- 1000 ms를 기다린다고 해서 진입이 보장되는 것은 아닙니다. 출력에는 실제 현재 플래그가 표시됩니다.

---

[ru](API-UO-Connect) · [en](API-UO-Connect-en) · [uk](API-UO-Connect-uk) · [de](API-UO-Connect-de) · [fr](API-UO-Connect-fr) · [it](API-UO-Connect-it) · [es](API-UO-Connect-es) · [zh-tw](API-UO-Connect-zh-tw) · [ja](API-UO-Connect-ja) · [ko](API-UO-Connect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
