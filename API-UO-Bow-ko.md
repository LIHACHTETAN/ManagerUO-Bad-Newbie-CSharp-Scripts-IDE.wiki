# UO.Bow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

bow 캐릭터의 액션을 GameActions.EmoteAction를 통해 전송합니다.

## 정확한 구문

```text
UO.Bow() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다.

## 동작

- 캐릭터의 애니메이션/액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션이 완료될 때까지 기다리지 않습니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

GameActions.EmoteAction를 통해 캐릭터 bow의 동작을 보냅니다. 이 단계에서는 `Bow`가 호출됩니다. 캐릭터의 애니메이션/액션입니다. 이 명령은 서버 확인을 반환하지 않으며 애니메이션이 완료될 때까지 기다리지 않습니다.

```csharp
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. Bow

`Bow` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void Bow() => Invoke(() => GameActions.EmoteAction("bow"));
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Bow`.

외부 명령의 결과: Unit - 반환 값이 없습니다.


## 예제

### 활

```vb
# 활
#
# bow 캐릭터의 액션을 GameActions.EmoteAction를 통해 전송합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 활 하나를 보내십시오.

    # 활 하나를 보내십시오.
    UO.Bow()
END SUB
```

**매개변수 및 실행 설명:**

- 활 하나를 보내십시오.

### 연결 시 인사

```vb
# 연결 시 인사
#
# bow 캐릭터의 액션을 GameActions.EmoteAction를 통해 전송합니다.
#
# Unit - 반환 값이 없습니다.

SUB Main()
    # 작업을 보내기 전에 연결을 확인하세요.

    # 작업을 보내기 전에 연결을 확인하세요.
    IF UO.Connected THEN
        UO.Bow()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 작업을 보내기 전에 연결을 확인하세요.

### 환영 절차

```vb
# 환영 절차
#
# bow 캐릭터의 액션을 GameActions.EmoteAction를 통해 전송합니다.
#
# Unit - 반환 값이 없습니다.

SUB Greet()
    # 애니메이션을 기다리지 않고 활 하나를 보냅니다.
    UO.Bow()
END SUB

SUB Main()
    # 완전히 선언된 프로시저는 동일한 작업을 전달합니다.

    Greet()
END SUB
```

**매개변수 및 실행 설명:**

- 완전히 선언된 프로시저는 동일한 작업을 전달합니다.

---

[ru](API-UO-Bow) · [en](API-UO-Bow-en) · [uk](API-UO-Bow-uk) · [de](API-UO-Bow-de) · [fr](API-UO-Bow-fr) · [it](API-UO-Bow-it) · [es](API-UO-Bow-es) · [zh-tw](API-UO-Bow-zh-tw) · [ja](API-UO-Bow-ja) · [ko](API-UO-Bow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
