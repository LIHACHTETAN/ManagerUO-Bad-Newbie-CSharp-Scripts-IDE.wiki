[Українська](API-UO-SendShopReply) · [Русский](RU-API-UO-SendShopReply) · [English](EN-API-UO-SendShopReply) · [Deutsch](DE-API-UO-SendShopReply) · [Français](FR-API-UO-SendShopReply) · [Italiano](IT-API-UO-SendShopReply) · [Español](ES-API-UO-SendShopReply) · [繁體中文](ZH-TW-API-UO-SendShopReply) · [日本語](JA-API-UO-SendShopReply) · [한국어](KO-API-UO-SendShopReply)

# UO.SendShopReply

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.SendShopReply(object? arg0);
```

NPC 판매자의 마지막 활성 제안으로 제품 선택을 보냅니다. 거래 방향은 NPC에서 구매하거나 그에게 판매하는 제안에 따라 결정됩니다.

## 매개변수

- `reply` — 문자열: "serial:수량"; 여러 위치는 |, ;로 구분됩니다. 또는 쉼표. 대신 : =이라고 가정해 보겠습니다. 일련번호 - GetShopList의 ID 위치, 소수점 또는 0x, graphic 및 ID 판매자가 아님. 수량은 스택 수가 아닌 양의 정수 1입니다. 그렇지 않으면 1가 사용됩니다. "accept"는 대소문자를 구분하지 않으며 "1"는 초안 창을 확인합니다. 빈 줄은 빈 응답으로 트랜잭션을 취소합니다.

## 반환값

void - 반환 값이 없습니다. true/false도, 금액도, 구매 확인도 없습니다. 서버는 거래가 유효한지 여부를 결정합니다. 제출 후 업데이트된 아이템이나 골드, 서버 메시지를 확인하세요.

## 동작

- 먼저 일반적인 게임 동작으로 원하는 NPC에서 구매 또는 판매를 열고 서버가 제공할 때까지 기다립니다. 이 팀 자체는 판매자를 찾지 않으며, 거래를 시작하지 않으며, 개인 공급업체에 가격을 설정하지 않으며, 상자 간에 항목을 이동하지 않습니다. 판매자의 ID은 매개변수로 전달되지 않습니다. 여러 제안이 있는 경우 마지막 제안이 사용됩니다.
- 관리자에서 제안은 게임 세션에 저장됩니다. 그래픽 클라이언트를 닫으면 제안서와 초안이 저장되고, 열면 창이 복원됩니다. 상점 자체를 닫거나 응답하거나 서버를 닫거나 연결을 끊으면 제안이 제거됩니다. 자동 구매/자동 판매 Bad Newbie는 스크립트 전에 처리할 수 있습니다.
- 읽기에서는 서버에 요청을 보내지 않습니다. 이는 이미 받은 공급의 스냅샷이며 NPC의 현재 재고를 보장하는 것이 아닙니다. 수량 필드는 행/스택 수가 아닌 단위를 반영합니다. ArrayLength(행)은 위치를 계산합니다. 여기 가격은 GetShopList입니다. SendShopReply는 가격을 받아들이지 않습니다.
- 명시적 목록은 초안을 대체하며 추가되지 않습니다. 하나를 반복하면 serial 수량이 추가됩니다. 총 금액은 제안에 포함된 품목의 총 수량에 따라 제한됩니다. 알 수 없는 serial, 수량이 부정확하거나 양수가 아닌 경우 제출하기 전에 전체 응답을 거부하고 제안을 저장합니다. 문장이 없으면 SendShopReply는 오류를 보고합니다. "0" 줄은 실행 취소 명령이 아닙니다. 사용 "".

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 첫 번째 위치의 유닛을 최대 3개 선택 - 직접 스크립트

**매개변수와 실행 흐름:**

- 최대 3 첫 번째 위치 단위가 선택됩니다. serial 피부가 딱딱하지 않습니다. 구매 제안의 경우 구매이고, 판매 제안의 경우 판매입니다. 어떤 제안을 열었는지 확인하세요.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. 예산 내에서 한 항목씩 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- BUY 제안에만 해당: 예산 30, 유형 0x0E21. 가격이 양수이고 남은 예산 범위 내인 경우 각 적격 품목에서 하나의 단위가 선택됩니다. 문자열은 |를 사용하여 연결됩니다. 하나의 SendShopReply는 전체 선택 항목을 보냅니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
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

### 3. 창 초안 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 상점 창에서 수량을 미리 선택하세요. "accept"는 정확히 이 초안을 보냅니다. 게임 창을 닫으면 저장됩니다. 아무것도 선택하지 않으면 빈 응답이 전송됩니다. "1"은 serial 주체가 아닌 확인의 동의어입니다.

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
        UO.SendShopReply("accept");
        return null;
    }
}
```

### 4. 제안 취소 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 줄은 빈 응답을 보내고 활성 제안을 닫습니다. GetShopList 검사는 상품이 없을 때 호출되는 것을 방지하지만 빈 문장과 없는 문장을 구분하지 않습니다.

## Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
