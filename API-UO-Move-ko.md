# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.

## 정확한 구문

```text
UO.Move() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer 1 - Pathfinder가 활성화되었거나 단계가 캐릭터 애니메이션 대기열에 남아 있습니다. 0 - 둘 다 없거나 문자가 로드되지 않습니다. 이것은 걸음 수나 이전 목표 달성의 결과, 마우스를 쥐고 있다는 표시가 아닙니다.

논리 결과입니다: 1 = TRUE, 0 = FALSE. VAR result = command(...)로 저장한 뒤 IF result = TRUE THEN 또는 IF result = 1 THEN을 사용합니다. 부정 결과는 IF result = FALSE THEN 또는 IF result = 0 THEN입니다. TRUE/FALSE에 따옴표를 쓰지 않습니다. 한 번 호출하고 결과를 저장하세요. 다시 호출하면 동작을 반복하거나 바뀐 상태를 읽을 수 있습니다.

## 동작

- 이 명령은 상태만 읽습니다. 결과가 0이 아닌 경우 호환 타이머 TicksAnim가 업데이트됩니다. 마우스/키로 요청한 단계도 대기열에 남아 있는 동안 계산됩니다.
- 자동 경로를 중지하려면 MoverStop를 사용하십시오. MoveOff는 기타 키보드 단계를 제어합니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. Move

아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.

등록된 양식:
```text
UO.Move() -> Integer
```

이 명령은 상태만 읽습니다. 결과가 0이 아닌 경우 호환 타이머 TicksAnim가 업데이트됩니다. 마우스/키로 요청한 단계도 대기열에 남아 있는 동안 계산됩니다.

테스트된 조각 C#:
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Move`.

#### 2. Move

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

자동 경로를 중지하려면 MoverStop를 사용하십시오. MoveOff는 기타 키보드 단계를 제어합니다.

테스트된 조각 C#:
```csharp
public int Move() => IsMoving();
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `Move`.

Integer 1 - Pathfinder가 활성화되었거나 단계가 캐릭터 애니메이션 대기열에 남아 있습니다. 0 - 둘 다 없거나 문자가 로드되지 않습니다. 이것은 걸음 수나 이전 목표 달성의 결과, 마우스를 쥐고 있다는 표시가 아닙니다.


## 예제

### 상태 표시

```vb
# 상태 표시
#
# 아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.
#
# Integer 1 - Pathfinder가 활성화되었거나 단계가 캐릭터 애니메이션 대기열에 남아 있습니다. 0 - 둘 다
# 누락되었거나 캐릭터가 로드되지 않았습니다. 이는 단계 수나 이전 달성 결과가 아닙니다.
# 마우스를 쥐고 있는 흔적이 아니라 목표물입니다.

SUB Main()
    # 논쟁이 없습니다.
    # 0는 목표가 달성되었음을 증명하지 않습니다. 경로가 취소되었을 수 있습니다.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- 0는 목표가 달성되었음을 증명하지 않습니다. 경로가 취소되었을 수 있습니다.

### 정지 대기 시간 제한

```vb
# 정지 대기 시간 제한
#
# 아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.
#
# Integer 1 - Pathfinder가 활성화되었거나 단계가 캐릭터 애니메이션 대기열에 남아 있습니다. 0 - 둘 다
# 누락되었거나 캐릭터가 로드되지 않았습니다. 이는 단계 수나 이전 달성 결과가 아닙니다.
# 마우스를 쥐고 있는 흔적이 아니라 목표물입니다.

SUB Main()
    # 100는 50 ms가 5 초의 대략적인 제한을 설정할 때까지 기다립니다.
    # 이 확인을 수행한다고 해서 자체적으로 움직임이 시작되거나 중지되는 것은 아닙니다.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**매개변수 및 실행 설명:**

- 100는 50 ms가 5 초의 대략적인 제한을 설정할 때까지 기다립니다.
- 이 확인을 수행한다고 해서 자체적으로 움직임이 시작되거나 중지되는 것은 아닙니다.

### 활성 경로 중지

```vb
# 활성 경로 중지
#
# 아직 완료되지 않은 자동 루트나 캐릭터 단계가 있는지 읽어옵니다.
#
# Integer 1 - Pathfinder가 활성화되었거나 단계가 캐릭터 애니메이션 대기열에 남아 있습니다. 0 - 둘 다
# 누락되었거나 캐릭터가 로드되지 않았습니다. 이는 단계 수나 이전 달성 결과가 아닙니다.
# 마우스를 쥐고 있는 흔적이 아니라 목표물입니다.

SUB Main()
    # Move()는 활동을 확인하고, MoverStop()는 경로를 제거합니다.
    # 이미 전송된 패킷은 서버에서 계속 확인할 수 있습니다.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Move()는 활동을 확인하고, MoverStop()는 경로를 제거합니다.
- 이미 전송된 패킷은 서버에서 계속 확인할 수 있습니다.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
