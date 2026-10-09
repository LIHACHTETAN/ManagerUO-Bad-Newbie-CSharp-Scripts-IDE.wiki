# UO.CloseHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.

## 정확한 구문

```text
UO.CloseHandle() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- CloseUO는 동일한 bridge.CloseHandle로 전송됩니다. Exit는 게임 스레드에서 실행됩니다. Client.Game가 누락된 경우 아무런 조치도 취하지 않습니다. 이 명령은 별도의 gump를 닫지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. CloseHandle

Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다. 이 단계에서는 `CloseHandle`가 호출됩니다. CloseUO는 동일한 bridge.CloseHandle로 전송됩니다. Exit는 게임 스레드에서 실행됩니다. Client.Game가 누락된 경우 아무런 조치도 취하지 않습니다. 이 명령은 별도의 gump를 닫지 않습니다.

```csharp
public void CloseHandle() => bridge.CloseHandle();
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `CloseHandle`.

#### 2. CloseHandle

`CloseHandle` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CloseHandle() => Invoke(() => Client.Game?.Exit());
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CloseHandle`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 클라이언트 종료

```vb
# 클라이언트 종료
#
# Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 호출은 클라이언트 애플리케이션 종료를 요청합니다.

    # 호출은 클라이언트 애플리케이션 종료를 요청합니다.
    UO.CloseHandle()
END SUB
```

**매개변수 및 실행 설명:**

- 호출은 클라이언트 애플리케이션 종료를 요청합니다.

### 명시적 종료 조건

```vb
# 명시적 종료 조건
#
# Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 이 예에서는 제어된 조건을 보여줍니다. 0 값은 클라이언트를 열린 상태로 유지합니다.

    # 이 예에서는 제어된 조건을 보여줍니다. 0 값은 클라이언트를 열린 상태로 유지합니다.
    VAR finishClient = 0
    IF finishClient THEN
        UO.CloseHandle()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 이 예에서는 제어된 조건을 보여줍니다. 0 값은 클라이언트를 열린 상태로 유지합니다.

### 완료 절차

```vb
# 완료 절차
#
# Client.Game.Exit를 통해 현재 클라이언트 애플리케이션을 종료하도록 요청합니다.
#
# Unit - 반환 값이 없습니다.

SUB FinishClient(enabled)
    # enabled가 0이 아닌 경우에만 출력이 전송됩니다.
    IF enabled THEN
        UO.CloseHandle()
    END IF
END SUB

SUB Main()
    # 완전히 선언된 helper를 사용하면 출력을 명시적으로 활성화할 수 있습니다.

    FinishClient(0)
END SUB
```

**매개변수 및 실행 설명:**

- 완전히 선언된 helper를 사용하면 출력을 명시적으로 활성화할 수 있습니다.

---

[ru](API-UO-CloseHandle) · [en](API-UO-CloseHandle-en) · [uk](API-UO-CloseHandle-uk) · [de](API-UO-CloseHandle-de) · [fr](API-UO-CloseHandle-fr) · [it](API-UO-CloseHandle-it) · [es](API-UO-CloseHandle-es) · [zh-tw](API-UO-CloseHandle-zh-tw) · [ja](API-UO-CloseHandle-ja) · [ko](API-UO-CloseHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
