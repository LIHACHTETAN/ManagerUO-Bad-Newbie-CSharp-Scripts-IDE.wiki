[Українська](API-UO-Sell) · [Русский](RU-API-UO-Sell) · [English](EN-API-UO-Sell) · [Deutsch](DE-API-UO-Sell) · [Français](FR-API-UO-Sell) · [Italiano](IT-API-UO-Sell) · [Español](ES-API-UO-Sell) · [繁體中文](ZH-TW-API-UO-Sell) · [日本語](JA-API-UO-Sell) · [한국어](KO-API-UO-Sell)

# UO.Sell

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

## C# 시그니처

```csharp
void UO.Sell(object? arg0);
void UO.Sell(object? arg0, object? arg1);
void UO.Sell(object? arg0, object? arg1, object? arg2);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 판매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

## 매개변수

- `type` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `color` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 기본값은 1입니다.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 기본값은 1입니다.

## 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

## 동작

- Sell는 1 ~ 3 인수를 허용합니다. 오른쪽 색상=-1, 수량=1 누락.
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-API-UO-AutoBuyEx)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-API-UO-ClearShopList)는 두 자동화를 완전히 재설정합니다.

## 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

### 1. 단검 1개 판매 허용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F51 - graphic 단검, 임의 hue, 1 - 문장당 하나. 팀에서는 특정 serial를 선택하지 않으며 항목의 유용성/가치를 테스트하지 않습니다. 아이템의 정확한 type/색상을 선택하세요.

```csharp
UO.Sell(0x0F51);
```

### 2. 특정 색상의 로브만 판매하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 0x1F03는 표준 graphic 로브의 예시이고, 0x0044는 hue의 예시입니다. 둘 다 귀하의 제품으로 교체하십시오. 5 — 가격이 아닌 단위; 최소 가격 및 이름 매개변수 Sell/AutoSell는 허용되지 않습니다. 서버는 판매 제안에 해당 품목을 포함해야 합니다.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

### 3. NPC로 이동하기 전에 두 가지 유형의 판매를 비활성화합니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 프로시저 이름은 임의적입니다. itemType 및 hue는 해당 매개변수입니다. 기타 규칙, 구매 및 사용자 지정 명명 목록은 유지됩니다. 활성화된 다른 목록에서도 이러한 항목을 판매하는 경우 설정을 통해 해당 목록의 해당 규칙을 비활성화하세요.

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
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.Sell(itemType, hue, 0);
    }
}
```
