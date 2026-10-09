# UO.SetEvent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

캐릭터 상태 변화 모니터링을 활성화 또는 비활성화하고 일회성 또는 반복 반응을 선택할 수 있습니다. 예를 들어, 사망 후 남은 target를 한 번 취소하거나 체력 부족 경고를 받을 수 있습니다. 핸들러는 조건과 별도로 지정됩니다. 기본 스크립트는 UO.Wait를 계속 실행해야 합니다.

## 정확한 구문

```text
UO.SetEvent(name:Any, stateValue:Any) -> Unit
UO.SetEvent(name:Any, stateValue:Any, repeatOrHandler:Any) -> Unit
UO.SetEvent(nameValue:Any, stateValue:Any, repeatValue:Any, subNameValue:Any) -> Unit
```

## 매개변수

- `name` — ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer의 다섯 가지 이름 중 하나를 포함하는 문자열입니다. 대소문자는 중요하지 않습니다. 접두사 ev를 사용할 수 있습니다(예: evChangeMana). 가장자리 주변의 공백이 제거됩니다. 숫자로 된 이벤트 카탈로그는 없습니다. 임의의 이름은 새 이벤트를 생성하지 않습니다.
- `nameValue` — name와 동일한 이벤트 이름; 이는 선택적 값이 아닌 4개 인수 형식의 첫 번째 매개변수 이름입니다.
- `stateValue` — True/1는 감시 기능을 켜고, False/0는 구독을 취소합니다. 따옴표 없이 부울 값을 전달합니다. 숫자 변환에서는 0이 아닌 모든 정수에 관측치가 포함됩니다. 비활성화해도 이미 실행 중인 핸들러를 기다리거나 중지하지 않습니다.
- `repeatOrHandler` — 세 번째 주장에는 두 가지 목적이 있습니다. "OnManaChanged"와 같이 숫자가 아닌 비어 있지 않은 문자열은 자동 반복 핸들러를 지정합니다. Number/Boolean는 반복만 지정합니다. False/0 — 하나의 작업, True/1 — 반복; 이 양식에는 핸들러가 할당되지 않습니다. "1" 문자열도 숫자이며 프로시저의 이름이 아닙니다. 일회성 핸들러의 경우 4개의 인수를 사용하십시오.
- `repeatValue` — 4개의 인수가 있는 형식: False/0 — 처음 감지된 전환 후 구독을 삭제하고, True/1 — 다음 변경을 위해 그대로 둡니다. 핸들러를 찾을 수 없거나 관리자가 실행을 거부하면 일회성 구독도 취소됩니다. 이벤트 감지를 절차의 성공적인 완료와 혼동하지 마십시오.
- `subNameValue` — 문자열은 필수 인수가 없는 로드된 액세스 가능한 프로시저 SUB의 이름입니다(예: "OnHealthChanged"). 대괄호를 사용한 호출이 아닌 이름이 전달됩니다. stateValue=True인 빈/공백 문자열을 사용하면 핸들러 없이 관찰이 가능합니다. 비활성화하려면 stateValue=False를 전달합니다. 유효한 호환 접두사 "exec " 및 "_exec "가 제거되었습니다. 간단한 이름이 바람직합니다. 프로시저는 Private가 아닌 로드된 스크립트에 있어야 하며 테스트를 성공적으로 통과해야 합니다.

## 반환값

Unit - 값이 없습니다. VAR result = 없이 그리고 True/1와 비교하지 않고 별도의 회선으로 호출합니다. 등록을 완료해도 핸들러가 발견되었는지, 시작되었는지 또는 서버가 조치를 취했는지는 확인되지 않습니다. 이벤트에 프로시저 이름이 없으면 호출이 발생하지 않습니다.

## 동작

