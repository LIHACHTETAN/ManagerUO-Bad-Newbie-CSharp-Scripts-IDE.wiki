# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

아이템 전송에 사용되는 GrabDelay runtime 지연을 읽거나 변경합니다.

## 정확한 구문

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## 매개변수

- `value` — 밀리초 단위의 선택적 지연입니다. bridge는 50..10000로 제한됩니다.

## 반환값

현재 GrabDelay에 인수 Integer가 없습니다. 두 양식 모두의 메타데이터에 Any가 포함되어 있지만 입력 양식은 Unit를 반환합니다.

## 동작

- SetDropDelay 및 GetDropDelay는 State.GrabDelay를 사용합니다. 이 설정은 서버에서 전송 완료를 확인하는 대신 클라이언트 전송 지연을 지정합니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

아이템 전송에 사용되는 GrabDelay runtime 지연을 읽거나 변경합니다. 이 단계에서는 `SetDropDelay`, `GetDropDelay`가 호출됩니다. SetDropDelay 및 GetDropDelay는 State.GrabDelay를 사용합니다. 이 설정은 서버의 전송 완료 확인 대신 클라이언트의 전송 지연을 지정합니다.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

`SetDropDelay` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `GrabDelay`의 상태를 읽거나 변경합니다.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `SetDropDelay`.

#### 3. GetDropDelay

`GetDropDelay` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `GrabDelay`의 상태를 읽거나 변경합니다.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetDropDelay`.

외부 명령의 결과: 인수 Integer가 없고 현재 GrabDelay가 있습니다. 두 양식 모두의 메타데이터에 Any가 포함되어 있지만 입력 양식은 Unit를 반환합니다.


## 예제

### 읽기 지연

```vb
# 읽기 지연
#
# 아이템 전송에 사용되는 GrabDelay runtime 지연을 읽거나 변경합니다.
#
# 현재 GrabDelay에 인수 Integer가 없습니다. 두 양식 모두의 메타데이터에 Any가 포함되어 있지만 입력 양식은 Unit를 반환합니다.

SUB Main()
    # 읽기는 밀리초를 반환합니다.

    # 읽기는 밀리초를 반환합니다.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**매개변수 및 실행 설명:**

- 읽기는 밀리초를 반환합니다.

### 지연 설정

```vb
# 지연 설정
#
# 아이템 전송에 사용되는 GrabDelay runtime 지연을 읽거나 변경합니다.
#
# 현재 GrabDelay에 인수 Integer가 없습니다. 두 양식 모두의 메타데이터에 Any가 포함되어 있지만 입력 양식은 Unit를 반환합니다.

SUB Main()
    # 항목은 250 ms를 설정합니다.

    # 항목은 250 ms를 설정합니다.
    UO.DropDelay(250)
END SUB
```

**매개변수 및 실행 설명:**

- 항목은 250 ms를 설정합니다.

### 하단 테두리

```vb
# 하단 테두리
#
# 아이템 전송에 사용되는 GrabDelay runtime 지연을 읽거나 변경합니다.
#
# 현재 GrabDelay에 인수 Integer가 없습니다. 두 양식 모두의 메타데이터에 Any가 포함되어 있지만 입력 양식은 Unit를 반환합니다.

SUB Main()
    # 0은 50 ms로 제한되며 그 이후에는 이전 값이 복원됩니다.

    # 0은 50 ms로 제한되며 그 이후에는 이전 값이 복원됩니다.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**매개변수 및 실행 설명:**

- 0은 50 ms로 제한되며 그 이후에는 이전 값이 복원됩니다.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
