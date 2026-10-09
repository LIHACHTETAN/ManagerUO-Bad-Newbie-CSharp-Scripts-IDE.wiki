# UO.SetEventProc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

관찰된 상태가 변경될 때 클라이언트가 실행할 절차를 할당합니다. 예를 들어 체력이 손실되거나 마나가 변경되거나 새로운 mobile가 나타나는 경우입니다. 메인 사이클에서 반응을 분리할 수 있습니다. 등록 자체는 아무 것도 트리거하지 않습니다. 엔진이 상태를 비교하려면 기본 스크립트가 UO.Wait를 계속 실행해야 합니다.

## 정확한 구문

```text
UO.SetEventProc(Eventname:Any, Procname:Any) -> Unit
```

## 매개변수

- `Eventname` — ChangeHitPoints, ChangeMana, ChangeStamina, Death, SeeNewPlayer의 다섯 가지 이름 중 하나를 포함하는 문자열입니다. 대소문자는 중요하지 않습니다. 접두사 ev를 사용할 수 있습니다(예: evChangeMana). 가장자리 주변의 공백이 제거됩니다. 숫자로 된 이벤트 카탈로그는 없습니다. 임의의 이름은 새 이벤트를 생성하지 않습니다.
- `Procname` — 문자열은 필수 인수가 없는 로드된 액세스 가능한 프로시저 SUB의 이름입니다(예: "OnHealthChanged"). 대괄호를 사용한 호출이 아닌 이름이 전달됩니다. 빈/공백 줄은 이 구독을 취소합니다. 유효한 호환 접두사 "exec " 및 "_exec "가 제거되었습니다. 간단한 이름이 바람직합니다. 프로시저는 Private가 아닌 로드된 스크립트에 있어야 하며 테스트를 성공적으로 통과해야 합니다.

## 반환값

Unit - 값이 없습니다. VAR result = 없이 그리고 True/1와 비교하지 않고 별도의 회선으로 호출합니다. 등록을 완료해도 핸들러가 발견되었는지, 시작되었는지 또는 서버가 조치를 취했는지는 확인되지 않습니다. 이벤트에 프로시저 이름이 없으면 호출이 발생하지 않습니다.

## 동작

- 두 인수가 모두 필요합니다. 구독이 반복됩니다. 새로 감지된 변경 사항으로 인해 새로운 실행 시도가 발생합니다. 하나의 실행 스크립트에서는 하나의 정규화된 이벤트 이름에 하나의 핸들러가 할당됩니다. 재등록하면 이를 대체하고 초기 스냅샷을 업데이트합니다. SetEventProc(event, "")는 동일한 스크립트에서 구독을 취소합니다. 일회성 반응의 경우 SetEvent(event, True, False, "Handler")를 사용합니다.
- ChangeHitPoints는 현재 HP self를 이전 스냅샷과 비교합니다. 건강을 잃거나 회복할 때 모두 발동됩니다. ChangeMana 및 ChangeStamina는 양방향에서 유사하게 반응합니다. 단순히 데미지나 마나 소모, 피로도가 아닙니다.
- Death는 살아있는 상태에서 죽은 상태로 전환될 때 트리거됩니다. 이미 죽은 캐릭터를 등록해도 핸들러가 즉시 호출되지는 않습니다. 부활 후 다시 죽으면 다시 발생할 수 있습니다.
- SeeNewPlayer는 0 및 self를 제외하고 로드된 mobiles 세트를 비교합니다. 이름은 실제 플레이어를 테스트한다는 의미가 아닙니다. 여기에는 NPC 및 생물이 포함됩니다. 검사당 하나 이상의 새로운 serial가 한 번의 시작 시도를 유발합니다. 로드된 세트에서 출발한 mobile가 돌아오는 것도 새로운 모습이라고 볼 수 있습니다. ID는 핸들러에 전달되지 않습니다. 필요한 객체는 별도로 찾아야 합니다.
- UO.Wait는 대기 시간을 최대 25 ms 간격으로 나누고 각 간격 후에 이벤트를 확인합니다. Wait(0)도 검사를 수행합니다. 이는 모든 네트워크 패킷을 가로채는 것이 아니라 사용 가능한 상태를 폴링하는 것입니다. 즉, 검사 간 빠른 변경 및 반환이 누락될 수 있습니다. UO.Wait가 없는 계산 사이클이나 Main가 완료된 후에는 지속적인 모니터링이 없습니다.
- 핸들러는 대기 중인 Main와 별도로 프로시저 관리자를 통해 시작됩니다. 동기식으로 완료되거나 로컬 VAR를 공유할 것이라고 기대하지 마십시오. 이미 실행 중인 프로시저를 다시 시작하고 프로시저 중복을 금지하도록 프로시저를 설정하면 실행이 차단될 수 있습니다. 핸들러를 짧게 유지하세요. 병렬 프로시저 금지가 활성화되면 메인 루프에서 직접 상태를 확인하세요.
- 구독은 실행 중인 스크립트의 인스턴스를 나타냅니다. 이를 만든 Main에서 실행합니다. 별도로 시작된 핸들러 내에서 동일한 이름의 명령은 자체 구독을 변경합니다. 등록을 취소해도 이미 실행 중인 핸들러는 중지되지 않습니다. 정상적인 출력이나 처리 가능한 오류에는 TRY/FINALLY를 사용하세요. 강제 중지도 이 스크립트의 추가 폴링을 중지합니다.
- 알 수 없는 비어 있지 않은 이벤트 이름은 등록 시 시스템 메시지와 함께 거부됩니다. 빈 이름은 아무 일도 하지 않습니다. 핸들러의 존재 여부는 트리거될 때만 확인됩니다. SubExists를 통해 이름에 오류가 있는지 미리 감지하고 IDE에서 스크립트를 확인하는 것이 좋습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