- 두 가지 인수: False는 이벤트를 비활성화합니다. True를 사용하면 핸들러 없이 반복 가능한 관찰이 가능합니다. 이름이 일치하는 프로시저는 자동으로 대체되지 않습니다. 이 양식은 결과를 반환하지 않으며 HP/Mana/Dead 검사를 대체하지 않습니다.
- 세 가지 인수: 정수로 인식되지 않고 프로시저 이름으로 처리되며 반복을 포함하는 비어 있지 않은 문자열; 숫자 값/Boolean는 핸들러 없이 repeat를 지정합니다. 명확한 작업 시나리오를 위해서는 SUB 이름을 전달하거나 4개의 인수를 모두 사용하십시오.
- 네 개의 인수는 이벤트 이름, 활성화, 반복 및 핸들러를 명시적으로 지정합니다. 두 부울 매개변수는 모두 따옴표 없이 작성됩니다. FALSE/0 = one-shot: 핸들러가 끝난 후가 아니라 첫 번째 전환이 감지된 후 구독이 구독 취소됩니다.
- 하나의 이벤트를 다시 등록하면 이전 설정이 대체되고 현재 상태가 새로운 참조 지점으로 기억됩니다. 하나의 스크립트 내에서 하나의 정규화된 이름에 대한 SetEvent 및 SetEventProc 구독은 하나의 레코드를 사용하며 누적되지 않습니다.
- ChangeHitPoints는 현재 HP self를 이전 스냅샷과 비교합니다. 건강을 잃거나 회복할 때 모두 발동됩니다. ChangeMana 및 ChangeStamina는 양방향에서 유사하게 반응합니다. 단순히 데미지나 마나 소모, 피로도가 아닙니다.
- Death는 살아있는 상태에서 죽은 상태로 전환될 때 트리거됩니다. 이미 죽은 캐릭터를 등록해도 핸들러가 즉시 호출되지는 않습니다. 부활 후 다시 죽으면 다시 발생할 수 있습니다.
- SeeNewPlayer는 0 및 self를 제외하고 로드된 mobiles 세트를 비교합니다. 이름은 실제 플레이어를 테스트한다는 의미가 아닙니다. 여기에는 NPC 및 생물이 포함됩니다. 검사당 하나 이상의 새로운 serial가 한 번의 시작 시도를 유발합니다. 로드된 세트에서 출발한 mobile가 돌아오는 것도 새로운 모습이라고 볼 수 있습니다. ID는 핸들러에 전달되지 않습니다. 필요한 객체는 별도로 찾아야 합니다.
- UO.Wait는 대기 시간을 최대 25 ms 간격으로 나누고 각 간격 후에 이벤트를 확인합니다. Wait(0)도 검사를 수행합니다. 이는 모든 네트워크 패킷을 가로채는 것이 아니라 사용 가능한 상태를 폴링하는 것입니다. 즉, 검사 간 빠른 변경 및 반환이 누락될 수 있습니다. UO.Wait가 없는 계산 사이클이나 Main가 완료된 후에는 지속적인 모니터링이 없습니다.
- 핸들러는 대기 중인 Main와 별도로 프로시저 관리자를 통해 시작됩니다. 동기식으로 완료되거나 로컬 VAR를 공유할 것이라고 기대하지 마십시오. 이미 실행 중인 프로시저를 다시 시작하고 프로시저 중복을 금지하도록 프로시저를 설정하면 실행이 차단될 수 있습니다. 핸들러를 짧게 유지하세요. 병렬 프로시저 금지가 활성화되면 메인 루프에서 직접 상태를 확인하세요.
- 구독은 실행 중인 스크립트의 인스턴스를 나타냅니다. 이를 만든 Main에서 실행합니다. 별도로 시작된 핸들러 내에서 동일한 이름의 명령은 자체 구독을 변경합니다. 등록을 취소해도 이미 실행 중인 핸들러는 중지되지 않습니다. 정상적인 출력이나 처리 가능한 오류에는 TRY/FINALLY를 사용하세요. 강제 중지도 이 스크립트의 추가 폴링을 중지합니다.
- 알 수 없는 비어 있지 않은 이벤트 이름은 등록 시 시스템 메시지와 함께 거부됩니다. 빈 이름은 아무 일도 하지 않습니다. 핸들러의 존재 여부는 트리거될 때만 확인됩니다. SubExists를 통해 이름에 오류가 있는지 미리 감지하고 IDE에서 스크립트를 확인하는 것이 좋습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. SetEvent

이름을 정규화하고 CaptureLegacyEventSnapshot를 통해 초기 스냅샷을 저장합니다.

지원되지 않는 이벤트는 활성 상태로 유지되지 않습니다. 새 처리기가 이 이름에 대한 이전 처리기를 대체합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 2. CaptureLegacyEventSnapshot

HP, mana, stamina, dead를 읽고 self 및 0를 제외하고 mobiles를 로드합니다.

후속 변경 사항을 감지하기 위해 초기 값을 생성합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 3. WaitWithEvents

대기를 최대 25 ms 간격으로 나눕니다. 각 통화 후 DispatchLegacyEvents; zero wait도 검사를 수행합니다.

스크립트는 클라이언트에게 상태를 업데이트하고 취소를 처리하는 기능을 제공합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 4. DispatchLegacyEvents

새 이미지를 이전 이미지와 비교합니다. 새로운 mobiles 그룹의 경우 하나의 새로운 serial로 충분합니다. 스냅샷을 업데이트하고 프로시저가 있는지 확인합니다.

변경 사항이 감지되면 bridge.Exec(handler)를 호출합니다. 이벤트 매개변수가 전달되지 않습니다. 정기 구독이 남아있습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 5. Exec

로드된 프로시저를 찾아서 관리자에게 전달합니다.

프로시저를 찾을 수 없으면 실행이 발생하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 6. RunProcedure

가용성, 옵션, 취소 및 동시 실행 제한을 확인합니다.

비동기식 실행; Unit는 핸들러가 완료되었는지 확인하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

