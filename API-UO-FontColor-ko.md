# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

이 스크립트의 후속 로컬 UO.UOAMessage의 hue를 설정합니다. 캐릭터의 음성 색상, 일반 UO.Print, InfoFindList 또는 IDE 테마를 변경하지 않습니다.

## 정확한 구문

```text
UO.FontColor(color:Any) -> Unit
```

## 매개변수

- `color` — 필수 숫자 인덱스 hue 0..65535(예: 0x0044) 이것은 RGB가 아닙니다. Integer는 내부에 저장되며, 출력이 ushort로 변환되면; -1는 재설정을 의미하지 않으며 65535가 됩니다. 새로운 runtime의 시작 값은 0x03B2입니다. 논쟁이 없으면 형식도 없습니다.

## 반환값

Unit: 결과가 없습니다. 색상이 오래되었거나 성공 표시가 있습니다. 나중에 설정을 되돌리려면 선택한 hue를 스크립트 변수에 저장하십시오.

## 동작

- state.FontColor만 수정하고 메시지를 인쇄하거나 네트워크 패킷을 보내지 않습니다.
- 동일한 runtime의 다음 FontColor까지 유효합니다. 또 다른 독립 스크립트에는 자체 상태가 있습니다. UO.Print(text,color)는 색상을 직접 설정하고 FontColor를 읽지 않습니다.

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

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
