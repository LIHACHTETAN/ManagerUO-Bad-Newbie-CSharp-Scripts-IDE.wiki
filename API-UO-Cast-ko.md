# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이름으로 주문의 사용을 요청합니다. 정확히 하나의 매개변수: spellName(예: UO.Cast("Heal")). 대상은 별도로 선택됩니다. 마우스를 사용하여 나타나는 십자선을 사용하거나 Cast 앞의 WaitTargetObject를 통해 선택됩니다. 요청을 수락한다고 해서 성공적인 효과가 확인되는 것은 아닙니다.

## 정확한 구문

```text
UO.Cast(spellName:String) -> Integer
```

## 매개변수

- `spellName` — 필수 라인은 따옴표 안에 있는 주문의 영어 이름입니다: "Heal", "Cure", "Greater Heal". 이름은 인터페이스와 함께 번역되지 않습니다. 사전은 내장된 별칭과 철자 단어도 인식합니다. 문자열 "29", target, 거리, notoriety, maxZ 및 대기를 포함하는 숫자 ID는 Cast의 매개변수가 아닙니다. [모든 이름 및 학교](Spell-Catalog).

## 반환값

Integer: 1/TRUE - 클라이언트가 요청을 수락했습니다. 0/FALSE - 이름이 인식되지 않거나 요청이 로컬에서 거부되었습니다. IF UO.Cast("Heal") THEN라고 쓰거나 1/TRUE와 비교할 수 있습니다. 이는 ID 주문이나 치유/손상 증거가 아닙니다. 누락되거나 추가된 인수로 인해 오류가 발생합니다. 이 명령은 주문의 조준 및 완료를 기대하지 않습니다.

## 동작

- 단일 형식: UO.Cast(spellName). 두 번째 또는 후속 인수가 없습니다. 대상 검색, 응답 준비, 대기, 삭제는 별도의 명령으로 수행됩니다.
- 수동으로 선택하려면 이전 CancelWaitTarget 대기열을 지우고 Cast를 호출한 다음 십자선으로 원하는 개체를 클릭하세요. Cast 자체는 대기열을 지우지 않습니다. 스크립트가 미리 대기열을 준비했을 수도 있습니다.
- 자동 대상의 경우 먼저 WaitTargetObject(serial/alias)를 호출한 다음 Cast(name)를 호출합니다. 이 명령을 사용하면 서버의 빠른 조준에 대응할 수 있습니다. 범위가 없는 주문의 경우 답변을 준비하지 마세요.
- 서버는 주문의 가용성, 자원, 유효한 대상, 범위 및 효과를 결정합니다. 긍정적인 결과는 해당 요청이 현지에서 수락되었음을 확인하는 것입니다.
- 서버에 장애가 발생하면 준비된 대기열이 무인 상태로 유지될 수 있습니다. 제한된 대기 또는 로컬 오류가 발생한 후에는 CancelWaitTarget를 제거하십시오. target와 동시에 다른 스크립트를 실행하지 마십시오.
- 수락된 요청은 TicksSpell를 업데이트합니다. Cast는 HP의 애니메이션, 치유 또는 수정을 기다리지 않습니다. 카탈로그 ID는 내부 프로토콜을 설명하지만 인수의 이름을 대체하지는 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. Cast

이름 대신 숫자 지정을 거부하고 CastCore를 호출합니다.

1/0를 반환합니다. 매개변수 target가 등록되지 않았습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

클라이언트 도서 및 내장 사전 전체에서 이름/별칭을 확인합니다.

송신 시에는 내부 ID가 사용됩니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

bridge.Cast를 호출하고 수락 시 TicksSpell를 업데이트합니다.

대상의 대기열은 변경되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

ID, 연결 및 사망을 확인하고 CastSpell를 게임 스트림으로 전송합니다.

요청을 수락한다고 해서 효과가 확인되는 것은 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

아래 CastAtObject는 완전한 사용자 정의 기능입니다. 여기에는 자체 매개변수가 있으며 UO.Cast는 내부에 하나의 이름만 가져옵니다.


## 예제

### Cure: 마우스로 대상 선택

```vb
SUB Main()
    # Cure는 Cast에 대한 유일한 인수입니다. 실행 후 게임 조준경이 있는 캐릭터를 선택하세요. 서버 장애 및 게임 결과를 확인해보세요.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- Cure는 Cast에 대한 유일한 인수입니다. 실행 후 게임 조준경이 있는 캐릭터를 선택하세요. 서버 장애 및 게임 결과를 확인해보세요.

### Heal: 자신을 위한 별도의 대상

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # 대상은 캐스트 요청 전에 다른 명령으로 설정됩니다.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**매개변수 및 실행 설명:**

- self — 인수 WaitTargetObject; Heal는 Cast의 유일한 인수입니다. 3000 - 이 예의 범위는 3초이며 치료 완료를 보장하지는 않습니다. Finally는 실패하더라도 남은 응답을 삭제합니다.

### 선택한 동맹에 대한 전체 기능

```vb
SUB Main()
    # 먼저, 치료할 캐릭터를 선택하세요.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**매개변수 및 실행 설명:**

- spellName, target, cleanupDelayMs - UO.Cast를 오버로드하지 않는 CastAtObject 함수의 매개변수입니다. 내부적으로 Cast는 spellName만 허용합니다. ASC는 ​​문자열 ID를 숫자로 변환합니다. 4000 - 대기열 삭제 지연. TRUE는 치료의 성공이 아니라 요청의 수락을 의미합니다.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
