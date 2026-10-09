# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

서버에 이름으로 스킬을 사용하도록 요청합니다. 정확히 하나의 매개변수: skillName. UO.UseSkill("Hiding")는 자신의 캐릭터를 숨기려고 합니다. 스킬에 타겟이 필요한 경우 게임 조준경으로 선택하거나 미리 별도의 WaitTargetObject 명령으로 선택하세요.

## 정확한 구문

```text
UO.UseSkill(skillName:String) -> Integer
```

## 매개변수

- `skillName` — 필수 줄은 "Hiding", "Anatomy", "Meditation" 등 스킬의 정확한 영어 이름입니다. 대소문자는 중요하지 않습니다. 공백과 밑줄은 자동으로 수정되지 않습니다. 스킬번호, serial, self, 거리, notoriety, maxZ 및 대기는 여기에 전송되지 않습니다. [모든 이름](Skill-Catalog).

## 반환값

Integer: 1/TRUE - 클라이언트가 요청을 수락했습니다. 0/FALSE - 알 수 없는 이름이거나 로컬 오류입니다. 이것은 스킬 성공, 스킬 성장, 스텔스의 징후가 아닙니다. 은밀하게 읽으려면 Hidden()를 읽으세요. IF UO.UseSkill("Hiding") THEN라고 쓰거나 1/TRUE와 비교할 수 있습니다. 누락되거나 추가된 인수는 호출 오류입니다.

## 동작

- 단일 형식: UO.UseSkill(skillName). 두 번째 또는 후속 매개변수는 없습니다. 검색, 대상 및 대기는 다른 명령으로 수행됩니다.
- Hiding 및 Meditation에서는 다른 개체를 선택할 필요가 없습니다. 그들을 위해 WaitTargetObject를 준비하지 마십시오. 남은 폭발은 다음 외부인의 시야에 반응할 수 있습니다.
- Anatomy는 스코프를 사용합니다. UseSkill("Anatomy")를 호출하고 마우스로 캐릭터를 선택합니다. 자동 응답의 경우 먼저 WaitTargetObject를 실행한 다음 UseSkill를 실행합니다. 이렇게 하면 서버의 빠른 응답을 놓치지 않습니다.
- UseSkill는 target 대기열을 생성하거나 지우지 않습니다. 응답을 준비한 경우 실패/시간 초과 시 CancelWaitTarget를 지웁니다. 동시에 다른 관찰 시나리오를 실행하지 마십시오.
- Poisoning, Provocation 및 기타 다단계 기술에는 추가 대상/도구에 대한 별도의 처리가 필요합니다. 미리 선택된 하나의 개체는 어떤 스킬도 완료하지 않습니다.
- 사전에 나온 이름은 도구 없이 사용하는 것을 보장하지 않습니다. 채굴에는 도구가 필요합니다. 주문은 Cast에 의해 시전됩니다. 규칙과 성공은 서버에 의해 결정됩니다.
- 수락된 요청은 TicksSkill를 업데이트합니다. 팀은 스텔스, 효과, 스킬 증가 또는 대기열 소비를 기대하지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ConvertSkillName

내장 사전에서 대소문자를 구분하지 않는 이름을 찾습니다.

숫자를 제목으로 변환하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

이름을 확인하고 bridge를 호출하고 승인 시 TicksSkill를 업데이트합니다.

문자를 검색하지 않으며 target를 변경하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

연결을 확인하고 GameActions.UseSkill 요청을 게임 스트림에 전달합니다.

수락한다고 해서 서버에서의 성공이 증명되는 것은 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

다음은 독립 실행형 시나리오입니다. UseSkill는 항상 이름만 받습니다.


## 예제

### Hiding를 통해 숨기기

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # 스킬 매개변수가 아닌 일시중지 예시입니다.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Hiding가 유일한 인수입니다. WAIT(1000)는 답변할 시간을 제공합니다. Hidden는 수신된 플래그를 읽습니다. UseSkill에서 1를 반환한다고 해서 탈출했다는 의미는 아닙니다.

### 별도로 준비된 타겟을 갖춘 Anatomy

```vb
SUB Main()
    # 먼저 게임 조준경을 이용하여 원하는 캐릭터를 선택하세요.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- Anatomy는 유일한 매개변수 UseSkill입니다. mobile는 WaitTargetObject를 나타냅니다. ASC는 범위 확인을 위해 hex 문자열 GetSerial를 숫자로 변환합니다. 1500 - 예에서 대기하는 데 걸리는 시간은 밀리초입니다. Finally는 ​​남은 대기열을 지웁니다. 게임에서 Anatomy 결과를 확인하세요.

### Meditation 및 모니터링 마나

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # 움직임이나 다른 활동으로 명상을 방해하지 마십시오.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Meditation는 대상 없이 호출됩니다. before는 동일한 마나를 저장하고, 2000는 관찰 기간을 저장합니다. 마나 증가에는 다른 이유가 있을 수 있습니다. 이것은 명상의 증거도 아니고 회복 속도가 고정되어 있다는 약속도 아닙니다.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