빈 Procname는 SetEvent를 통해 트립을 발생시킵니다. 비어 있지 않으면 반복 구독이 활성화됩니다.

Unit를 반환하고 등록 중에 핸들러를 호출하지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetEvent

이름을 정규화하고 CaptureLegacyEventSnapshot를 통해 초기 스냅샷을 저장합니다.

지원되지 않는 이벤트는 활성 상태로 유지되지 않습니다. 새 처리기가 이 이름에 대한 이전 처리기를 대체합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SetEvent`.

#### 3. CaptureLegacyEventSnapshot

HP, mana, stamina, dead를 읽고 self 및 0를 제외하고 mobiles를 로드합니다.

후속 변경 사항을 감지하기 위해 초기 값을 생성합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CaptureLegacyEventSnapshot`.

#### 4. WaitWithEvents

대기를 최대 25 ms 간격으로 나눕니다. 각 통화 후 DispatchLegacyEvents; zero wait도 검사를 수행합니다.

스크립트는 클라이언트에게 상태를 업데이트하고 취소를 처리하는 기능을 제공합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitWithEvents`.

#### 5. DispatchLegacyEvents

새 이미지를 이전 이미지와 비교합니다. 새로운 mobiles 그룹의 경우 하나의 새로운 serial로 충분합니다. 스냅샷을 업데이트하고 프로시저가 있는지 확인합니다.

변경 사항이 감지되면 bridge.Exec(handler)를 호출합니다. 이벤트 매개변수가 전달되지 않습니다. 정기 구독이 남아있습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `DispatchLegacyEvents`.

#### 6. Exec

로드된 프로시저를 찾아서 관리자에게 전달합니다.

프로시저를 찾을 수 없으면 실행이 발생하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Exec`.

#### 7. RunProcedure

가용성, 옵션, 취소 및 동시 실행 제한을 확인합니다.

비동기식 실행; Unit는 핸들러가 완료되었는지 확인하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `RunProcedure`.

다음은 핸들러의 전체 본문, 관찰 시간 및 정리가 포함된 독립 실행형 스크립트입니다. 하나의 전체 예시를 업로드하세요. 핸들러는 프로시저 목록 IDE에 표시되어야 합니다.


## 예제

### 10 초 동안 상태 변화 모니터링

