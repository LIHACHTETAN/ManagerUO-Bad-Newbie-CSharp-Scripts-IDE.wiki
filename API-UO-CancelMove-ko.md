# UO.CancelMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

MoveOff를 통해 스크립트에 의한 추가 이동을 허용하지 않습니다.

## 정확한 구문

```text
UO.CancelMove() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- runtime/관리자를 MoveEnabled=false 상태로 만드는 MoveOff를 호출합니다. 다시 이동을 활성화하려면 MoveOn가 필요합니다. 이 명령은 이미 전송된 단계를 롤백하지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

MoveOff를 통해 스크립트에 의한 추가 이동을 허용하지 않습니다. runtime/관리자를 MoveEnabled=false 상태로 만드는 MoveOff를 호출합니다. 다시 이동하려면 MoveOn가 필요합니다. 이 명령은 이미 전송된 단계를 롤백하지 않습니다.

```csharp
case "cancelmove": MoveOff(); break;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. MoveOff

`MoveOff` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `EnableMove`가 호출됩니다.

```csharp
public void MoveOff() => bridge.EnableMove(false);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `MoveOff`.

#### 3. EnableMove

`EnableMove` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. `MoveEnabled`의 상태를 읽거나 변경합니다.

```csharp
public void EnableMove(bool enabled) => State.MoveEnabled = enabled;
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `EnableMove`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 움직임 거부

```vb
# 움직임 거부
#
# MoveOff를 통해 스크립트에 의한 추가 이동을 허용하지 않습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 다음 동작 명령은 꺼지는 해상도를 따릅니다.

    # 다음 동작 명령은 꺼지는 해상도를 따릅니다.
    UO.CancelMove()
END SUB
```

**매개변수 및 실행 설명:**

- 다음 동작 명령은 꺼지는 해상도를 따릅니다.

### 다시 이동 허용

```vb
# 다시 이동 허용
#
# MoveOff를 통해 스크립트에 의한 추가 이동을 허용하지 않습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # MoveOn는 해상도를 명확하게 복원합니다.

    # MoveOn는 해상도를 명확하게 복원합니다.
    UO.CancelMove()
    UO.MoveOn()
END SUB
```

**매개변수 및 실행 설명:**

- MoveOn는 해상도를 명확하게 복원합니다.

### 연결이 없을 때 보호 정지

```vb
# 연결이 없을 때 보호 정지
#
# MoveOff를 통해 스크립트에 의한 추가 이동을 허용하지 않습니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 연결이 끊어지면 후속 단계를 금지하는 조건으로 사용됩니다.

    # 연결이 끊어지면 후속 단계를 금지하는 조건으로 사용됩니다.
    IF NOT UO.Connected THEN
        UO.CancelMove()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 연결이 끊어지면 후속 단계를 금지하는 조건으로 사용됩니다.

---

[ru](API-UO-CancelMove) · [en](API-UO-CancelMove-en) · [uk](API-UO-CancelMove-uk) · [de](API-UO-CancelMove-de) · [fr](API-UO-CancelMove-fr) · [it](API-UO-CancelMove-it) · [es](API-UO-CancelMove-es) · [zh-tw](API-UO-CancelMove-zh-tw) · [ja](API-UO-CancelMove-ja) · [ko](API-UO-CancelMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
