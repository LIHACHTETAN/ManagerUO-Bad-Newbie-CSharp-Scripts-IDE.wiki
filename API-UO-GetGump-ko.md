# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.

## 정확한 구문

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## 매개변수

- `gumpId` — (gumpId,identifier) 및 (gumpId,identifier,key) 형식의 선택적 첫 번째 Integer입니다. Integer 또는 숫자 문자열: 먼저 GumpID/serial와 정확히 일치하는 항목을 검색한 다음 0가 포함된 인덱스를 검색합니다. -1는 이 스크립트에서 선택한 Gump이며, 없으면 현재 목록의 마지막 Gump입니다. 다른 네거티브 Integer는 32 비트 ID를 유지합니다. 이는 NumGump*의 엄격한 GumpIndex와 반대되는 선택기입니다.
- `identifier` — String는 대소문자를 구분하지 않습니다. 지원되는 모든 값과 결과 유형은 반품 섹션에 나열되어 있습니다. 알 수 없는 이름은 빈 문자열을 반환합니다.
- `key` — 선택 사항 Integer, 기본값 -1. button/text/object/command에 대해 0가 포함된 색인; 이것은 ID 제어가 아닙니다. 음수 인덱스와 범위를 벗어나면 button의 경우 0가 제공되고 텍스트 필드의 경우 빈 문자열이 제공됩니다. identifier의 나머지 부분은 key를 사용하지 않습니다.

## 반환값

결과 유형은 identifier에 따라 다릅니다. Integer: buttonlen — 일반 버튼 수; button - 인덱스 key에 따른 ButtonID; textlen — 사용 가능한 텍스트 요소 수; injid - 현재 창 인덱스; replyed - 0(응답 기록은 저장되지 않음) inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount — 중첩된 컨트롤을 포함한 라이브 컨트롤 수입니다. String: serial 및 gumpid - hex-문자열 0xXXXXXXXX; text — 인덱스 key의 요소 텍스트; object — 제어 유형 이름; command - 컨트롤에 대한 설명(유형, page, ID, 좌표, 치수 및 지원되는 필드) 창이 없으면 숫자 identifier는 0, string - 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 인덱스입니다. 0 자체는 창이 없음을 증명하지 않습니다. 이것은 Array도 아니고 Pascal TGumpInfo도 아닙니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- SelectGump/InfoGump는 현재 runtime에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다.
- textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다.
- 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

### 내부 함수: 매개변수, 상태 및 실제 구현

다음은 실제 C# 메서드와 이 명령의 실행 가능한 분기입니다. BASIC 호출은 위의 매개변수 계약을 사용합니다. C# 이름은 구현을 확인하기 위해 제공되며 추가 UO 명령이 아닙니다.

#### 1. GetGump

선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다. 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다. SelectGump/InfoGump는 현재 runtime에서만 선택한 창을 지정합니다. 선택한 창이 닫히면 현재 목록의 마지막 항목이 사용됩니다. 이는 반드시 가장 최근 항목일 필요는 없습니다. textlen/text는 서버 패키지의 원래 문자열 풀이 아닌 사용 가능한 텍스트 컨트롤을 참조합니다. object/command는 라이브 컨트롤의 전체 트리를 나타냅니다. 다른 목록의 인덱스는 혼합될 수 없습니다. 각 호출은 현재 상태를 개별적으로 읽습니다. 일치하는 serial, GumpID 및 목록의 경우 GetGumpInfo를 사용하세요.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGump`.

#### 2. GetGump

`GetGump` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGump`.

#### 3. GetGump

`GetGump` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGump`.

#### 4. GetGump

`GetGump` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다. 이 단계에서는 `GetGumpValue`가 호출됩니다.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `GetGump`.

#### 5. GetGumpValue

`GetGumpValue` 메서드는 클라이언트 구현의 다음 부분을 수행합니다. 해당 인수와 결과 분기는 소스 코드에 표시됩니다.

```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `GetGumpValue`.

외부 명령의 결과: 결과 유형은 identifier에 따라 다릅니다. Integer: buttonlen — 일반 버튼 수; button - 인덱스 key에 따른 ButtonID; textlen — 사용 가능한 텍스트 요소 수; injid - 현재 창 인덱스; replyed - 0(응답 기록은 저장되지 않음) inclient — 발견된 라이브 창의 경우 1, 없는 경우 0; objectcount — 중첩된 컨트롤을 포함한 라이브 컨트롤 수입니다. String: serial 및 gumpid - hex-문자열 0xXXXXXXXX; text — 인덱스 key의 요소 텍스트; object — 제어 유형 이름; command - 컨트롤에 대한 설명(유형, page, ID, 좌표, 치수 및 지원되는 필드) 창이 없으면 숫자 identifier는 0, string - 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 인덱스입니다. 0 자체는 창이 없음을 증명하지 않습니다. 이것은 Array도 아니고 Pascal TGumpInfo도 아닙니다.


## 예제

### 선택한 창의 ID를 읽습니다.

