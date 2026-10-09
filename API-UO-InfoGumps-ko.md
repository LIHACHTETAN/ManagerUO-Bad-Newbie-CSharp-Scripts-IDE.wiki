# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ko -->

인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 선택한 검프의 상세한 검사관.

## 정확한 구문

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## 매개변수

- `gump` — 선택적 창 선택기. Integer 또는 숫자 문자열: 먼저 GumpID/serial와 정확히 일치하는 항목을 검색한 다음 0가 포함된 인덱스를 검색합니다. -1는 이 스크립트에서 선택한 Gump이며, 없으면 현재 목록의 마지막 Gump입니다. 다른 네거티브 Integer는 32 비트 ID를 유지합니다. 이는 NumGump*의 엄격한 GumpIndex와 반대되는 선택기입니다.

## 반환값

Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.

## 동작

- 활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.
- 검사기는 serial/GumpID, 위치, 크기, 페이지, 버튼 및 해당 ButtonID, 스위치, 입력 필드 및 제어 트리를 표시합니다. 텍스트를 선택하고 복사할 수 있습니다.
- 인수가 없는 InfoGump는 선택된/마지막 창을 사용합니다. 인수가 없는 InfoGumps는 모든 창의 인덱스 테이블과 ID를 보여줍니다. 두 명령에 대한 인수는 하나의 창에 대한 자세한 검사기를 엽니다.
- 상세 검사기를 열면 SendGumpSelect(buttonId)에 대해 검사 중인 검프가 선택됩니다. 창이 없으면 메시지가 표시됩니다. 이는 Boolean를 반환하지 않습니다.

### 내부 기능: 호출부터 결과까지

아래 단계는 이 팀의 실제 프로젝트 방법과 데이터 흐름을 나타냅니다. 스크립트 함수는 예제에 정의되어 있습니다.

#### 1. InfoGumps

인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 선택한 검프의 상세한 검사관.

등록된 양식:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

활성 서버 검프와 함께 작동합니다. 배낭, 지도, 설정 및 기타 로컬 창은 이 목록에 포함되지 않습니다. 한 번의 호출은 게임 스레드의 데이터를 읽습니다. 통화마다 목록의 상태가 다를 수 있습니다.

테스트된 조각 C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InfoGumps`.

#### 2. InfoGumps

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

검사기는 serial/GumpID, 위치, 치수, 페이지, 버튼 및 해당 ButtonID, 스위치, 입력 필드 및 제어 트리를 표시합니다. 텍스트를 선택하고 복사할 수 있습니다.

테스트된 조각 C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

프로젝트 소스: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 기능 `InfoGumps`.

#### 3. ShowGumpListInspector

입력 값과 호출은 이전 단계에서 가져옵니다. 특정 메소드는 아래의 데이터만 읽고 수정합니다.

인수가 없는 InfoGump는 선택된/마지막 창을 사용합니다. 인수가 없는 InfoGumps는 모든 창의 인덱스 테이블과 ID를 보여줍니다. 두 명령에 대한 인수는 하나의 창에 대한 자세한 검사기를 엽니다.

테스트된 조각 C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

프로젝트 소스: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 기능 `ShowGumpListInspector`.

Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 Boolean의 확인으로 해석될 수 없습니다.


## 예제

### 검사기 열기

```vb
# 검사기 열기
#
# 인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 상세 검사기
# 엄선된 검프.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 서버의 확인으로 해석될 수 없습니다.
# Boolean.

SUB Main()
    # 인수 없음: InfoGump는 선택한/마지막 창을 표시하고, InfoGumps는 창 목록을 표시합니다.

    UO.InfoGumps()
END SUB
```

**매개변수 및 실행 설명:**

- 인수 없음: InfoGump는 선택한/마지막 창을 표시하고, InfoGumps는 창 목록을 표시합니다.

### 연구별 ID

```vb
# 연구별 ID
#
# 인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 상세 검사기
# 엄선된 검프.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 서버의 확인으로 해석될 수 없습니다.
# Boolean.

SUB Main()
    # 0x87654321는 최상위 비트를 갖는 ID의 예입니다. 정확하게 비교되며 마지막 항목으로 대체되지 않습니다.
    # 창.

    UO.InfoGumps(0x87654321)
END SUB
```

**매개변수 및 실행 설명:**

- 0x87654321는 최상위 비트를 갖는 ID의 예입니다. 정확하게 비교되며 마지막 창으로 대체되지 않습니다.

### 목록 보기 후 특정 창

```vb
# 목록 보기 후 특정 창
#
# 인수 없이 활성 서버 검프 목록을 엽니다. 인수 포함 - 상세 검사기
# 엄선된 검프.
#
# Unit - 아무것도 반환하지 않습니다. 결과는 서버 또는 서버의 확인으로 해석될 수 없습니다.
# Boolean.

SUB Main()
    # 첫 번째 호출에서는 목록이 표시됩니다. 그런 다음 첫 번째 창의 GumpID를 읽고 자세한 내용을 확인합니다.
    # 검사관; ID가 동일하면 첫 번째 일치 항목이 선택됩니다.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**매개변수 및 실행 설명:**

- 첫 번째 호출에서는 목록이 표시됩니다. 그런 다음 첫 번째 창의 GumpID를 읽고 세부 검사기가 열립니다. ID가 동일하면 첫 번째 일치 항목이 선택됩니다.

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
