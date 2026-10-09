# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 마운트/아이템을 마운트하도록 요청합니다.

## 정확한 구문

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## 매개변수

- `mount` — 선택적 serial 대상. 인수가 없으면 LastTarget가 사용됩니다. graphic/type가 아닌 ID입니다. 라이브 mobile는 하나의 셀 이상에 로드되고 위치되어야 합니다. 해당 아이템은 캐릭터의 인벤토리에 있어야 합니다(예: ethereal mount). 인벤토리에 있는 임의의 아이템은 장착할 수 없게 됩니다: 서버가 결정합니다.

## 반환값

Unit - 반환 값이 없습니다. 별도의 회선으로 호출하고 결과를 1/TRUE와 비교하지 마십시오. 서버가 응답한 후 25 레이어를 확인하세요.

## 동작

- 이 명령은 마우스 에뮬레이션 없이 UO(0x06) 프로토콜 개체를 사용하라는 요청을 보냅니다. 이는 공통 인터페이스 핸들러 double-click를 우회합니다. war mode에서는 요청이 공격으로 대체되지 않습니다.
- 마운트 상태는 25 레이어에서 읽습니다. 서버 데이터 이후에 변경됩니다. 명령에서 복귀해도 착륙/하차 완료가 확인되지 않습니다.
- 반복되는 mount/dismount 요청은 일시적으로 병합됩니다. 레이어가 변경되거나 문자가 변경되거나 5 초가 만료될 때까지 새 요청이 전송되지 않습니다. 이는 스크립트 간의 중복을 방지합니다.
- 캐릭터가 없거나, 게임이 종료되었거나, 죽은 캐릭터인 경우 요청이 전송되지 않습니다. 소유권, 가용성 및 좌석에 대한 최종 규칙은 서버에 의해 결정됩니다.
- 캐릭터가 이미 장착되어 있거나, 대상이 0/self이거나, 파괴되었거나, 죽었거나, 지정된 조건에서 사용할 수 없는 경우에는 요청이 전송되지 않습니다. 땅에 있는 물체는 거부됩니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

Mount 분기는 전용 메서드 bridge.Mount를 호출합니다.

공통 UseObject/GameActions.DoubleClick는 사용되지 않습니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

게임 스트림 요청을 일반 BasicMountController로 전송합니다.

컨트롤러는 플레이어, 레이어, 대상 및 보류 중인 이전 요청을 확인합니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

유효한 요청의 경우 캐릭터/현재 레이어 및 시간을 기억합니다.

serial를 Send_DoubleClick(0x06 패키지 함수의 이름)에 전달합니다. 레이어 자체는 변경되지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

아래 대기 예제는 시간이 제한되어 있으며 관찰 가능한 상태를 테스트합니다. 서버가 실패할 수 있습니다.


## 예제

### 매개변수 없이 lasttarget에 착륙

```vb
# 매개변수 없이 lasttarget에 착륙
#
# 선택한 마운트/아이템을 마운트하도록 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하고 결과를 비교하지 마십시오.
# 1/TRUE. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # 인수 없음: LastTarget가 사용됩니다. Print는 서버의 동의를 확인하지 않습니다.

    # 먼저, 탈것을 target 게임으로 선택하세요.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없음: LastTarget가 사용됩니다. Print는 서버의 동의를 확인하지 않습니다.

### 명시적인 ID를 전달하고 레이어를 확인하세요.

```vb
# 명시적인 ID를 전달하고 레이어를 확인하세요.
#
# 선택한 마운트/아이템을 마운트하도록 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하고 결과를 비교하지 마십시오.
# 1/TRUE. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # mount=target, 숫자 25는 자체 문자 레이어를 나타냅니다. 이미 탑승 중인 경우 새 요청
    # 필요하지 않습니다.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- mount=target, 숫자 25는 자체 문자 레이어를 나타냅니다. 이미 탑승 중인 경우 새로 요청할 필요가 없습니다.

### 제한된 대기 시간으로 전체 기능 제공

```vb
# 제한된 대기 시간으로 전체 기능 제공
#
# 선택한 마운트/아이템을 마운트하도록 요청합니다.
#
# Unit - 반환 값이 없습니다. 별도의 회선으로 전화하고 결과를 비교하지 마십시오.
# 1/TRUE. 서버가 응답한 후 25 레이어를 확인하세요.

SUB Main()
    # target - ID 대상입니다. 한 번의 요청 후 50 ms 동안 20까지 기다립니다. TRUE/FALSE는 다음을 반환합니다.
    # helper, UO.Mount 자체는 Unit를 반환합니다.
    # FALSE는 이 기간 내에 레이어가 나타나지 않았음을 의미합니다. 늦은 서버 응답은 여전히 ​​가능합니다.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**매개변수 및 실행 설명:**

- target - ID 대상입니다. 한 번의 요청 후 50 ms 동안 20까지 기다립니다. TRUE/FALSE는 helper를 반환하고, UO.Mount 자체는 Unit를 반환합니다.
- FALSE는 이 기간 내에 레이어가 나타나지 않았음을 의미합니다. 늦은 서버 응답은 여전히 ​​가능합니다.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
