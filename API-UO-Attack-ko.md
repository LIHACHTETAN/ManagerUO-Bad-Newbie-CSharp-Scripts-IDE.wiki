# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

특정 serial에 공격 요청을 보냅니다. 사용자가 이미 대상을 선택했거나 다른 팀에서 찾은 경우에 적합합니다. 여기서는 의류/거리에 따른 독립적인 검색이 없습니다.

## 정확한 구문

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## 매개변수

- `id` — Serial mobile: Integer, 10진수/hex 문자열 또는 확인 가능한 개체 이름(예: lasttarget 또는 이름 AddObject)입니다. graphic/type도 아니고 클래스 이름도 아닙니다. 필수 인수입니다. 0는 싸움을 멈추라는 명령이 아닙니다. ID 없이 대상을 선택하려면 검색 또는 게임 내 target를 사용하세요.
- `ObjID` — Serial mobile: Integer, 10진수/hex 문자열 또는 확인 가능한 개체 이름(예: lasttarget 또는 이름 AddObject)입니다. graphic/type도 아니고 클래스 이름도 아닙니다. 필수 인수입니다. 0는 싸움을 멈추라는 명령이 아닙니다. ID 없이 대상을 선택하려면 검색 또는 게임 내 target를 사용하세요.

## 반환값

Unit - 값이 없습니다. VAR result=UO.Attack(...)가 아닌 별도의 줄에 UO.Attack(enemy)를 작성하세요. 통화 종료는 히트, 손상 또는 서버 수락을 확인하지 않습니다.

## 동작

- 챌린지 자체는 데드, 원거리, self, 아군, 빈 serial 또는 아이템을 밀어내지 않습니다. 선택한 대상을 확인하세요. 바람직하게는 GetMobiles/FindMan로부터 mobile를 필터링했습니다.
- 표준 GameActions.Attack가 사용됩니다. EnabledCriminalActionQuery를 사용한 범죄 공격에 대한 의문이 있을 수 있습니다. 정상적인 동작에서는 LastAttack/NewTargetSystemSerial가 업데이트되고 공격 요청 패킷이 전송됩니다.
- 이 명령은 WarMode를 별도로 활성화하지 않으며, 마우스를 두 번 클릭하지 않으며, 경로를 구성하지 않으며, 반복 공격 주기를 시작하지 않습니다. 전투 모드 및 추가 전투 처리는 서버에 따라 다릅니다.
- 알 수 없는 개체 이름을 가진 문자열의 경우 확인 오류가 발생할 수 있습니다. Exists를 테스트하면 객체의 존재가 입증되지만 그것이 mobile인지는 입증되지 않습니다. GetMobiles는 정확히 mobiles를 생성합니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. Attack

문자열 형식은 이름을 serial로 확인합니다. 숫자는 ID를 클라이언트에 보냅니다.

반환 값이 없습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

게임 스레드에서 GameActions.Attack를 호출합니다.

표준 범죄 확인 및 요청 제출이 적용됩니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

사용자 조준, 정렬 및 장비 선택은 이 명령의 일부가 아닙니다.


## 예제

### 확인 후 마지막으로 선택한 살아있는 대상을 공격합니다.

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # 우리는 notoriety로 해결된 살아있는 눈에 보이는 mobiles 중에서 이 ID를 찾고 있습니다.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**매개변수 및 실행 설명:**

- lasttarget는 아이템일 수도 있고 친근한 캐릭터일 수도 있습니다. 목록 allowed에서는 이러한 경우를 제외합니다. Attack는 최대 한 번 호출됩니다.

### 먼저 Enemy를 찾은 다음 사용 가능한 높이에서 공격하세요.

```vb
SUB Main()
    # FindMan: 상태=5, 반경=6, nearest=true, maxZ=4, 모든 body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- FindMan는 serial를 반환하고 공격하지 않습니다. FindMan에는 aliveOnly가 없기 때문에 IsDead 검사가 별도로 추가되었습니다.

### 별도의 형상 확인을 통해 가장 가까운 대상

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # 7개의 인수 모두 CheckLOS: from, to, 카드 번호.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- GetMobiles는 이미 nearest=true에 의해 주문되었습니다. 첫 번째 목표 앞에 벽이 있으면 다음 목표를 확인합니다. visibleOnly의 존재 자체가 CheckLOS를 대체하지는 않습니다. 서버 확인은 다를 수 있습니다.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
