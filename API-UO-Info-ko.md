# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, 색상, 개체의 좌표 및 속성.

## 정확한 구문

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## 매개변수

- `object` — 특정 항목/문자의 Serial: 숫자, hex/십진수 문자열, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus 또는 저장된 이름 AddObject. 이것은 type가 아닙니다. 개체를 로드해야 합니다. 진행하기 전에 Exists를 확인하시기 바랍니다. 인수 없는 형식의 일반 프로시저는 lasttarget를 사용합니다. 대화형 명령은 마우스로 개체를 선택하라는 메시지를 표시합니다.

## 반환값

Unit - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

## 동작

- 명령줄/명령 매크로에서 info는 인수 없이 십자선을 연 다음 Basic Object Information 창과 메시지를 엽니다. info serial는 즉시 창을 열고 시야 없이 정보를 표시합니다.
- AutoLoad를 포함한 일반 SUB/FUNCTION에서 Info는 텍스트를 로그에 출력하고 창이나 수동 시력을 생성하지 않습니다. 프로그래밍 방식으로 개별 값을 읽으려면 GetSerial/GetGraphic/GetX/GetQuantity 및 기타 getters를 사용하세요.
- 객체 유형에 따라 추가 필드가 결정됩니다. 객체에는 Container, Layer, Amount가 있습니다. 캐릭터에는 HP/Mana/Stamina, notoriety 및 기타 상태가 있습니다. 접근할 수 없는 개체는 다른 개체에 대한 정보가 아닌 메시지를 제공합니다.
- Info는 객체를 나타냅니다. InfoGump/InfoGumps - 서버 창에, InfoTile - 접지/정적으로.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. ExecuteLegacyManualAlias

로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, 색상, 개체의 좌표 및 속성.

등록된 양식:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

명령줄/명령 매크로에서 info는 인수 없이 십자선을 연 다음 Basic Object Information 창과 메시지를 엽니다. info serial는 즉시 창을 열고 시야 없이 정보를 표시합니다.

테스트된 조각 C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

AutoLoad를 포함한 일반 SUB/FUNCTION에서 Info는 텍스트를 로그에 출력하고 창이나 수동 시력을 생성하지 않습니다. 프로그래밍 방식으로 개별 값을 읽으려면 GetSerial/GetGraphic/GetX/GetQuantity 및 기타 getters를 사용하세요.

테스트된 조각 C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

객체 유형에 따라 추가 필드가 결정됩니다. 객체에는 Container, Layer, Amount가 있습니다. 캐릭터에는 HP/Mana/Stamina, notoriety 및 기타 상태가 있습니다. 접근할 수 없는 개체는 다른 개체에 대한 정보가 아닌 메시지를 제공합니다.

테스트된 조각 C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetObjectInfoText`.

Unit - 반환 값이 없습니다. 결과는 serial, graphic/type, 수량 또는 true/false로 할당될 수 없습니다. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.


## 예제

### 스크립트에서 자신에 대한 정보

```vb
# 스크립트에서 자신에 대한 정보
#
# 로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, color,
# 객체 좌표 및 속성.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # object=self - 자신의 캐릭터입니다.
    # 텍스트가 저널에 출력됩니다. Info에는 반환 문자열이 없습니다.

    UO.Info('self')
END SUB
```

**매개변수 및 실행 설명:**

- object=self - 자신의 캐릭터입니다.
- 텍스트가 저널에 출력됩니다. Info에는 반환 문자열이 없습니다.

### 명명된 객체 확인

```vb
# 명명된 객체 확인
#
# 로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, color,
# 객체 좌표 및 속성.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # chest는 AddObject를 통해 지정되어야 합니다. 가슴 부분의 serial 입니다.
    # Exists는 누락된 객체에 대한 정보 요청을 방지합니다.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- chest는 AddObject를 통해 지정되어야 합니다. 가슴 부분의 serial 입니다.
- Exists는 누락된 객체에 대한 정보 요청을 방지합니다.

### 마지막 목표 및 별도 판독 type

```vb
# 마지막 목표 및 별도 판독 type
#
# 로드된 아이템이나 캐릭터에 대한 정보를 표시합니다: serial, graphic/type, color,
# 객체 좌표 및 속성.
#
# Unit - 반환 값이 없습니다. 결과는 serial, graphic/type,
# 수량 또는 true/false. 정보는 스크립트로 반환되지 않고 인터페이스/로그로 출력됩니다.

SUB Main()
    # 이 절차에서 Info()는 lasttarget를 선택합니다.
    # GetGraphic는 숫자 graphic/type를 개별적으로 반환합니다. Info 자체는 아무것도 반환하지 않습니다.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 이 절차에서 Info()는 lasttarget를 선택합니다.
- GetGraphic는 숫자 graphic/type를 개별적으로 반환합니다. Info 자체는 아무것도 반환하지 않습니다.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
