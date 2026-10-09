# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

hue가 UO.FontColor로 설정된 ClassicUO에 로컬 메시지를 인쇄합니다. 재고, 경로 상태 또는 단계 완료에 대한 스크립트 알림에 적합합니다.

## 정확한 구문

```text
UO.UOAMessage(text:Any) -> Unit
```

## 매개변수

- `text` — 필수 텍스트 Any는 문자열로 변환됩니다. 복합 메시지의 경우 라인과 CStr(number)를 사용합니다. 대상이나 네트워크 채널 옵션이 없습니다. 빈 줄은 작업의 성공을 나타내지 않습니다.

## 반환값

Unit: 텍스트, 로그 인덱스 또는 TRUE/FALSE를 반환하지 않습니다. 호출은 로컬 출력을 수행합니다. 반환된 표시 확인이 없습니다.

## 동작

- 현재 runtime(원래는 0x03B2)의 state.FontColor를 사용합니다. 녹음은 하단 메시지 영역과 클라이언트 로그, IDE 출력을 통해 진행됩니다.
- 서버에 음성을 보내지 않고, 팝업 창을 띄우지 않으며, 다른 플레이어에게 메시지를 보내지 않습니다. 일반 UO.Print에는 고유한 색상이 있습니다.
- state.FontColor를 변경하지 않고 하나의 메시지 색상을 지정하려면 UO.Print(text,color)를 사용하면 됩니다.

### 내부 기능: 실행 순서

이 엔진의 구현은 아래에 설명되어 있습니다. 내부 메소드 이름은 추가 BASIC 명령이 아닙니다.

#### 1. ExecuteLegacyManualAlias

FontColor는 state.FontColor에 숫자 값을 저장합니다. UOAMessage는 이를 읽고 텍스트를 bridge.Print에 전달합니다.

설정은 현재 runtime에 속합니다. 두 명령 Unit의 결과입니다.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

Print(color,msg) 오버로드는 16 비트 hue에 색상을 가져옵니다.

이는 캐릭터의 서버 음성이 아닌 클라이언트의 로컬 출력입니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

텍스트를 표준 최종 라인/로그로 전송하고 메시지를 IDE 출력에 복제합니다.

IDE에 항목이 있다고 해서 그 자체로 실제 렌더링 색상이 확인되는 것은 아닙니다.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

상태를 변경하지 않고 하나의 메시지에 대해 UO.Print(text,color)를 사용할 수 있습니다.


## 예제

### 하이라이트 주식 알림

```vb
SUB Main()
    # Hue는 이 스크립트에서만 다음 UOAMessage에 의해 사용됩니다.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x0021 — 인덱스 hue; 최종 색상은 클라이언트의 hues 파일에 따라 다릅니다. 메시지는 로컬에서 볼 수 있습니다. 캐릭터가 말하지 않습니다.

### 일반 색상 통지 절차

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - 색상 인덱스, text - 서버의 음성이 아닌 로컬 메시지입니다.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**매개변수 및 실행 설명:**

- 전체 Notice는 텍스트와 hue를 허용합니다. 마지막으로 설치된 hue는 이 runtime의 다음 UOAMessage에 남아 있습니다. 여기에서는 읽을 수 있는 내장 FontColor()가 없습니다.

### 알려진 기본 색상으로 돌아가기

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # 이는 이전 색상을 읽는 것이 아니라 주어진 기본 설정입니다.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**매개변수 및 실행 설명:**

- 0x03B2는 새로운 runtime의 FontColor의 초기값입니다. Finally는 정상 완료/오류 처리 시 선택한 베이스를 정확하게 반환합니다. 알 수 없는 이전 값은 복원되지 않습니다.

---

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