```vb
SUB OnHealthChanged()
    # 별도로 수행됩니다. HP를 다시 읽으면 인수가 수신되지 않습니다.
    VAR hp = UO.HP()
    IF hp < 40 THEN
        UO.Print("Low health: " + CStr(hp) + ". Check healing or retreat.")
    ELSE
        UO.Print("Health changed: " + CStr(hp))
    END IF
END SUB

SUB Main()
    # 핸들러의 40는 이벤트 매개변수가 아니라 우리가 선택한 임계값입니다.
    UO.SetEventProc("ChangeHitPoints", "OnHealthChanged")
    TRY
        # 40 * 250 ms = 10 관측 초.
        FOR tick = 1 TO 40
            UO.Wait(250)
        NEXT
    FINALLY
        UO.SetEventProc("ChangeHitPoints", "")
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- ChangeHitPoints는 자신의 캐릭터 HP를 시청합니다. OnHealthChanged - 동일한 업로드 파일에서 Main 아래/위의 이름 SUB입니다. UO.Wait는 이벤트를 제공합니다. 두 번째 인수가 비어 있으면 반복이 비활성화됩니다.
- 핸들러는 경고만 하고 자동으로 치료를 선택하지 않습니다. HP 60 → 50 → 70를 변경하면 두 가지 반응이 수행됩니다. 이것은 히트 카운터가 아닙니다.

### 준비하는 동안 마나와 체력을 모니터링하세요

```vb
SUB OnManaChanged()
    # 스크립트 자체의 임계값은 캐스팅 가능성을 보장하지 않습니다.
    IF UO.Mana() < 20 THEN
        UO.Print("Mana below 20: postpone expensive spells")
    END IF
END SUB

SUB OnStaminaChanged()
    IF UO.Stamina() < 10 THEN
        UO.Print("Stamina below 10: consider a movement break")
    END IF
END SUB

SUB Main()
    UO.SetEventProc("evChangeMana", "OnManaChanged")
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged")
    TRY
        FOR tick = 1 TO 20
            UO.Wait(250)
        NEXT
    FINALLY
        # 동일한 Main에서 두 구독을 모두 제거합니다.
        UO.SetEventProc("ChangeMana", "")
        UO.SetEventProc("ChangeStamina", "")
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- evChangeMana 및 ChangeMana는 하나의 이벤트입니다. 동일한 이름의 두 핸들러가 아닌 두 개의 독립적인 구독과 두 개의 서로 다른 핸들러가 있습니다. 임계값 20 및 10를 변경할 수 있습니다.
- 대기 시간은 5초 동안 지속됩니다. 리소스 복구도 감지되지만 값이 이미 임계값을 초과하면 IF는 경고를 발행하지 않습니다.

### 새로운 mobiles를 확인하고 모니터링을 끄세요.

```vb
SUB OnMobileAppeared()
    # 이것은 반드시 플레이어일 필요도 없고 반드시 상대일 필요도 없습니다.
    # 현재 목록을 얻습니다. 그것은 단지 새로운 것들의 목록이 아닙니다.
    VAR mobiles = UO.GetMobiles()
    UO.Print("Loaded mobiles now: " + CStr(GetArrayLength(mobiles)))
END SUB

SUB Main()
    UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared")
    TRY
        UO.Wait(5000)
    FINALLY
        UO.SetEventProc("SeeNewPlayer", "")
    END TRY
    # 잠시 더 기다립니다. 이 구독은 더 이상 핸들러를 실행하지 않습니다.
    UO.Wait(1000)
END SUB
```

**매개변수 및 실행 설명:**

- SeeNewPlayer는 NPC를 포함하여 로드된 세트 mobiles에서 serial의 발생을 감지합니다. 한 번에 다섯 마리의 생물을 로드한다고 해서 다섯 마리의 소환이 보장되는 것은 아닙니다.
- GetMobiles() - 이벤트에서 ID가 아닌 현재 세트를 별도로 읽습니다. 적을 선택하려면 명시적인 조건이 필요합니다. 이 예는 의도적으로 누군가를 공격하지 않습니다.

---

[ru](API-UO-SetEventProc) · [en](API-UO-SetEventProc-en) · [uk](API-UO-SetEventProc-uk) · [de](API-UO-SetEventProc-de) · [fr](API-UO-SetEventProc-fr) · [it](API-UO-SetEventProc-it) · [es](API-UO-SetEventProc-es) · [zh-tw](API-UO-SetEventProc-zh-tw) · [ja](API-UO-SetEventProc-ja) · [ko](API-UO-SetEventProc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