2개 및 3개의 인수가 있는 양식은 SetEvent(name, state, repeat, handler)로 축소됩니다. 아래 예제에는 모든 처리기가 포함되어 있으며 종료 시 구독이 비활성화됩니다.


## 예제

### 사망 후 미완성 target를 한 번 취소하세요.

```vb
SUB OnFirstDeath()
    # 핸들러는 별도로 실행되며 인수를 받지 않습니다.
    IF UO.Targeting() THEN
        UO.CancelTarget()
        UO.Print("Death detected: active targeting cancelled")
    ELSE
        UO.Print("Death detected: no active target")
    END IF
END SUB

SUB Main()
    # True - 활성화; False - 첫 번째 변경 사항만 살아 있음 -> 죽었습니다.
    UO.SetEvent("Death", True, False, "OnFirstDeath")
    TRY
        UO.Wait(8000)
    FINALLY
        # 사망이 없는 경우에도 유용합니다. 구독을 활성 상태로 두지 않습니다.
        UO.SetEvent("Death", False)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- 관찰은 8초 동안 지속됩니다. Death는 이미 죽은 캐릭터에 대한 핸들러를 즉시 호출하지 않습니다. 이 예에서는 부활 후 두 번째 사망 이벤트가 더 이상 처리되지 않습니다.
- 핸들러는 실행 시 대상의 활성 커서를 확인한 다음 CancelTarget를 호출합니다. 이 예에서는 활성 커서가 없는 준비된 큐가 취소되지 않습니다. 스크립트는 캐릭터를 부활시키지 않고 모든 스크립트를 중지하지 않으며 Main를 종료하지 않습니다. 대상을 활성 상태로 유지하려면 예제를 실행하지 마세요.

### 반복되는 체력 경고: 약어

```vb
SUB OnFatigue()
    # 이벤트는 모든 변화를 의미하며 IF는 낮은 값을 선택합니다.
    VAR staminaNow = UO.Stamina()
    IF staminaNow < 10 THEN
        UO.Print("Stamina is " + CStr(staminaNow) + ": consider resting")
    END IF
END SUB

SUB Main()
    # 세 번째 인수의 문자열은 SUB를 지정합니다. 반복이 활성화되었습니다.
    UO.SetEvent("evChangeStamina", True, "OnFatigue")
    TRY
        FOR tick = 1 TO 24
            UO.Wait(250)
        NEXT
    FINALLY
        # evChangeStamina 및 ChangeStamina는 하나의 정규화된 이름입니다.
        UO.SetEvent("ChangeStamina", False)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- 24 × 250 ms - 6초. 10는 추가 인수 SetEvent가 아니라 핸들러의 임계값입니다. 내구성 증가는 핸들러로 인해 발생하지만 10의 값을 사용하면 메시지가 표시되지 않습니다.
- True, "OnFatigue"는 True, True와 다릅니다. 후자의 옵션은 절차 없이 반복을 지정합니다. 스크립트는 내구성을 높이거나 서버 속도를 변경하지 않습니다.

### 구독을 누적하지 않고 Mana 핸들러 전환

```vb
SUB OnManaLog()
    UO.Print("Mana now: " + CStr(UO.Mana()))
END SUB

SUB OnLowMana()
    # 두 번째 단계에서는 낮은 값에 대해서만 경고합니다.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: check the cost before casting")
    END IF
END SUB

SUB Main()
    UO.SetEvent("ChangeMana", True, True, "OnManaLog")
    TRY
        UO.Wait(2000)
        # 핸들러를 교체하십시오. OnManaLog가 더 이상 시작되지 않습니다.
        UO.SetEvent("ChangeMana", True, True, "OnLowMana")
        UO.Wait(3000)
    FINALLY
        UO.SetEvent("ChangeMana", False)
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- 처음 2초 동안 감지된 각 변경 사항은 OnManaLog를 트리거합니다. 다음 3초 동안은 OnLowMana가 사용됩니다. 두 번째 핸들러를 등록한다고 해서 자체적으로 트리거되는 것은 아닙니다.
- 교체는 이미 실행 중인 이전 프로시저를 중단하지 않습니다. 이러한 짧은 핸들러는 지역 변수 Main를 사용하지 않습니다. 절차 부과가 금지된 경우 관리자는 실행을 거부할 수 있습니다. 이 모드의 경우 Main에서 직접 Mana를 확인하세요.

---

[ru](API-UO-SetEvent) · [en](API-UO-SetEvent-en) · [uk](API-UO-SetEvent-uk) · [de](API-UO-SetEvent-de) · [fr](API-UO-SetEvent-fr) · [it](API-UO-SetEvent-it) · [es](API-UO-SetEvent-es) · [zh-tw](API-UO-SetEvent-zh-tw) · [ja](API-UO-SetEvent-ja) · [ko](API-UO-SetEvent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
