[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
dynamic UO.GetShopList();
```

NPC 판매자의 마지막 활성 제안 제품을 읽습니다. 매수, 매도 전 종류, 수량, 가격을 확인할 수 있습니다.

## 매개변수

매개변수가 없습니다.

## 반환값

string 배열 — 문자열 배열, 0의 인덱스. 각 줄: serial|graphic|hue|금액|가격|이름. 일련번호 - ID 특정 위치, graphic - 유형, hue - 색상; 처음 세 필드는 0x 형식으로 작성됩니다. 금액 — 창의 초안을 뺀 사용 가능한 단위, 가격 — 한 단위의 가격, 이름 — 이름. 이것은 serial 목록도 아니고 bool 목록도 아닙니다. 제안이 없으면 배열은 비어 있습니다. 이름에는 |가 포함될 수 있습니다. 처음 5개의 구분 기호는 필드를 정의하고 나머지는 이름입니다.

## 동작

- 먼저 일반적인 게임 동작으로 원하는 NPC에서 구매 또는 판매를 열고 서버가 제공할 때까지 기다립니다. 이 팀 자체는 판매자를 찾지 않으며, 거래를 시작하지 않으며, 개인 공급업체에 가격을 설정하지 않으며, 상자 간에 항목을 이동하지 않습니다. 판매자의 ID은 매개변수로 전달되지 않습니다. 여러 제안이 있는 경우 마지막 제안이 사용됩니다.
- 관리자에서 제안은 게임 세션에 저장됩니다. 그래픽 클라이언트를 닫으면 제안서와 초안이 저장되고, 열면 창이 복원됩니다. 상점 자체를 닫거나 응답하거나 서버를 닫거나 연결을 끊으면 제안이 제거됩니다. 자동 구매/자동 판매 Bad Newbie는 스크립트 전에 처리할 수 있습니다.
- 읽기에서는 서버에 요청을 보내지 않습니다. 이는 이미 받은 공급의 스냅샷이며 NPC의 현재 재고를 보장하는 것이 아닙니다. 수량 필드는 행/스택 수가 아닌 단위를 반영합니다. ArrayLength(행)은 위치를 계산합니다. 여기 가격은 GetShopList입니다. SendShopReply는 가격을 받아들이지 않습니다.
- 명시적 목록은 초안을 대체하며 추가되지 않습니다. 하나를 반복하면 serial 수량이 추가됩니다. 총 금액은 제안에 포함된 품목의 총 수량에 따라 제한됩니다. 알 수 없는 serial, 수량이 부정확하거나 양수가 아닌 경우 제출하기 전에 전체 응답을 거부하고 제안을 저장합니다. 문장이 없으면 SendShopReply는 오류를 보고합니다. "0" 줄은 실행 취소 명령이 아닙니다. 사용 "".

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 위치 구문 분석 - 직접 스크립트

**매개변수와 실행 흐름:**

- GetWord는 0의 색인을 사용합니다: 0 - serial, 1 - graphic, 2 - hue, 3 - 수량, 4 - 가격. 행[0] 이전에 배열의 길이가 확인됩니다.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. 붕대를 최대 10개까지 한정 가격으로 구매 - 스크립트 기능

**매개변수와 실행 흐름:**

- 사전 오픈 구매 제안에만 해당됩니다. 0x0E21 — 붕대, 5 — 최대 단가, 10 — 필수 수량. 첫 번째 적절한 위치를 차지합니다. 문장에서 정확한 serial를 읽습니다. 코드는 구매 자체를 시작하지 않습니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. 선택한 유형의 가용 재고 계산 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 보조 기능은 전체적으로 제공됩니다. 지정된 유형의 모든 위치의 금액 필드를 합산합니다. 절이 비어 있으면 0를 반환합니다. 이는 캐릭터의 동물이나 아이템 수가 아닌 사용 가능한 유닛 수입니다.

## Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