```vb
# 선택한 창의 ID를 읽습니다.
#
# 선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.
#
# 결과 유형은 identifier에 따라 다릅니다. Integer: buttonlen — 일반 버튼 수; button - 인덱스 key에 따른 ButtonID;
# textlen — 사용 가능한 텍스트 요소 수; injid - 현재 창 인덱스; replyed - 0(응답 기록은 저장되지 않음) inclient — 발견된 라이브 창의
# 경우 1, 없는 경우 0; objectcount — 중첩된 컨트롤을 포함한 라이브 컨트롤 수입니다. String: serial 및 gumpid - hex-문자열
# 0xXXXXXXXX; text — 인덱스 key의 요소 텍스트; object — 제어 유형 이름; command - 컨트롤에 대한 설명(유형, page, ID, 좌표,
# 치수 및 지원되는 필드) 창이 없으면 숫자 identifier는 0, string - 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 인덱스입니다. 0 자체는
# 창이 없음을 증명하지 않습니다. 이것은 Array도 아니고 Pascal TGumpInfo도 아닙니다.

SUB Main()
    # gumpid 및 serial는 이미 hex 형식으로 지정된 행을 반환합니다. 추가 Hex는 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

    # gumpid 및 serial는 이미 hex 형식으로 지정된 행을 반환합니다. 추가 Hex는 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**매개변수 및 실행 설명:**

- gumpid 및 serial는 이미 hex 형식으로 지정된 행을 반환합니다. 추가 Hex는 필요하지 않습니다. 빈 줄은 읽을 때 창이 없음을 의미합니다.

### ButtonID 목록

```vb
# ButtonID 목록
#
# 선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.
#
# 결과 유형은 identifier에 따라 다릅니다. Integer: buttonlen — 일반 버튼 수; button - 인덱스 key에 따른 ButtonID;
# textlen — 사용 가능한 텍스트 요소 수; injid - 현재 창 인덱스; replyed - 0(응답 기록은 저장되지 않음) inclient — 발견된 라이브 창의
# 경우 1, 없는 경우 0; objectcount — 중첩된 컨트롤을 포함한 라이브 컨트롤 수입니다. String: serial 및 gumpid - hex-문자열
# 0xXXXXXXXX; text — 인덱스 key의 요소 텍스트; object — 제어 유형 이름; command - 컨트롤에 대한 설명(유형, page, ID, 좌표,
# 치수 및 지원되는 필드) 창이 없으면 숫자 identifier는 0, string - 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 인덱스입니다. 0 자체는
# 창이 없음을 증명하지 않습니다. 이것은 Array도 아니고 Pascal TGumpInfo도 아닙니다.

SUB Main()
    # buttonlen — 버튼 수; i는 0에서 count-1까지 행의 인덱스입니다. 그래픽이나 색인이 아닌 답변을 위한 button - ID입니다. 창을 변경할 때 목록을
    # 다시 읽으십시오.

    # buttonlen — 버튼 수; i는 0에서 count-1까지 행의 인덱스입니다. 그래픽이나 색인이 아닌 답변을 위한 button - ID입니다. 창을 변경할 때 목록을 다시 읽으십시오.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**매개변수 및 실행 설명:**

- buttonlen — 버튼 수; i는 0에서 count-1까지 행의 인덱스입니다. 그래픽이나 색인이 아닌 답변을 위한 button - ID입니다. 창을 변경할 때 목록을 다시 읽으십시오.

### 선택 후 텍스트 읽기

```vb
# 선택 후 텍스트 읽기
#
# 선택한 서버 Gump의 한 필드를 읽습니다. 창 선택기를 명시적으로 설정할 수 있습니다.
#
# 결과 유형은 identifier에 따라 다릅니다. Integer: buttonlen — 일반 버튼 수; button - 인덱스 key에 따른 ButtonID;
# textlen — 사용 가능한 텍스트 요소 수; injid - 현재 창 인덱스; replyed - 0(응답 기록은 저장되지 않음) inclient — 발견된 라이브 창의
# 경우 1, 없는 경우 0; objectcount — 중첩된 컨트롤을 포함한 라이브 컨트롤 수입니다. String: serial 및 gumpid - hex-문자열
# 0xXXXXXXXX; text — 인덱스 key의 요소 텍스트; object — 제어 유형 이름; command - 컨트롤에 대한 설명(유형, page, ID, 좌표,
# 치수 및 지원되는 필드) 창이 없으면 숫자 identifier는 0, string - 빈 문자열을 제공합니다. injid=0도 유효한 첫 번째 인덱스입니다. 0 자체는
# 창이 없음을 증명하지 않습니다. 이것은 Array도 아니고 Pascal TGumpInfo도 아닙니다.

SUB Main()
    # 0x12345678 - 예 GumpID/serial, ID를 원하는 모양으로 바꿉니다. key=0인 text는 사용 가능한 첫 번째 텍스트 컨트롤을 읽습니다. 이것은
    # button와 다른 목록입니다.
    # SelectGump는 지정된 창이 없음을 보고하지만 후속 읽기를 차단하지 않습니다. 필요한 경우 반환된 gumpid를 별도로 확인하세요.

    # 0x12345678 - 예 GumpID/serial, ID를 원하는 모양으로 바꿉니다. key=0인 text는 사용 가능한 첫 번째 텍스트 컨트롤을 읽습니다. 이것은 button와 다른 목록입니다.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 0x12345678 - 예 GumpID/serial, ID를 원하는 모양으로 바꿉니다. key=0인 text는 사용 가능한 첫 번째 텍스트 컨트롤을 읽습니다. 이것은 button와 다른 목록입니다.
- SelectGump는 지정된 창이 없음을 보고하지만 후속 읽기를 차단하지 않습니다. 필요한 경우 반환된 gumpid를 별도로 확인하세요.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
