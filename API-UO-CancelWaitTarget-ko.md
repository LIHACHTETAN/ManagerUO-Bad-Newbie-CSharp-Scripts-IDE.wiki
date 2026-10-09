# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

준비된 십자선 반응을 지웁니다.

## 정확한 구문

```text
UO.CancelWaitTarget() -> Unit
```

## 매개변수

매개변수가 없습니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.

## 동작

- 이미 서버에 전송된 응답은 회수되지 않습니다.
- 열린 커서는 활성 상태로 유지됩니다. 나중에 수동으로 처리할 수 있습니다.
- 대기열은 클라이언트에 공통적입니다. 대기열 삭제는 모든 절차의 준비된 응답에 적용됩니다.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

준비된 십자선 반응을 지웁니다. 이 단계에서는 `CancelWaitTarget`가 호출됩니다. 이미 서버에 전송된 응답은 회수되지 않습니다. 열린 커서는 활성 상태로 유지됩니다. 나중에 수동으로 처리할 수 있습니다. 대기열은 클라이언트에 공통적입니다. 대기열 삭제는 모든 절차의 준비된 응답에 적용됩니다.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

`CancelWaitTarget` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `CancelWaitTarget`.

외부 명령의 결과: Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터 Any는 실제 결과 Unit를 변경하지 않습니다.


## 예제

### 프렙 제거

```vb
# 프렙 제거
#
# 준비된 십자선 반응을 지웁니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 논쟁이 없습니다.
    # self에 대해 보류 중인 응답이 삭제됩니다.

    # 논쟁이 없습니다.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**매개변수 및 실행 설명:**

- 논쟁이 없습니다.
- self에 대해 보류 중인 응답이 삭제됩니다.

### 이전에 준비한 포인트 교체

```vb
# 이전에 준비한 포인트 교체
#
# 준비된 십자선 반응을 지웁니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # 1445/1690/0는 세계의 새로운 지점의 예입니다.
    # 새로운 목표를 설정하기 전에 이전 답변이 제거됩니다.

    # 1445/1690/0는 세계의 새로운 지점의 예입니다.
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**매개변수 및 실행 설명:**

- 1445/1690/0는 세계의 새로운 지점의 예입니다.
- 새로운 목표를 설정하기 전에 이전 답변이 제거됩니다.

### 시간 초과 후 거부

```vb
# 시간 초과 후 거부
#
# 준비된 십자선 반응을 지웁니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false, serial 또는 type로 사용하지 마십시오. 호환 가능한 형식의 메타데이터
# Any는 실제 결과 Unit를 변경하지 않습니다.

SUB Main()
    # WAIT=1000 ms는 이 예의 제한 사항입니다.
    # 스킬 성공 여부가 아닌 남은 대기열을 확인합니다. 서버 십자선이 없으면 다음 외부 명령은 이전 응답을 수신하지 않습니다.

    # WAIT=1000 ms는 이 예의 제한 사항입니다.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- WAIT=1000 ms는 이 예의 제한 사항입니다.
- 스킬 성공 여부가 아닌 남은 대기열을 확인합니다. 서버 십자선이 없으면 다음 외부 명령은 이전 응답을 수신하지 않습니다.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
