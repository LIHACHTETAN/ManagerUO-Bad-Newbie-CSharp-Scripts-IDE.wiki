# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

현재 클라이언트의 창을 앞으로 가져오라는 요청을 Windows/SDL에 보냅니다. 논쟁이나 결과가 없습니다. 이는 항목, 스킬 또는 대상 응용 프로그램이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.

## 정확한 구문

```text
UO.ActivateHandle() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

`Unit`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

## 동작

- 클라이언트는 SDL를 통해 게임 보기 창을 올립니다. 이 명령은 게임 패킷을 보내거나 월드에서 작업을 수행하지 않습니다. 최소화된 창이나 창 시스템의 제한으로 인해 실제 초점이 맞지 않을 수 있습니다.
- RequireGameView에는 Client.Game가 필요합니다. ClassicUO 그래픽 창이 열려 있지 않으면 bridge가 InvalidOperationException를 삭제합니다. SDL_RaiseWindow는 기존 창을 올리도록 요청합니다. 초점에 대한 결정은 윈도우 시스템에 달려 있습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ActivateHandle

현재 클라이언트의 창을 앞으로 가져오라는 요청을 Windows/SDL에 보냅니다. 논쟁이나 결과가 없습니다. 이는 항목, 스킬 또는 대상 응용 프로그램이 아닌 창 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다. 이 단계에서는 `ActivateHandle`가 호출됩니다. 클라이언트는 SDL를 통해 게임 보기 창을 올립니다. 이 명령은 게임 패킷을 보내거나 월드에서 작업을 수행하지 않습니다. 최소화된 창이나 창 시스템의 제한으로 인해 실제 초점이 맞지 않을 수 있습니다.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ActivateHandle`.

#### 2. ActivateHandle

`ActivateHandle` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ActivateHandle`.

#### 3. RequireGameView

RequireGameView에는 Client.Game가 필요합니다. ClassicUO 그래픽 창이 열려 있지 않으면 bridge가 InvalidOperationException를 삭제합니다. SDL_RaiseWindow는 기존 창을 올리도록 요청합니다. 초점에 대한 결정은 윈도우 시스템에 달려 있습니다.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequireGameView`.

외부 명령 결과: `Unit`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.


## 예제

### 클라이언트 창을 전경으로 가져오도록 요청합니다.

```vb
# 클라이언트 창을 전경으로 가져오도록 요청합니다.
#
# 현재 클라이언트의 창을 앞으로 가져오라는 요청을 Windows/SDL에 보냅니다. 논쟁이나 결과가 없습니다. 이는 항목, 스킬 또는 대상 응용 프로그램이 아닌 창
# 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.
#
# `Unit`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

SUB Main()
    # 클라이언트 창을 전경으로 가져오도록 요청합니다.

    # 클라이언트 창을 전경으로 가져오도록 요청합니다.
    UO.ActivateHandle()
END SUB
```

**매개변수 및 실행 설명:**

- 클라이언트 창을 전경으로 가져오도록 요청합니다.

### 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

```vb
# 게임에 연결하기 전에 창 포커스를 요청하지 마세요.
#
# 현재 클라이언트의 창을 앞으로 가져오라는 요청을 Windows/SDL에 보냅니다. 논쟁이나 결과가 없습니다. 이는 항목, 스킬 또는 대상 응용 프로그램이 아닌 창
# 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.
#
# `Unit`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

SUB Main()
    # 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

    # 게임에 연결하기 전에 창 포커스를 요청하지 마세요.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 게임에 연결하기 전에 창 포커스를 요청하지 마세요.

### 창 작업을 재사용 가능한 프로시저로 래핑합니다.

```vb
# 창 작업을 재사용 가능한 프로시저로 래핑합니다.
#
# 현재 클라이언트의 창을 앞으로 가져오라는 요청을 Windows/SDL에 보냅니다. 논쟁이나 결과가 없습니다. 이는 항목, 스킬 또는 대상 응용 프로그램이 아닌 창
# 명령입니다. 실제 초점은 창 시스템에 따라 다릅니다.
#
# `Unit`. 호출은 창 활성화만을 요청합니다. 윈도우 시스템이 그것을 포그라운드로 가져온 것을 인정하지 않습니다.

SUB RunAction()
    # 창 작업을 재사용 가능한 프로시저로 래핑합니다.
    UO.ActivateHandle()
END SUB

SUB Main()
    # 창 작업을 재사용 가능한 프로시저로 래핑합니다.
    # 보조 프로시저를 통해 요청을 실행합니다.

    # 보조 프로시저를 통해 요청을 실행합니다.
    RunAction()
END SUB
```

**매개변수 및 실행 설명:**

- 창 작업을 재사용 가능한 프로시저로 래핑합니다.
- 보조 프로시저를 통해 요청을 실행합니다.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
