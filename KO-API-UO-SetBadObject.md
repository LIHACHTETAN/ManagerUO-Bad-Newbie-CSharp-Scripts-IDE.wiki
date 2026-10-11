[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

다음 경로에서 제외하고 graphic 및 hue에 의해 선택된 로드된 세계 개체 주변의 셀 경로를 쿼리합니다.

## 매개변수

- `ObjType` - 아이템의 그래픽/type, 0..65535. 0xFFFF 또는 -1는 모든 유형을 허용합니다. 이는 serial 특정 인스턴스가 아닙니다.
- `Color` — 아이템의 색상, 0..65535. 0xFFFF 또는 -1는 모든 색상을 허용합니다. 0은 정확히 hue 0을 의미합니다.
- `Radius` — 셀의 반경, 0..255 포함. 0는 항목 셀을 제외합니다. R은 대각선 셀을 포함하여 주변의 정사각형 max(abs(dx),abs(dy)) <= R을 제외합니다.

## 반환값

void - 반환 값이 없습니다. 별도의 회선으로 전화하세요. true/false 또는 걸음 수가 아닙니다.

## 동작

- 매개변수는 필수입니다. 범위가 적절하지 않으면 숫자가 자동으로 잘리지 않고 스크립트 오류가 발생합니다.
- 규칙은 현재 런타임에 누적됩니다. 일치 규칙이 결합됩니다. 가장 큰 반경이 하나의 항목에 적용됩니다. ClearBadObjectList는 이러한 모든 규칙을 제거합니다.
- 클라이언트가 접근할 수 있는 문을 포함하여 컨테이너=0로 로드된 동적 항목이 고려됩니다. 컨테이너 내부의 항목, NPC 및 지도 통계는 이 필터에 의해 선택되지 않습니다. 문자의 경우 avoidMobiles를 사용하고, 개별 셀의 경우 SetBadLocation를 사용합니다.
- MoveXY/NewMoveXY/MoveXYZ/PMove 또는 GetPathArray/GetPathArray3D를 시작하면 항목의 규칙과 위치에 대한 스냅샷이 생성됩니다. 세계와 목록을 추가로 변경해도 이 스냅샷은 변경되지 않습니다. 새로운 출시는 새로운 데이터를 받습니다.
- 필터는 서버에 아무 것도 보내지 않으며 닫힌 컨테이너에 콘텐츠를 강제로 로드하지 않으며 수동 이동을 변경하지 않습니다. X/Y 규칙에는 별도의 Z 제한이 없습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 특정 유형의 객체 우회 - 직접 스크립트

**매개변수와 실행 흐름:**

- ObjType=0x398C - 예 graphic: 서버에 있는 장애물 유형으로 바꿉니다. Color=0xFFFF는 원하는 색상을 선택합니다. Radius=1는 일치하는 각 항목 주위의 3×3 사각형을 제거합니다.
- NewMoveXY는 정확히 X/Y로 동쪽으로 5개 셀로 이동하며 도보로 콜백 없이 시간 제한=5000 ms로 이동합니다. ok=1는 목표 달성을 의미합니다. 0는 우회를 확인하지 않습니다.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. 움직임 없이 정확한 색상으로 경로 확인 - 스크립트 기능

**매개변수와 실행 흐름:**

- Color=0x0044는 hue만 선택하고 Radius=0는 항목이 차지하는 셀만 제외합니다. ClearBadObjectList는 이전 유형 및 색상 규칙을 제거합니다.
- GetPathArray는 원점을 포함하여 [x,y,z] 항목을 반환합니다. 빈 배열은 현재 제약 조건에 따라 전체 경로가 없음을 의미합니다. 캐릭터는 그대로 유지됩니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. 세계의 모든 개체의 셀을 일시적으로 제외 - 스크립트 클래스

**매개변수와 실행 흐름:**

- ObjType=-1 및 Color=-1는 모두 와일드카드입니다. Radius=0는 로드된 모든 월드 아이템의 셀을 제외하지만 NPC 또는 가방의 내용물은 제외합니다.
- 정리는 향후 요청에 적용됩니다. 이미 수신된 경로가 저장됩니다. 이는 활성 경로가 아닌 좌표 배열입니다.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
