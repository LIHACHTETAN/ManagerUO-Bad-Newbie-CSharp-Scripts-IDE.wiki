# UO.TicksSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

저장된 마크 TicksSkill를 읽습니다.

## 정확한 구문

```text
UO.TicksSkill() -> Integer
```

## 매개변수

매개변수가 없습니다.

## 반환값

Integer — runtime 시작 부분부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 마크가 아직 설정되지 않았거나 이벤트가 처음 10분의 1초에 발생했습니다. 밀리초나 달력 시간이 아닙니다.

## 동작

- ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.
- UO.Timer() - 마크는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 runtime 간에 비교되지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. TicksSkill

저장된 마크 TicksSkill를 읽습니다.

ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `TicksSkill`.

#### 2. Timer

ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

Integer — runtime 시작 부분부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 마크가 아직 설정되지 않았거나 이벤트가 처음 10분의 1초에 발생했습니다. 밀리초나 달력 시간이 아닙니다.

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `Timer`.

UO.Timer() - 마크는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 runtime 간에 비교되지 않습니다.


## 예제

### 직접 통화

```vb
# 직접 통화
#
# 저장된 마크 TicksSkill를 읽습니다.
#
# Integer — runtime 시작 부분부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 아직 표시되지 않음
# 설정 또는 이벤트가 처음 10분의 1초에 발생했습니다. 이것은 밀리초도 아니고 달력도 아닙니다
# 시간.

Sub Main()
    # 저장된 마크 TicksSkill를 읽습니다.

    # 저장된 마크 TicksSkill를 읽습니다.
    Dim stamp = UO.TicksSkill()
    UO.Print(stamp)
End Sub
```

**매개변수 및 실행 설명:**

- 저장된 마크 TicksSkill를 읽습니다.

### 명시적 옵션

```vb
# 명시적 옵션
#
# 저장된 마크 TicksSkill를 읽습니다.
#
# Integer — runtime 시작 부분부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 아직 표시되지 않음
# 설정 또는 이벤트가 처음 10분의 1초에 발생했습니다. 이것은 밀리초도 아니고 달력도 아닙니다
# 시간.

Sub Main()
    # ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 그렇지 않다
    # 모든 수동/서버 작업을 자동으로 모니터링합니다. 명령 자체는 표시를 변경하지 않습니다.

    # ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.
    Dim stamp = UO.TicksSkill()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**매개변수 및 실행 설명:**

- ticksSkill 필드를 반환합니다. 이는 성공적으로 승인된 UseSkill/UseSkillAtTarget에 의해 업데이트됩니다. 모든 수동/서버 활동을 자동으로 관찰하는 것은 아닙니다. 명령 자체는 표시를 변경하지 않습니다.

### 완전한 도우미 기능

```vb
# 완전한 도우미 기능
#
# 저장된 마크 TicksSkill를 읽습니다.
#
# Integer — runtime 시작 부분부터 10분의 1초 안에 UO.Timer를 표시합니다. 0 - 아직 표시되지 않음
# 설정 또는 이벤트가 처음 10분의 1초에 발생했습니다. 이것은 밀리초도 아니고 달력도 아닙니다
# 시간.

Sub Main()
    # UO.Timer() - 마크는 10분의 1초 단위로 나이를 계산합니다. 다른 runtime 사이에는 표시가 없습니다.
    # 비교됩니다.

    # UO.Timer() - 마크는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 runtime 간에 비교되지 않습니다.
    Dim before = UO.TicksSkill()
    UO.Wait(250)
    Dim after = UO.TicksSkill()
    UO.Print(before = after)
End Sub
```

**매개변수 및 실행 설명:**

- UO.Timer() - 마크는 10분의 1초 단위로 나이를 계산합니다. 마크는 서로 다른 runtime 간에 비교되지 않습니다.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-TicksSkill) · [en](API-UO-TicksSkill-en) · [uk](API-UO-TicksSkill-uk) · [de](API-UO-TicksSkill-de) · [fr](API-UO-TicksSkill-fr) · [it](API-UO-TicksSkill-it) · [es](API-UO-TicksSkill-es) · [zh-tw](API-UO-TicksSkill-zh-tw) · [ja](API-UO-TicksSkill-ja) · [ko](API-UO-TicksSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
