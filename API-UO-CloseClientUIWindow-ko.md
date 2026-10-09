# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

특정 개체에 대해 지정된 유형의 로컬 클라이언트 창을 닫습니다. 예를 들어, 캐릭터의 종이 인형, 상태, 배낭 창 등을 제거할 수 있습니다. 이 명령은 게임 클라이언트를 닫지 않으며 서버 gump의 버튼에 응답하지 않습니다.

## 정확한 구문

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## 매개변수

- `UIWindowType` — 필수 숫자 창 코드: 0 - paperdoll(장비), 1 - 캐릭터 상태, 2 - 프로필, 3 - 컨테이너. 이는 본체의 graphic/type 및 서버 gump의 ID가 아닌 4개의 코드로 구성된 별도의 목록입니다. 다른 번호는 창을 찾을 수 없습니다.
- `ID` — 창이 속한 개체의 Serial: 0..2 유형에 대한 문자의 self/serial, 3 유형에 대한 컨테이너의 backpack/serial. 숫자, hex 문자열 또는 확인 가능한 개체 별칭을 허용합니다. 이는 InfoGumps 목록의 창 번호가 아닙니다. 알 수 없는 개체 별칭은 0로 변환됩니다.

## 반환값

Unit - 값이 없습니다. 호출은 VAR result = 및 IF UO.CloseClientUIWindow(...) 없이 별도의 줄에 작성됩니다. 적합한 열린 창이 없으면 아무 일도 일어나지 않습니다. 이 명령은 TRUE/FALSE를 반환하지 않습니다.

## 동작

- 두 매개변수가 모두 필요합니다. 창 클래스와 LocalSerial가 모두 비교됩니다. (3, self)로 호출한다고 해서 배낭을 의미하는 것은 아닙니다. 배낭에는 backpack가 필요합니다.
- 우회는 아직 파괴되지 않은 이러한 유형의 열린 창/serial에 영향을 미칩니다. 일치하는 모든 창은 게임 스레드에서 닫힙니다. 나머지 창은 열려 있습니다.
- 인터페이스가 닫히고 항목이 컨테이너에서 제거되지 않으며 캐릭터가 세계에서 사라지지 않습니다. 반복하는 것이 안전합니다. 창이 이미 닫혀 있으면 일치하는 항목이 없습니다.
- 서버 대화 상자의 경우 [UO.CloseSimpleGump](API-UO-CloseSimpleGump-ko) 및 [UO.NumGumpButton](API-UO-NumGumpButton-ko)를 연구하세요. 이 명령의 0..3 코드는 여기에 적용되지 않습니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteClientApiCompatibility

윈도우 코드와 serial를 변환하고 bridge.CloseClientWindow를 호출합니다.

창이 있는지 여부에 관계없이 Unit를 반환합니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

게임 스트림에서 동일한 LocalSerial를 사용하여 PaperDollGump, StatusGumpBase, ProfileGump 또는 ContainerGump를 선택합니다.

각 일치 항목에 대해 Dispose를 호출합니다. 지원되지 않는 코드는 어떤 창과도 일치하지 않습니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

BASIC 호출에서는 내부 반환이나 닫힌 창 수가 발생하지 않습니다.


## 예제

### 종이인형은 치워두세요

```vb
SUB Main()
    # 캐릭터의 0 - paperdoll, self - serial.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**매개변수 및 실행 설명:**

- 캐릭터의 장비 창만 닫힙니다. 그의 상태, 프로필 및 배낭은 별도의 창으로 유지됩니다.

### 물건 작업 후에는 배낭 창을 닫으세요.

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - 컨테이너. 캐릭터의 ID가 아닌 백팩의 ID를 전송해 드립니다.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 배낭이 열리지 않은 경우 해당 작업은 아무 것도 변경하지 않습니다. 이 명령은 항목을 이동하지 않으며 결과를 반환하지 않습니다.

### 선택한 캐릭터의 상태 및 프로필 제거

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # serial는 동일하지만 창 유형이 다릅니다.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # 먼저 게임에서 흔히 사용하는 target를 사용하는 캐릭터를 선택합니다.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**매개변수 및 실행 설명:**

- 1 - 상태, 2 - 프로필. 선택한 mobile의 id - serial입니다. 여기서 ASC(text,0)는 문자열 serial를 여분의 0가 있는 숫자로 구문 분석합니다. 사용자 프로시저에서는 창의 존재 여부를 약속하지 않습니다. 두 통화 모두 Unit를 가지고 있습니다.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
