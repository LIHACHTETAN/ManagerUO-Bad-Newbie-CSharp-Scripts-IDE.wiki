[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# 상점 및 상인

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [UO API](KO-UO-API-by-Topic) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes) · [언어](KO-Languages)

구매, 판매, 상점 목록, 지연 및 개인 판매자 가격. AllPrice 및 MassPriceMove는 옵션에 지정된 항목의 type를 사용합니다.

## 구매 및 판매: 절차

[전체 카탈로그 및 예시 열기](KO-Shop-Lists)

## 섹션

| 주제 | 명령 및 설명 |
| --- | --- |
| Buy | [UO.Buy](KO-UO-Topic-shops-vendors#uo-buy) |
| Sell | [UO.Sell](KO-UO-Topic-shops-vendors#uo-sell) |
| AutoBuy | [UO.AutoBuy](KO-UO-Topic-shops-vendors#uo-autobuy) |
| AutoSell | [UO.AutoSell](KO-UO-Topic-shops-vendors#uo-autosell) |
| Shop List | [UO.GetShopList](KO-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.Shop](KO-UO-Topic-shops-vendors#uo-shop) |
| Prices | [UO.GetPrice](KO-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](KO-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](KO-UO-Topic-shops-vendors#uo-masspricemove) |
| VendorMenu | [UO.VendorMenu](KO-UO-Topic-shops-vendors#uo-vendormenu) |
| SendShopReply | [UO.SendShopReply](KO-UO-Topic-shops-vendors#uo-sendshopreply) |

<a id="все-команды-темы"></a>
## 모든 테마 명령

### 구매 / 판매

[UO.Buy](KO-UO-Topic-shops-vendors#uo-buy) · [UO.Sell](KO-UO-Topic-shops-vendors#uo-sell) · [UO.AutoBuy](KO-UO-Topic-shops-vendors#uo-autobuy) · [UO.AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex) · [UO.AutoSell](KO-UO-Topic-shops-vendors#uo-autosell) · [UO.Shop](KO-UO-Topic-shops-vendors#uo-shop) · [UO.GetShopList](KO-UO-Topic-shops-vendors#uo-getshoplist) · [UO.ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist) · [UO.VendorMenu](KO-UO-Topic-shops-vendors#uo-vendormenu) · [UO.SendShopReply](KO-UO-Topic-shops-vendors#uo-sendshopreply)

### 물가

[UO.GetPrice](KO-UO-Topic-shops-vendors#uo-getprice) · [UO.AllPrice](KO-UO-Topic-shops-vendors#uo-allprice) · [UO.MassPriceMove](KO-UO-Topic-shops-vendors#uo-masspricemove)

### 지연

[UO.GetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-getautobuydelay) · [UO.GetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-getautoselldelay) · [UO.SetAutoBuyDelay](KO-UO-Topic-shops-vendors#uo-setautobuydelay) · [UO.SetAutoSellDelay](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

## 주제에 대한 예

각 명령 카드에는 직접 코드, 함수 및 클래스 등 여러 가지 독립적인 시나리오가 있습니다. 다음은 선택된 짧은 시나리오입니다. 제한사항과 전체 분석이 카드에 포함되어 있습니다.

### UO.AllPrice

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-shops-vendors#uo-allprice)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[매개변수, 결과 및 모든 시나리오](KO-UO-Topic-shops-vendors#uo-masspricemove)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## 전체 명령 참조

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uo-allprice) · [Русский](RU-UO-Topic-shops-vendors#uo-allprice) · [English](EN-UO-Topic-shops-vendors#uo-allprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-allprice) · [Français](FR-UO-Topic-shops-vendors#uo-allprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-allprice) · [Español](ES-UO-Topic-shops-vendors#uo-allprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-allprice) · [日本語](JA-UO-Topic-shops-vendors#uo-allprice) · [한국어](KO-UO-Topic-shops-vendors#uo-allprice)

<a name="uo-allprice-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

공급업체의 인벤토리에 품목을 배치한 후 자동 가격 입력을 활성화합니다. 팀은 아이템 자체를 가지고 다니지 않습니다. 먼저 모드를 켠 다음 항목을 드래그하세요. 가격은 해당 서버 요청 후에만 전송됩니다. 두 번째 매개변수는 항목의 TYPE를 필터링합니다.

<a name="uo-allprice-매개변수"></a>
### 매개변수

- `price` — 첫 번째 매개변수는 0부터 2147483647까지 노출된 전체 아이템/스택의 전체 가격입니다. 125는 가격 125를 의미합니다. 0 - 확실히 가격이 0입니다(서버에서 허용하는 경우 무료). 종료되지 않습니다. 음수 값은 모드를 끕니다. 인수가 없는 UO.AllPrice()을 권장합니다.
- `type` — 두 번째 선택 매개변수는 TYPE/Graphic(0부터 65535까지), 숫자 또는 16진수 문자열(예: 0x0EED)입니다. 0 또는 부재 - 모든 유형. 품목 일련번호 및 개체 이름이 적절하지 않습니다. 색상이 필터링되지 않습니다.

<a name="uo-allprice-반환값"></a>
### 반환값

void: 값이 없습니다. 활성화 AllPrice는 활성화를 보고합니다. 전송된 가격 라인은 서버에서 확인한 가격을 수락한 것이 아니라 응답이 전송되었음을 나타냅니다.

<a name="uo-allprice-동작"></a>
### 동작

- 모드는 꺼질 때까지 후속 전송에 적용됩니다. 포함/이전 전에 이미 보류 중인 가격 요청은 자동으로 채워지지 않습니다. 공급업체/매장 이름 변경 요청에 응답하지 않습니다.
- 컨테이너가 클라이언트에 알려진 다른 문자/NPC에 속해야 합니다. 판매자 관리 권한과 가격 수용 여부는 서버에서 확인합니다. 캐릭터의 일반 배낭, 지상의 상자, 대지는 자동 가격을 받지 않습니다.
- 표준 공급업체의 경우 cliloc 1043303 가격 요청은 고객의 언어에 관계없이 인식됩니다. 가격 입력, 가격 입력, 가격 입력, 가격 입력 또는 가격 입력으로 시작하는 시스템 텍스트 프롬프트도 지원됩니다. 수동 응답을 위해 알 수 없는 초대가 남아 있습니다.
- ASCII 및 유니코드 서버 쿼리가 지원됩니다. 10초 이내에 초대장이 도착하지 않으면 지연된 답변이 취소됩니다. 대량 전송 중에는 대기열도 중지됩니다. 이미 보낸 답장은 회수되지 않습니다.
- 다른 TYPE 품목은 가격을 받지 않습니다. MassMove이 활성화된 경우 다음 제출은 가격 요청이 처리될 때까지 기다립니다. 알 수 없거나 부적절한 요청은 항목이 섞이는 것을 방지하기 위해 대기열을 중지합니다.
- AllPrice()는 보류 가격을 지우고 모드를 끕니다. TerminateAll(), 종료, 사망, 카드 변경 시에도 자동 가격이 재설정됩니다. 이 명령은 이미 나열된 제품의 가격을 변경하지 않습니다.

<a name="uo-allprice-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-allprice-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-모든-유형의-후속-항목에-대한-단일-가격---직접-스크립트"></a>
#### 1. 모든 유형의 후속 항목에 대한 단일 가격 - 직접 스크립트

**매개변수와 실행 흐름:**

- 가격=125 — 각 품목의 전체 가격. type 없음: 모든 유형이 적합합니다.
- 출시 후 공급업체의 인벤토리에 항목을 수동으로 추가하세요. 고객은 가격 요청에 125로 응답합니다. 각 후속 품목은 꺼질 때까지 동일한 가격을 받습니다.
- Print 동작만 기억합니다. 이 절차 자체는 아무것도 전송하지 않습니다.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-특정-유형에-대해서만-자동-가격---스크립트-기능"></a>
#### 2. 특정 유형에 대해서만 자동 가격 - 스크립트 기능

**매개변수와 실행 흐름:**

- salePrice는 가격=250로 전송됩니다. itemType은 별도의 상품의 serial가 아닌 type=0x0F7A로 전송됩니다.
- 가격 250은 표시되는 전체 스택을 나타냅니다. 이 명령은 가격에 그 안에 포함된 단위 수를 곱하지 않습니다.
- 다른 유형은 자동 응답 없이 유지됩니다. 이러한 경우 가격을 수동으로 입력하거나 다른 필터를 사용하여 AllPrice를 포함하세요.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-무료로-항목을-명시적으로-노출---스크립트-클래스"></a>
#### 3. 무료로 항목을 명시적으로 노출 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 가격=0 — 0 문자열을 서버에 가격으로 보냅니다. 이것은 대화를 취소하거나 종료하는 것이 아닙니다.
- type=0x0F7A는 무료 가격을 이 유형으로 제한합니다. 무료 판매의 동작은 서버 규칙에 따라 다릅니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-자동-가격-책정-비활성화---직접-스크립트"></a>
#### 4. 자동 가격 책정 비활성화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수 없음: 모드가 꺼지고 보류 중인 응답이 삭제됩니다.
- 서버가 이미 설정한 가격은 변경되지 않습니다. 사용자는 다음 가격 요청을 직접 작성합니다.

<a name="uo-allprice-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**매개변수:** `price` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**매개변수:** `price` (Any), `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](KO-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="uo-autobuy-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

<a name="uo-autobuy-매개변수"></a>
### 매개변수

- `itemType` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `itemColor` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 필수의.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 필수의.

<a name="uo-autobuy-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

<a name="uo-autobuy-동작"></a>
### 동작

- 모든 3 인수가 필요합니다. 이는 대기 기능이 아닌 규칙 설정입니다.
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)는 두 자동화를 완전히 재설정합니다.

<a name="uo-autobuy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-autobuy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AutoBuy");
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-1-시약-1개-구매-준비---직접-스크립트"></a>
#### 1. 시약 1개 구매 준비 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F7A - graphic 시약, ID NPC 아님. 수량 - 1; 색상 - 무엇이든. 이 양식에는 가격 상한선이 명시되어 있지 않습니다. 스크립트 자체는 아무 말도 하지 않고 스토어를 열지도 않습니다. 이 규칙은 변경/비활성화할 때까지 후속 문장에 계속 적용됩니다.

```csharp
UO.AutoBuy(0x0F7A, -1, 1);
```

<a name="uo-autobuy-2-단일-매장-제안에-대한-시약-공급-설정---스크립트-기능"></a>
#### 2. 단일 매장 제안에 대한 시약 공급 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 20 - 최대 1개 매장 응답으로, “20까지 수량을 가져오세요”가 아닙니다. AutoBuy에는 가격 및 이름 인수가 없습니다. 필요한 경우 AutoBuyEx를 사용하세요. 전체 예제는 아래 링크에서 확인할 수 있습니다. 상품 부족, 돈 및 서버 규칙에 따라 결과가 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0F7A, 0, 20);
    return null;
}
```

<a name="uo-autobuy-3-다른-목록을-재설정하지-않고-선택한-규칙-제거---스크립트-클래스"></a>
#### 3. 다른 목록을 재설정하지 않고 선택한 규칙 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 어시스턴트는 graphic을 수락합니다. AnyHue가 포함된 기본 규칙만 삭제됩니다. 개별 규칙 hue=0은 유지됩니다. 이미 서버로 전송된 거래는 취소되지 않습니다. 정확한 색상을 제거하려면 규칙을 생성한 것과 동일한 hue를 전달하세요.

<a name="uo-autobuy-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-autobuy-uoautobuyitemtype-itemcolor-quantity--uoautobuyanyanyany"></a>
#### `UO.AutoBuy(itemType, itemColor, quantity)` — `UO.AutoBuy(Any,Any,Any)`

**매개변수:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-9#helper-93e8a14e717f019c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "autobuy":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), 0, string.Empty); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="uo-autobuyex-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

<a name="uo-autobuyex-매개변수"></a>
### 매개변수

- `itemType` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `itemColor` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 필수의.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 필수의.
- `price` — 전체 거래가 아닌 한 단위의 최대 가격입니다. 0/음수 – 가격 상한선이 없습니다. 플러스 한도보다 비싼 제품은 통과가 허용됩니다. 가격은 서버에서 거래되거나 변경되지 않습니다. 필수의.
- `name` — PRODUCT 이름의 하위 문자열이며 대소문자를 구분하지 않습니다. 가장자리 공백이 제거되고 빈 줄 - 필터가 없습니다. 이는 판매자의 이름이나 목록의 이름이 아닙니다. 예를 들어, "Black Pearl"은 서버가 정확히 그러한 이름을 보낸 경우 매장 위치의 텍스트를 확인합니다. 필수의.

<a name="uo-autobuyex-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

<a name="uo-autobuyex-동작"></a>
### 동작

- 모든 5 인수가 필요합니다. 이는 대기 기능이 아닌 규칙 설정입니다.
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)는 두 자동화를 완전히 재설정합니다.

<a name="uo-autobuyex-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-autobuyex-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AutoBuyEx");
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-1-시약-1개-구매-준비---직접-스크립트"></a>
#### 1. 시약 1개 구매 준비 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F7A - graphic 시약, ID NPC 아님. 수량 - 1; 색상 - 무엇이든. 단위당 가격 상한선 5. 스크립트 자체는 아무 말도 하지 않고 스토어를 열지도 않습니다. 이 규칙은 변경/비활성화할 때까지 후속 문장에 계속 적용됩니다.

```csharp
UO.AutoBuyEx(0x0F7A, -1, 1, 5, "");
```

<a name="uo-autobuyex-2-단일-매장-제안에-대한-시약-공급-설정---스크립트-기능"></a>
#### 2. 단일 매장 제안에 대한 시약 공급 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 20 - 한 매장 응답에서 최대값이며, "수량을 20로 가져오세요"가 아닙니다. 5 — 단위당 가격, "Black Pearl" — 제품 이름의 하위 문자열입니다. 서버가 시약을 다르게 호출하는 경우 필터를 변경하거나 ""를 전달하십시오. 상품 부족, 돈 및 서버 규칙에 따라 결과가 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuyEx(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-autobuyex-3-다른-목록을-재설정하지-않고-선택한-규칙-제거---스크립트-클래스"></a>
#### 3. 다른 목록을 재설정하지 않고 선택한 규칙 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 어시스턴트는 graphic을 수락합니다. AnyHue가 포함된 기본 규칙만 삭제됩니다. 개별 규칙 hue=0은 유지됩니다. 이미 서버로 전송된 거래는 취소되지 않습니다. 정확한 색상을 제거하려면 규칙을 생성한 것과 동일한 hue를 전달하세요.

<a name="uo-autobuyex-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.AutoBuyEx(itemType, -1, 0, 0, "");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autobuyex-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-autobuyex-uoautobuyexitemtype-itemcolor-quantity-price-name--uoautobuyexanyanyanyanyany"></a>
#### `UO.AutoBuyEx(itemType, itemColor, quantity, price, name)` — `UO.AutoBuyEx(Any,Any,Any,Any,Any)`

**매개변수:** `itemType` (Any), `itemColor` (Any), `quantity` (Any), `price` (Any), `name` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-6#helper-66e07c7a9ac06227).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](KO-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "autobuyex":

                    bridge.SetAutoBuyRule(Arg(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="uo-autosell-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 판매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

<a name="uo-autosell-매개변수"></a>
### 매개변수

- `itemType` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `itemColor` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 필수의.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 필수의.

<a name="uo-autosell-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

<a name="uo-autosell-동작"></a>
### 동작

- 모든 3 인수가 필요합니다. 이는 대기 기능이 아닌 규칙 설정입니다.
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)는 두 자동화를 완전히 재설정합니다.

<a name="uo-autosell-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-autosell-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.AutoSell");
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-1-단검-1개-판매-허용---직접-스크립트"></a>
#### 1. 단검 1개 판매 허용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F51 - graphic 단검, 임의 hue, 1 - 문장당 하나. 팀에서는 특정 serial를 선택하지 않으며 항목의 유용성/가치를 테스트하지 않습니다. 아이템의 정확한 type/색상을 선택하세요.

```csharp
UO.AutoSell(0x0F51, -1, 1);
```

<a name="uo-autosell-2-특정-색상의-로브만-판매하는-것은-스크립트의-기능입니다"></a>
#### 2. 특정 색상의 로브만 판매하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 0x1F03는 표준 graphic 로브의 예시이고, 0x0044는 hue의 예시입니다. 둘 다 귀하의 제품으로 교체하십시오. 5 — 가격이 아닌 단위; 최소 가격 및 이름 매개변수 Sell/AutoSell는 허용되지 않습니다. 서버는 판매 제안에 해당 품목을 포함해야 합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoSell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-autosell-3-npc로-이동하기-전에-두-가지-유형의-판매를-비활성화합니다---스크립트-클래스"></a>
#### 3. NPC로 이동하기 전에 두 가지 유형의 판매를 비활성화합니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 프로시저 이름은 임의적입니다. itemType 및 hue는 해당 매개변수입니다. 기타 규칙, 구매 및 사용자 지정 명명 목록은 유지됩니다. 활성화된 다른 목록에서도 이러한 항목을 판매하는 경우 설정을 통해 해당 목록의 해당 규칙을 비활성화하세요.

<a name="uo-autosell-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        RemoveSaleRule(0x0F51, -1);
        RemoveSaleRule(0x1F03, 0x0044);
        return null;
    }

    void RemoveSaleRule(dynamic itemType, dynamic hue)
    {
        UO.AutoSell(itemType, hue, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-autosell-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-autosell-uoautosellitemtype-itemcolor-quantity--uoautosellanyanyany"></a>
#### `UO.AutoSell(itemType, itemColor, quantity)` — `UO.AutoSell(Any,Any,Any)`

**매개변수:** `itemType` (Any), `itemColor` (Any), `quantity` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-fc46178a6c1a60e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](KO-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "autosell":

                    bridge.SetAutoSellRule(Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="uo-buy-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Buy(object? @type);
void UO.Buy(object? @type, object? color);
void UO.Buy(object? @type, object? color, object? quantity);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? @type, object? color, object? quantity, object? maxPrice, object? name);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 구매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

<a name="uo-buy-매개변수"></a>
### 매개변수

- `type` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `color` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 기본값은 1입니다.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 기본값은 1입니다.
- `maxPrice` — 전체 거래가 아닌 한 단위의 최대 가격입니다. 0/음수 – 가격 상한선이 없습니다. 플러스 한도보다 비싼 제품은 통과가 허용됩니다. 가격은 서버에서 거래되거나 변경되지 않습니다. 기본값은 0입니다.
- `name` — PRODUCT 이름의 하위 문자열이며 대소문자를 구분하지 않습니다. 가장자리 공백이 제거되고 빈 줄 - 필터가 없습니다. 이는 판매자의 이름이나 목록의 이름이 아닙니다. 예를 들어, "Black Pearl"은 서버가 정확히 그러한 이름을 보낸 경우 매장 위치의 텍스트를 확인합니다. 기본값은 빈 문자열입니다.

<a name="uo-buy-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

<a name="uo-buy-동작"></a>
### 동작

- Buy는 1에서 5 인수를 허용합니다. 오른쪽에 누락됨 색상=-1, 수량=1, maxPrice=0, name="".
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)는 두 자동화를 완전히 재설정합니다.

<a name="uo-buy-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-buy-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Buy");
UO.Buy(0x0F7A);
```

<a name="uo-buy-1-시약-1개-구매-준비---직접-스크립트"></a>
#### 1. 시약 1개 구매 준비 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F7A - graphic 시약, ID NPC 아님. 수량 - 1; 색상 - 무엇이든. 이 양식에는 가격 상한선이 명시되어 있지 않습니다. 스크립트 자체는 아무 말도 하지 않고 스토어를 열지도 않습니다. 이 규칙은 변경/비활성화할 때까지 후속 문장에 계속 적용됩니다.

```csharp
UO.Buy(0x0F7A);
```

<a name="uo-buy-2-단일-매장-제안에-대한-시약-공급-설정---스크립트-기능"></a>
#### 2. 단일 매장 제안에 대한 시약 공급 설정 - 스크립트 기능

**매개변수와 실행 흐름:**

- 20 - 한 매장 응답에서 최대값이며, "수량을 20로 가져오세요"가 아닙니다. 5 — 단위당 가격, "Black Pearl" — 제품 이름의 하위 문자열입니다. 서버가 시약을 다르게 호출하는 경우 필터를 변경하거나 ""를 전달하십시오. 상품 부족, 돈 및 서버 규칙에 따라 결과가 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl");
    return null;
}
```

<a name="uo-buy-3-다른-목록을-재설정하지-않고-선택한-규칙-제거---스크립트-클래스"></a>
#### 3. 다른 목록을 재설정하지 않고 선택한 규칙 제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 어시스턴트는 graphic을 수락합니다. AnyHue가 포함된 기본 규칙만 삭제됩니다. 개별 규칙 hue=0은 유지됩니다. 이미 서버로 전송된 거래는 취소되지 않습니다. 정확한 색상을 제거하려면 규칙을 생성한 것과 동일한 hue를 전달하세요.

<a name="uo-buy-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        DisableReagentRule(0x0F7A);
        DisableReagentRule(0x0F84);
        return null;
    }

    void DisableReagentRule(dynamic itemType)
    {
        UO.Buy(itemType, -1, 0);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-buy-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-buy-uobuytype--uobuyany"></a>
#### `UO.Buy(type)` — `UO.Buy(Any)`

**매개변수:** `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color--uobuyanyany"></a>
#### `UO.Buy(type, color)` — `UO.Buy(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity--uobuyanyanyany"></a>
#### `UO.Buy(type, color, quantity)` — `UO.Buy(Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `quantity` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice--uobuyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice)` — `UO.Buy(Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<a name="uo-buy-uobuytype-color-quantity-maxprice-name--uobuyanyanyanyanyany"></a>
#### `UO.Buy(type, color, quantity, maxPrice, name)` — `UO.Buy(Any,Any,Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `quantity` (Any), `maxPrice` (Any), `name` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-0#helper-0a3dd67c724297a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyRule`](KO-Runtime-Helpers-7#helper-726bf434367a64c1): `bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(4)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "buy":

                    bridge.SetAutoBuyRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1, arguments.Length > 3 ? Arg(3) : 0, arguments.Length > 4 ? Text(4) : string.Empty);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uo-clearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-clearshoplist) · [English](EN-UO-Topic-shops-vendors#uo-clearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-clearshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-clearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-clearshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-clearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-clearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-clearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-clearshoplist)

<a name="uo-clearshoplist-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.ClearShopList();
```

활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

<a name="uo-clearshoplist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-clearshoplist-반환값"></a>
### 반환값

void - 반환 값이 없습니다.

<a name="uo-clearshoplist-동작"></a>
### 동작

- BackNewbieAutoBuyRules 및 BackNewbieAutoSellRules을 지우고 공유 AutoBuy/AutoSell를 끄고 OptionsGump를 업데이트하고 프로필을 저장합니다. 전리품 목록은 변경되지 않습니다. 프로필이 없으면 빈 작업이 제공됩니다.

<a name="uo-clearshoplist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-clearshoplist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.ClearShopList");
UO.ClearShopList();
```

<a name="uo-clearshoplist-1-상태-지우기---직접-스크립트"></a>
#### 1. 상태 지우기 - 직접 스크립트

**매개변수와 실행 흐름:**

- 활성 프로필의 자동 구매 및 판매 규칙을 제거합니다.

```csharp
UO.ClearShopList();
```

<a name="uo-clearshoplist-2-설정-후-지우기---스크립트-기능"></a>
#### 2. 설정 후 지우기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 나머지 거래 규칙과 함께 붕대 구매 규칙을 제거합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

<a name="uo-clearshoplist-3-재제거---스크립트-클래스"></a>
#### 3. 재제거 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 빈 세트를 지우는 것은 허용되며 새 설정을 생성하지 않습니다.

<a name="uo-clearshoplist-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearshoplist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-clearshoplist-uoclearshoplist--uoclearshoplist"></a>
#### `UO.ClearShopList()` — `UO.ClearShopList()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-8#helper-87168b9cbcf46ef5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearAutoShopRules`](KO-Runtime-Helpers-C#helper-c1920a4db418e1d5): `bridge.ClearAutoShopRules()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "clearshoplist":

                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-getautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-getautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautobuydelay)

<a name="uo-getautobuydelay-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetAutoBuyDelay();
```

고객 프로필에서 현재 자동 구매 지연을 읽습니다.

<a name="uo-getautobuydelay-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getautobuydelay-반환값"></a>
### 반환값

int — 현재 지연(밀리초)입니다. setter가 쓰는 값은 0…65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

<a name="uo-getautobuydelay-동작"></a>
### 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.

<a name="uo-getautobuydelay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getautobuydelay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetAutoBuyDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautobuydelay-1-현재-지연-표시---직접-스크립트"></a>
#### 1. 현재 지연 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 지연 — 밀리초 단위의 시간입니다.
- 값은 호출 당시의 프로필을 반영합니다. 저장된 var는 추후 업데이트되지 않습니다.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautobuydelay-2-설정-변경-및-제한값-읽기---스크립트-기능"></a>
#### 2. 설정 변경 및 제한값 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 세터는 70000 ms를 얻습니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
- 프로필이 로드될 때 실제에는 65535가 포함되어야 합니다. Getter는 원래 인수 70000 대신 실제 제한된 값을 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautobuydelay-3-0-지연과-0이-아닌-지연-구별---시나리오-클래스"></a>
#### 3. 0 지연과 0이 아닌 지연 구별 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
- 대기 시간이 0이라고 해서 작업이 완료되었음을 의미하는 것은 아닙니다. 거래 결과는 게임오브젝트를 확인하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautobuydelay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getautobuydelay-uogetautobuydelay--uogetautobuydelay"></a>
#### `UO.GetAutoBuyDelay()` — `UO.GetAutoBuyDelay()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e39f6889d8a752f2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoBuyDelay`](KO-Runtime-Helpers-2#helper-2218d689dd4a99fb): `bridge.GetAutoBuyDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getautobuydelay":

                    return new InjectionValue(bridge.GetAutoBuyDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-getautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-getautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-getautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-getautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-getautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-getautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-getautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-getautoselldelay)

<a name="uo-getautoselldelay-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetAutoSellDelay();
```

고객 프로필에서 현재 자동 판매 지연을 읽습니다.

<a name="uo-getautoselldelay-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getautoselldelay-반환값"></a>
### 반환값

int — 현재 지연(밀리초)입니다. setter가 쓰는 값은 0…65535로 제한됩니다. 0는 추가 지연이 없음을 의미합니다. 이것은 실수가 아닙니다. 로드된 프로필이 없으면 3가 반환됩니다. 읽기는 항목 수량을 반환하거나 거래를 확인하지 않습니다.

<a name="uo-getautoselldelay-동작"></a>
### 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.

<a name="uo-getautoselldelay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getautoselldelay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetAutoSellDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getautoselldelay-1-현재-지연-표시---직접-스크립트"></a>
#### 1. 현재 지연 표시 - 직접 스크립트

**매개변수와 실행 흐름:**

- 논쟁이 없습니다. 지연 — 밀리초 단위의 시간입니다.
- 값은 호출 당시의 프로필을 반영합니다. 저장된 var는 추후 업데이트되지 않습니다.

```csharp
var delay = UO.GetAutoSellDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

<a name="uo-getautoselldelay-2-설정-변경-및-제한값-읽기---스크립트-기능"></a>
#### 2. 설정 변경 및 제한값 읽기 - 스크립트 기능

**매개변수와 실행 흐름:**

- 세터는 70000 ms를 얻습니다. 허용되는 최대값은 65535입니다. 이 예에서는 프로필 설정을 변경합니다.
- 프로필이 로드될 때 실제에는 65535가 포함되어야 합니다. Getter는 원래 인수 70000 대신 실제 제한된 값을 반환합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(70000);
    var actual = UO.GetAutoSellDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

<a name="uo-getautoselldelay-3-0-지연과-0이-아닌-지연-구별---시나리오-클래스"></a>
#### 3. 0 지연과 0이 아닌 지연 구별 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 0은 명시적으로 확인됩니다. 이 예에서는 프로필을 변경하지 않습니다.
- 대기 시간이 0이라고 해서 작업이 완료되었음을 의미하는 것은 아닙니다. 거래 결과는 게임오브젝트를 확인하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var current = UO.GetAutoSellDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getautoselldelay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getautoselldelay-uogetautoselldelay--uogetautoselldelay"></a>
#### `UO.GetAutoSellDelay()` — `UO.GetAutoSellDelay()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-2#helper-2098720bb3eed1b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAutoSellDelay`](KO-Runtime-Helpers-3#helper-317a2f2f2d849370): `bridge.GetAutoSellDelay()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getautoselldelay":

                    return new InjectionValue(bridge.GetAutoSellDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uo-getprice) · [Русский](RU-UO-Topic-shops-vendors#uo-getprice) · [English](EN-UO-Topic-shops-vendors#uo-getprice) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getprice) · [Français](FR-UO-Topic-shops-vendors#uo-getprice) · [Italiano](IT-UO-Topic-shops-vendors#uo-getprice) · [Español](ES-UO-Topic-shops-vendors#uo-getprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getprice) · [日本語](JA-UO-Topic-shops-vendors#uo-getprice) · [한국어](KO-UO-Topic-shops-vendors#uo-getprice)

<a name="uo-getprice-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetPrice(object? objID);
```

serial 항목에 대해 클라이언트에게 알려진 Item.Price를 읽습니다.

<a name="uo-getprice-매개변수"></a>
### 매개변수

- `objID` — self/backpack/lasttarget/저장된 객체의 객체 일련번호 또는 지원되는 이름입니다. 숫자 문자열과 0x 문자열은 런타임에 의해 해결됩니다.

<a name="uo-getprice-반환값"></a>
### 반환값

int — uint Item.Price가 int로 변환되는지 확인되지 않음. 누락된 항목은 0를 제공합니다. 2147483647 이상의 가격은 음수 int로 표시됩니다.

<a name="uo-getprice-동작"></a>
### 동작

- 팀은 벤더 제안을 요청하지 않습니다. 값은 클라이언트가 이전에 수신한 데이터에 따라 달라집니다. 0은 가격을 알 수 없거나 가격이 0이거나 품목이 없음을 나타낼 수 있습니다. 객체를 테스트하려면 Exists를 사용하세요.

<a name="uo-getprice-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getprice-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-선택한-항목의-가격---직접-스크립트"></a>
#### 1. 선택한 항목의 가격 - 직접 스크립트

**매개변수와 실행 흐름:**

- 결과는 캐시된 Item.Price입니다.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-zero-serial--스크립트-기능"></a>
#### 2. Zero serial – 스크립트 기능

**매개변수와 실행 흐름:**

- 누락된 항목은 0를 제공합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-가격-스냅샷---스크립트-클래스"></a>
#### 3. 가격 스냅샷 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 새로운 호출만이 모델을 다시 읽습니다. 일시 중지 자체는 가격을 요구하지 않습니다.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**매개변수:** `objID` (Any)

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](KO-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uo-getshoplist) · [Русский](RU-UO-Topic-shops-vendors#uo-getshoplist) · [English](EN-UO-Topic-shops-vendors#uo-getshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uo-getshoplist) · [Français](FR-UO-Topic-shops-vendors#uo-getshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uo-getshoplist) · [Español](ES-UO-Topic-shops-vendors#uo-getshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-getshoplist) · [日本語](JA-UO-Topic-shops-vendors#uo-getshoplist) · [한국어](KO-UO-Topic-shops-vendors#uo-getshoplist)

<a name="uo-getshoplist-c-시그니처"></a>
### C# 시그니처

```csharp
dynamic UO.GetShopList();
```

NPC 판매자의 마지막 활성 제안 제품을 읽습니다. 매수, 매도 전 종류, 수량, 가격을 확인할 수 있습니다.

<a name="uo-getshoplist-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-getshoplist-반환값"></a>
### 반환값

string 배열 — 문자열 배열, 0의 인덱스. 각 줄: serial|graphic|hue|금액|가격|이름. 일련번호 - ID 특정 위치, graphic - 유형, hue - 색상; 처음 세 필드는 0x 형식으로 작성됩니다. 금액 — 창의 초안을 뺀 사용 가능한 단위, 가격 — 한 단위의 가격, 이름 — 이름. 이것은 serial 목록도 아니고 bool 목록도 아닙니다. 제안이 없으면 배열은 비어 있습니다. 이름에는 |가 포함될 수 있습니다. 처음 5개의 구분 기호는 필드를 정의하고 나머지는 이름입니다.

<a name="uo-getshoplist-동작"></a>
### 동작

- 먼저 일반적인 게임 동작으로 원하는 NPC에서 구매 또는 판매를 열고 서버가 제공할 때까지 기다립니다. 이 팀 자체는 판매자를 찾지 않으며, 거래를 시작하지 않으며, 개인 공급업체에 가격을 설정하지 않으며, 상자 간에 항목을 이동하지 않습니다. 판매자의 ID은 매개변수로 전달되지 않습니다. 여러 제안이 있는 경우 마지막 제안이 사용됩니다.
- 관리자에서 제안은 게임 세션에 저장됩니다. 그래픽 클라이언트를 닫으면 제안서와 초안이 저장되고, 열면 창이 복원됩니다. 상점 자체를 닫거나 응답하거나 서버를 닫거나 연결을 끊으면 제안이 제거됩니다. 자동 구매/자동 판매 Bad Newbie는 스크립트 전에 처리할 수 있습니다.
- 읽기에서는 서버에 요청을 보내지 않습니다. 이는 이미 받은 공급의 스냅샷이며 NPC의 현재 재고를 보장하는 것이 아닙니다. 수량 필드는 행/스택 수가 아닌 단위를 반영합니다. ArrayLength(행)은 위치를 계산합니다. 여기 가격은 GetShopList입니다. SendShopReply는 가격을 받아들이지 않습니다.
- 명시적 목록은 초안을 대체하며 추가되지 않습니다. 하나를 반복하면 serial 수량이 추가됩니다. 총 금액은 제안에 포함된 품목의 총 수량에 따라 제한됩니다. 알 수 없는 serial, 수량이 부정확하거나 양수가 아닌 경우 제출하기 전에 전체 응답을 거부하고 제안을 저장합니다. 문장이 없으면 SendShopReply는 오류를 보고합니다. "0" 줄은 실행 취소 명령이 아닙니다. 사용 "".

<a name="uo-getshoplist-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-getshoplist-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

한 번의 호출 결과를 저널에 표시합니다. 숫자를 `bool`로 변환하지 않으며, 배열이면 요소 수를 표시합니다.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-첫-번째-위치-구문-분석---직접-스크립트"></a>
#### 1. 첫 번째 위치 구문 분석 - 직접 스크립트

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

<a name="uo-getshoplist-2-붕대를-최대-10개까지-한정-가격으로-구매---스크립트-기능"></a>
#### 2. 붕대를 최대 10개까지 한정 가격으로 구매 - 스크립트 기능

**매개변수와 실행 흐름:**

- 사전 오픈 구매 제안에만 해당됩니다. 0x0E21 — 붕대, 5 — 최대 단가, 10 — 필수 수량. 첫 번째 적절한 위치를 차지합니다. 문장에서 정확한 serial를 읽습니다. 코드는 구매 자체를 시작하지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-getshoplist-3-선택한-유형의-가용-재고-계산---시나리오-클래스"></a>
#### 3. 선택한 유형의 가용 재고 계산 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 보조 기능은 전체적으로 제공됩니다. 지정된 유형의 모든 위치의 금액 필드를 합산합니다. 절이 비어 있으면 0를 반환합니다. 이는 캐릭터의 동물이나 아이템 수가 아닌 사용 가능한 유닛 수입니다.

<a name="uo-getshoplist-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**매개변수:** 매개변수가 없습니다.

**결과:** `dynamic` / `Any`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](KO-Runtime-Helpers-3#helper-379443e621178acc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](KO-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uo-masspricemove) · [Русский](RU-UO-Topic-shops-vendors#uo-masspricemove) · [English](EN-UO-Topic-shops-vendors#uo-masspricemove) · [Deutsch](DE-UO-Topic-shops-vendors#uo-masspricemove) · [Français](FR-UO-Topic-shops-vendors#uo-masspricemove) · [Italiano](IT-UO-Topic-shops-vendors#uo-masspricemove) · [Español](ES-UO-Topic-shops-vendors#uo-masspricemove) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-masspricemove) · [日本語](JA-UO-Topic-shops-vendors#uo-masspricemove) · [한국어](KO-UO-Topic-shops-vendors#uo-masspricemove)

<a name="uo-masspricemove-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

공급업체 재고의 자동 가격 책정을 통해 하나의 TYPE 품목을 대량으로 이전할 수 있습니다. 소스는 첫 번째 수동 전송에 의해 결정됩니다. 각 스택은 완전히 전송되며 하나의 항목으로 간주됩니다. 가격을 요청한 후 클라이언트는 응답하고 그 후에야 대기열을 계속합니다.

<a name="uo-masspricemove-매개변수"></a>
### 매개변수

- `delay` — 첫 번째 매개변수는 전송 요청 간 지연 시간(밀리초)으로, 0부터 2147483647까지의 정수입니다. 350는 0,35초를 의미합니다. 0를 사용하면 게임 프레임당 다음 캐리가 하나만 전송됩니다. GrabDelay에는 지연이 추가되지 않습니다. 음수 값은 모드를 비활성화하고 대기열을 지웁니다. 끄려면 명확한 UO.MassPriceMove() 표기가 선호됩니다.
- `quantity` - 두 번째 매개변수는 첫 번째 수동 전송을 포함한 개별 항목(항목)의 총 한도입니다. 하나의 스택/스택은 내부 수량에 관계없이 하나의 품목으로 간주됩니다. 50는 최대 50 전체 스택 또는 50 단일 항목을 의미합니다. 스택은 이 제한으로 분할되지 않습니다. 0 - 모든 적합한 항목. 음수 값은 허용되지 않습니다.
- `type` - 세 번째 매개변수는 아이템 유형 코드(그래픽/유형), 정수 0..65535(예: 0x0EED 또는 금의 경우 "0x0EED" 문자열)입니다. 이것은 serial/ID도 아니고 이름 AddObject도 아닙니다. 0 첫 번째 수동 전송으로 유형을 결정합니다. 명시적 유형을 사용하면 다른 유형을 드래그해도 대기열이 활성화되지 않습니다. 모드는 적합한 항목을 계속해서 기다립니다.
- `price` — 네 번째 필수 매개변수는 표시된 각 전체 항목/스택에 대한 전체 가격 0..2147483647입니다. 0는 무료, 종료 없음을 의미합니다. 마이너스 가격은 거부됩니다.
- `destination` - 다섯 번째 선택 매개변수는 serial 또는 공급업체 인벤토리에 저장된 컨테이너 이름입니다. 없으면 수동 재설정에서 가져옵니다. 일반 배낭, 지상에 있는 상자, 목적지=0는 여기에서 벗어나 지상에서는 가격을 책정하는 것이 불가능합니다.
- `x` — 여섯 번째 매개변수는 공급업체 컨테이너 내부의 X입니다. 자동 배치의 경우 -1 또는 65535이고, 그렇지 않은 경우 0..65535입니다. Y 및 Z와 함께만 표시됩니다.
- `y` - 일곱 번째 매개변수 - 공급업체 컨테이너 내부 Y: -1/65535 자동 배치용, 그렇지 않은 경우 0..65535. X 및 Z와 함께만 표시됩니다.
- `z` — 여덟 번째 매개변수는 높이 -128..127이며, 컨테이너 내부는 일반적으로 0입니다. 명시적인 X/Y/Z가 없으면 지정된 대상과 함께 -1,-1,0가 사용됩니다. 수동으로 할당하면 재설정 위치가 적용됩니다.

<a name="uo-masspricemove-반환값"></a>
### 반환값

void: 값이 없습니다. MassPriceMove를 활성화하면 수동 샘플 대기가 활성화됩니다. 전송 및 가격 메시지는 제출된 요청을 나타내지만 서버 승인을 보장하지는 않습니다.

<a name="uo-masspricemove-동작"></a>
### 동작

- 0, 4, 5 또는 8 인수가 포함된 양식입니다. 정확한 순서: 지연, 수량, type, 가격, 목적지, x, y, z. 부분 좌표 트리플은 지원되지 않습니다.
- 먼저 명령을 호출한 다음 해당 항목 전체를 선택하여 드래그합니다. 0를 입력하면 이를 기억합니다 TYPE; 명시적 유형은 다른 유형의 수동 래핑을 건너뜁니다. 소스는 항상 첫 번째로 적합한 항목에서 가져옵니다.
- 수량에는 첫 번째 수동 항목이 포함됩니다. 50는 스택의 50 유닛이 아니라 100의 50 전체 스택을 의미합니다. 0 - 적합한 모든 직선 개체. 색상은 필터링되지 않으며 중첩된 컨테이너는 확장되지 않습니다.
- ASCII/유니코드 및 10초 대기를 포함하여 AllPrice 가격 요청 인식 규칙이 적용됩니다. 일시 중지 지연 - 최소 간격: 느린 서버는 가격을 혼동하지 않도록 간격을 늘립니다.
- 일반 모드 AllPrice를 활성화할 필요가 없습니다. 이 작업의 가격은 AllPrice보다 우선합니다. 대기열 중에 가격을 변경하거나(AllPrice) 추가 항목을 수동으로 전송하는 것은 권장되지 않습니다. 알 수 없는 응답이나 서버 오류로 인해 대기열이 중단됩니다.
- MassPriceMove()는 현재 전송 대기열을 끄고 보류 중인 가격 응답을 취소합니다. 일반 AllPrice은 별도로 활성화된 경우 유지됩니다. TerminateAll()는 두 모드를 모두 끕니다. 이는 MassMove와 공통된 대기열입니다. 새 활성화가 이전 활성화를 대체합니다.
- 가격 요청이 인식되지 않으면 명령은 수동 입력을 위한 대화 상자를 종료하고 추가 전송을 중지합니다. 서버 장애, 사망, 맵 변경, 사용할 수 없는 아이템/컨테이너도 작동을 멈춥니다.
- 모드가 첫 번째 마우스 드래그를 기다리는 동안 동일한 명령을 올바르게 반복적으로 호출하면 대기가 꺼집니다. 비활성화 MassMove/MassPriceMove가 게임 창에 직접 나타납니다. 다음 호출은 모드를 다시 켭니다. 첫 번째 전송 후 인수 없는 형식을 사용하여 나머지 대기열을 중지합니다. 이미 전송된 요청은 롤백되지 않습니다.

<a name="uo-masspricemove-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-masspricemove-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-가격으로-50-스택을-이동하고-마우스로-유형을-결정---직접-스크립트"></a>
#### 1. 가격으로 50 스택을 이동하고 마우스로 유형을 결정 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지연=350ms; 첫 번째 수동 항목을 포함하여 개별 항목의 수량=50; type=0는 TYPE 샘플을 기억합니다. 전체 품목당 가격=125.
- 목적지와 좌표가 누락되었습니다. 샘플을 공급업체의 인벤토리로 직접 드래그하세요.
- 원래 스택이 100인 경우 최대 50 전체 스택이 전송됩니다. 각각은 서버 요청 후 가격 125를 받습니다.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-선택한-벤더-백에-알려진-유형의-모든-항목---스크립트-기능"></a>
#### 2. 선택한 벤더 백에 알려진 유형의 모든 항목 - 스크립트 기능

**매개변수와 실행 흐름:**

- AddObject는 Vendor Bag을 선택하라는 메시지를 표시하고 Vendor_bag로 저장합니다. 이것이 ID 목적지입니다. type는 코드 0x0F7A로 유지됩니다.
- 지연=500, 수량=0 무제한, type=0x0F7A, 가격=250, 목적지=vendor_bag.
- X/Y/Z 누락: -1,-1,0. 대기열을 시작하려면 적절한 유형의 항목 하나를 수동으로 드래그합니다. 그것으로부터 원래의 가방이 결정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-8개의-매개변수를-모두-지정하고-백-내부-위치---시나리오-클래스"></a>
#### 3. 8개의 매개변수를 모두 지정하고 백 내부 위치 - 시나리오 클래스

**매개변수와 실행 흐름:**

- 지연=350ms; 수량=10 전체 품목; type=itemType=0x0EED; 가격=1000 각 풀 스택.
- 목적지=vendorBag는 공급업체 가방의 실제 ID입니다. 예를 바꾸세요. 이것은 네 번째 매개변수가 아닌 다섯 번째 매개변수입니다.
- x=60, y=70는 이 가방 안에 있는 곳이고, z=0입니다. 이는 지도상의 캐릭터 좌표가 아닙니다.
- 호출되면 소스에서 적절한 샘플을 수동으로 끌어서 놓습니다. 서버가 배치를 거부하면 추가 요청이 중지됩니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-대기열-취소-및-보류-중인-가격-응답---직접-스크립트"></a>
#### 4. 대기열 취소 및 보류 중인 가격 응답 - 직접 스크립트

**매개변수와 실행 흐름:**

- 인수가 없으면 이 명령은 일반 대량 전송 대기열을 끄고 보류 중인 가격 응답을 지웁니다.
- 서버에서 이미 수락한 가격과 전송은 롤백되지 않습니다. 다른 절차를 중지하고 AllPrice를 별도로 활성화하려면 UO.TerminateAll()를 사용하세요.

<a name="uo-masspricemove-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**매개변수:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**매개변수:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**매개변수:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](KO-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](KO-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](KO-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](KO-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uo-sell) · [Русский](RU-UO-Topic-shops-vendors#uo-sell) · [English](EN-UO-Topic-shops-vendors#uo-sell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sell) · [Français](FR-UO-Topic-shops-vendors#uo-sell) · [Italiano](IT-UO-Topic-shops-vendors#uo-sell) · [Español](ES-UO-Topic-shops-vendors#uo-sell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sell) · [日本語](JA-UO-Topic-shops-vendors#uo-sell) · [한국어](KO-UO-Topic-shops-vendors#uo-sell)

<a name="uo-sell-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Sell(object? @type);
void UO.Sell(object? @type, object? color);
void UO.Sell(object? @type, object? color, object? quantity);
```

현재 Bad Newbie 프로필의 기본 기본 목록에서 자동 판매 규칙을 생성, 업데이트 또는 삭제합니다. 이 명령은 NPC 판매자 제안의 향후 처리를 구성합니다. 구매/판매를 말하지 않으며, 매장을 열지도 않고, 거래를 확인하지도 않습니다. 전체 절차: [스토어 목록](KO-Shop-Lists).

<a name="uo-sell-매개변수"></a>
### 매개변수

- `type` - 그래픽 제품 0..65535: 예: 0x0F7A - Black Pearl, 0x0F51 - 단검. 판매자/아이템의 serial도 아니고 캐릭터의 body도 아닙니다. 음수 또는 65535보다 큰 숫자는 거부됩니다. 여기서 0xFFFF는 특정 graphic이며, 모든 상품의 마스크는 아닙니다.
- `color` — 제품 색상: 음수 또는 0xFFFF — 모두; 0 - 도색되지 않은 항목만 해당됩니다. 정확한 hue을 위해서는 0..65534를 사용하세요. 이 범위를 벗어나는 색상을 사용하지 마십시오. 양수 값은 ushort로 변환됩니다. 기본값은 1입니다.
- `quantity` — 스택 수나 배낭에서 원하는 잔액이 아니라 수신된 한 매장 제안당 상품 UNITS 수입니다. 양성은 65535로 제한됩니다. 0/negative는 기본값에서 일치 규칙 type+color를 제거합니다. 그것은 “전체 수량”이 아닙니다. 기본값은 1입니다.

<a name="uo-sell-반환값"></a>
### 반환값

void - 값이 없습니다. var 결과 = 및 if 없이 별도의 회선으로 호출합니다. 통화 종료는 성공적인 거래가 아닌 설정 종료를 의미합니다. 프로필이 없거나 잘못된 graphic 경우 규칙이 생성되지 않습니다. 오류에 대한 수치 결과가 없습니다. 배낭 내용, 골드, 서버 응답을 통해 실제 거래를 확인하세요.

<a name="uo-sell-동작"></a>
### 동작

- Sell는 1 ~ 3 인수를 허용합니다. 오른쪽 색상=-1, 수량=1 누락.
- 규칙 키는 graphic이고 기본값의 마스크는 hue입니다. 반복 호출은 이 규칙의 수량 및 기타 필드를 대체합니다. 이전 제한 위에 다른 제한을 추가하지 않습니다. 가격/이름이 없으면 이 필드에 대한 이전 제한 사항이 제거됩니다.
- 신규/업데이트됨 활성화=true 규칙. 일반 매수/매도 스위치는 규칙 유무에 따라 설정되며 프로필이 저장됩니다. 비활성화된 기본 목록 자체는 자동으로 활성화되지 않습니다. 일반 모드와 목록 모두 설정에서 활성화되어야 합니다. 다른 명명된 목록은 변경되지 않습니다.
- 상품 목록이 도착하면 처리가 시작됩니다. 한도는 하나의 규칙과 일치하는 행 전체에 걸쳐 지출됩니다. 각 위치에 대해 첫 번째로 일치하는 활성화된 규칙이 사용됩니다. 상점을 다시 열면 규칙이 활성화된 동안 새로운 제안과 새로운 한도가 제공됩니다.
- Bad Newbie와 완벽하게 작동합니다. 클래식에서는 이 자동화가 비활성화되어 있습니다. 매개변수에 이름 NPC 또는 저장된 목록의 이름을 대체하지 마십시오. [AutoBuyEx](KO-UO-Topic-shops-vendors#uo-autobuyex)는 구매 시 가격/이름 필터를 추가합니다. [ClearShopList](KO-UO-Topic-shops-vendors#uo-clearshoplist)는 두 자동화를 완전히 재설정합니다.

<a name="uo-sell-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-sell-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Sell");
UO.Sell(0x0F51);
```

<a name="uo-sell-1-단검-1개-판매-허용---직접-스크립트"></a>
#### 1. 단검 1개 판매 허용 - 직접 스크립트

**매개변수와 실행 흐름:**

- 0x0F51 - graphic 단검, 임의 hue, 1 - 문장당 하나. 팀에서는 특정 serial를 선택하지 않으며 항목의 유용성/가치를 테스트하지 않습니다. 아이템의 정확한 type/색상을 선택하세요.

```csharp
UO.Sell(0x0F51);
```

<a name="uo-sell-2-특정-색상의-로브만-판매하는-것은-스크립트의-기능입니다"></a>
#### 2. 특정 색상의 로브만 판매하는 것은 스크립트의 기능입니다.

**매개변수와 실행 흐름:**

- 0x1F03는 표준 graphic 로브의 예시이고, 0x0044는 hue의 예시입니다. 둘 다 귀하의 제품으로 교체하십시오. 5 — 가격이 아닌 단위; 최소 가격 및 이름 매개변수 Sell/AutoSell는 허용되지 않습니다. 서버는 판매 제안에 해당 품목을 포함해야 합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Sell(0x1F03, 0x0044, 5);
    return null;
}
```

<a name="uo-sell-3-npc로-이동하기-전에-두-가지-유형의-판매를-비활성화합니다---스크립트-클래스"></a>
#### 3. NPC로 이동하기 전에 두 가지 유형의 판매를 비활성화합니다 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 프로시저 이름은 임의적입니다. itemType 및 hue는 해당 매개변수입니다. 기타 규칙, 구매 및 사용자 지정 명명 목록은 유지됩니다. 활성화된 다른 목록에서도 이러한 항목을 판매하는 경우 설정을 통해 해당 목록의 해당 규칙을 비활성화하세요.

<a name="uo-sell-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sell-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-sell-uoselltype--uosellany"></a>
#### `UO.Sell(type)` — `UO.Sell(Any)`

**매개변수:** `type` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](KO-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color--uosellanyany"></a>
#### `UO.Sell(type, color)` — `UO.Sell(Any,Any)`

**매개변수:** `type` (Any), `color` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](KO-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<a name="uo-sell-uoselltype-color-quantity--uosellanyanyany"></a>
#### `UO.Sell(type, color, quantity)` — `UO.Sell(Any,Any,Any)`

**매개변수:** `type` (Any), `color` (Any), `quantity` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-A#helper-a6a019538844062c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellRule`](KO-Runtime-Helpers-D#helper-d55f5268ccb2cbd3): `bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "sell":

                    bridge.SetAutoSellRule(Arg(0), arguments.Length > 1 ? Arg(1) : -1, arguments.Length > 2 ? Arg(2) : 1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uo-sendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uo-sendshopreply) · [English](EN-UO-Topic-shops-vendors#uo-sendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uo-sendshopreply) · [Français](FR-UO-Topic-shops-vendors#uo-sendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uo-sendshopreply) · [Español](ES-UO-Topic-shops-vendors#uo-sendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-sendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uo-sendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uo-sendshopreply)

<a name="uo-sendshopreply-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SendShopReply(object? reply);
```

NPC 판매자의 마지막 활성 제안으로 제품 선택을 보냅니다. 거래 방향은 NPC에서 구매하거나 그에게 판매하는 제안에 따라 결정됩니다.

<a name="uo-sendshopreply-매개변수"></a>
### 매개변수

- `reply` — 문자열: "serial:수량"; 여러 위치는 |, ;로 구분됩니다. 또는 쉼표. 대신 : =이라고 가정해 보겠습니다. 일련번호 - GetShopList의 ID 위치, 소수점 또는 0x, graphic 및 ID 판매자가 아님. 수량은 스택 수가 아닌 양의 정수 1입니다. 그렇지 않으면 1가 사용됩니다. "accept"는 대소문자를 구분하지 않으며 "1"는 초안 창을 확인합니다. 빈 줄은 빈 응답으로 트랜잭션을 취소합니다.

<a name="uo-sendshopreply-반환값"></a>
### 반환값

void - 반환 값이 없습니다. true/false도, 금액도, 구매 확인도 없습니다. 서버는 거래가 유효한지 여부를 결정합니다. 제출 후 업데이트된 아이템이나 골드, 서버 메시지를 확인하세요.

<a name="uo-sendshopreply-동작"></a>
### 동작

- 먼저 일반적인 게임 동작으로 원하는 NPC에서 구매 또는 판매를 열고 서버가 제공할 때까지 기다립니다. 이 팀 자체는 판매자를 찾지 않으며, 거래를 시작하지 않으며, 개인 공급업체에 가격을 설정하지 않으며, 상자 간에 항목을 이동하지 않습니다. 판매자의 ID은 매개변수로 전달되지 않습니다. 여러 제안이 있는 경우 마지막 제안이 사용됩니다.
- 관리자에서 제안은 게임 세션에 저장됩니다. 그래픽 클라이언트를 닫으면 제안서와 초안이 저장되고, 열면 창이 복원됩니다. 상점 자체를 닫거나 응답하거나 서버를 닫거나 연결을 끊으면 제안이 제거됩니다. 자동 구매/자동 판매 Bad Newbie는 스크립트 전에 처리할 수 있습니다.
- 읽기에서는 서버에 요청을 보내지 않습니다. 이는 이미 받은 공급의 스냅샷이며 NPC의 현재 재고를 보장하는 것이 아닙니다. 수량 필드는 행/스택 수가 아닌 단위를 반영합니다. ArrayLength(행)은 위치를 계산합니다. 여기 가격은 GetShopList입니다. SendShopReply는 가격을 받아들이지 않습니다.
- 명시적 목록은 초안을 대체하며 추가되지 않습니다. 하나를 반복하면 serial 수량이 추가됩니다. 총 금액은 제안에 포함된 품목의 총 수량에 따라 제한됩니다. 알 수 없는 serial, 수량이 부정확하거나 양수가 아닌 경우 제출하기 전에 전체 응답을 거부하고 제안을 저장합니다. 문장이 없으면 SendShopReply는 오류를 보고합니다. "0" 줄은 실행 취소 명령이 아닙니다. 사용 "".

<a name="uo-sendshopreply-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-sendshopreply-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-첫-번째-위치의-유닛을-최대-3개-선택---직접-스크립트"></a>
#### 1. 첫 번째 위치의 유닛을 최대 3개 선택 - 직접 스크립트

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

<a name="uo-sendshopreply-2-예산-내에서-한-항목씩-선택---스크립트-기능"></a>
#### 2. 예산 내에서 한 항목씩 선택 - 스크립트 기능

**매개변수와 실행 흐름:**

- BUY 제안에만 해당: 예산 30, 유형 0x0E21. 가격이 양수이고 남은 예산 범위 내인 경우 각 적격 품목에서 하나의 단위가 선택됩니다. 문자열은 |를 사용하여 연결됩니다. 하나의 SendShopReply는 전체 선택 항목을 보냅니다.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-sendshopreply-3-창-초안-확인---스크립트-클래스"></a>
#### 3. 창 초안 확인 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 상점 창에서 수량을 미리 선택하세요. "accept"는 정확히 이 초안을 보냅니다. 게임 창을 닫으면 저장됩니다. 아무것도 선택하지 않으면 빈 응답이 전송됩니다. "1"은 serial 주체가 아닌 확인의 동의어입니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-제안-취소---직접-스크립트"></a>
#### 4. 제안 취소 - 직접 스크립트

**매개변수와 실행 흐름:**

- 빈 줄은 빈 응답을 보내고 활성 제안을 닫습니다. GetShopList 검사는 상품이 없을 때 호출되는 것을 방지하지만 빈 문장과 없는 문장을 구분하지 않습니다.

<a name="uo-sendshopreply-shop-목록--구매-및-판매-목록"></a>
### Shop 목록 / 구매 및 판매 목록

[Shop 목록 / 매수 및 매도 목록](KO-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**매개변수:** `reply` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](KO-Runtime-Helpers-A#helper-ac096816286b3ce8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](KO-Runtime-Helpers-F#helper-f2ddd7d7cdb30875): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](KO-Runtime-Helpers-6#helper-62aab63838058ca3): `reply.ToString()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uo-setautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautobuydelay) · [English](EN-UO-Topic-shops-vendors#uo-setautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautobuydelay)

<a name="uo-setautobuydelay-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetAutoBuyDelay(object? value);
```

자동 구매 지연을 설정하고 현재 프로필을 저장합니다.

<a name="uo-setautobuydelay-매개변수"></a>
### 매개변수

- `value` — 필요한 밀리초 수입니다. 음수 값은 0로 제한되고, 65535보다 큰 값은 65535 수로 제한됩니다. 0는 추가 지연을 비활성화하지만 자동 거래 자체를 비활성화하지는 않습니다.

<a name="uo-setautobuydelay-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 호출한 다음 GetAutoBuyDelay()를 사용하여 효과적인 설정을 읽습니다. 프로필이 없으면 setter는 아무것도 저장하지 않습니다. 이 상태의 getter는 표준 3 ms를 제공합니다.

<a name="uo-setautobuydelay-동작"></a>
### 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setautobuydelay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setautobuydelay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetAutoBuyDelay");
UO.SetAutoBuyDelay(350);
```

<a name="uo-setautobuydelay-1-간격-설정-350-ms---직접-스크립트"></a>
#### 1. 간격 설정 350 ms - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=350 — 허용되는 자동 작업 사이의 밀리초입니다.
- 설정은 현재 프로필에 저장되며 다른 스크립트에 표시됩니다.

```csharp
UO.SetAutoBuyDelay(350);
UO.Print(Convert.ToString(UO.GetAutoBuyDelay()));
```

<a name="uo-setautobuydelay-2-추가-지연-제거---스크립트-기능"></a>
#### 2. 추가 지연 제거 - 스크립트 기능

**매개변수와 실행 흐름:**

- Value=0는 독립적인 의미를 갖습니다. 0이 아닌 이전 값으로 대체되지 않습니다.
- 지연만 변경됩니다. 룰, 리스트, 일반 자동매매 스위치는 별도로 설정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoBuyDelay(0);
    var actual = UO.GetAutoBuyDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautobuydelay-3-계산된-값-적용---스크립트-클래스"></a>
#### 3. 계산된 값 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 요청=70000이 최대값을 초과했습니다. Apply는 설정자 제한 후 프로필을 읽습니다.
- 프로필이 로드되면 결과는 65535가 됩니다. 표준 지연으로 되돌리려면 3를 사용하여 명시적으로 setter를 호출하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = 70000;
        UO.SetAutoBuyDelay(requested);
        var applied = UO.GetAutoBuyDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautobuydelay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setautobuydelay-uosetautobuydelayvalue--uosetautobuydelayany"></a>
#### `UO.SetAutoBuyDelay(value)` — `UO.SetAutoBuyDelay(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-F#helper-f164857b005353fc).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoBuyDelay`](KO-Runtime-Helpers-9#helper-96e0e556261c7083): `bridge.SetAutoBuyDelay(state.AutoBuyDelay)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setautobuydelay":

                    state.AutoBuyDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uo-setautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uo-setautoselldelay) · [English](EN-UO-Topic-shops-vendors#uo-setautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uo-setautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uo-setautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uo-setautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uo-setautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-setautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uo-setautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uo-setautoselldelay)

<a name="uo-setautoselldelay-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.SetAutoSellDelay(object? value);
```

자동 판매 지연을 설정하고 현재 프로필을 저장합니다.

<a name="uo-setautoselldelay-매개변수"></a>
### 매개변수

- `value` — 필요한 밀리초 수입니다. 음수 값은 0로 제한되고, 65535보다 큰 값은 65535 수로 제한됩니다. 0는 추가 지연을 비활성화하지만 자동 거래 자체를 비활성화하지는 않습니다.

<a name="uo-setautoselldelay-반환값"></a>
### 반환값

void - 반환 값이 없습니다. 별도의 회선으로 호출한 다음 GetAutoSellDelay()를 사용하여 효과적인 설정을 읽습니다. 프로필이 없으면 setter는 아무것도 저장하지 않습니다. 이 상태의 getter는 표준 3 ms를 제공합니다.

<a name="uo-setautoselldelay-동작"></a>
### 동작

- 설정은 현재 프로필에 대한 일반적인 것입니다. 다른 스크립트 또는 UI의 변경 사항은 다음에 읽을 때 표시됩니다. 0은 유효한 설정이며, 데이터 누락의 징후가 아니며 이전 스크립트 캐시를 반환하는 이유가 아닙니다.
- 기본값은 3ms입니다. 자동 작업을 보낸 후 관리자는 다음 허용 작업 시간을 설정합니다. 이전에 도착한 공급업체 목록은 이 패스로 처리되지 않습니다. getter는 대기를 트리거하지 않으며 구매/판매 자체를 보내지 않습니다.
- 이는 MassMove, Drag/Drop 또는 수동 거래의 지연이 아닙니다. 다음 지연을 예약할 때 새 값이 적용됩니다. 이미 할당된 순간은 다시 계산되지 않습니다.
- 일반 클라이언트 호스트에서 이 상태 데이터는 GetPersistentState 관리자에서 가져오며 동일한 월드/프로필의 스크립트/채팅/매크로에 공통되며 하나의 스크립트에 속하지 않습니다. 다른 프로세스 또는 명백히 별도의 InjectionRuntimeState가 다른 상태를 갖습니다. 프로필을 로드/삭제하면 프로필을 대체할 수 있습니다. 저장된 serial는 여전히 로드된 세계와 비교하여 확인됩니다.

<a name="uo-setautoselldelay-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-setautoselldelay-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.SetAutoSellDelay");
UO.SetAutoSellDelay(350);
```

<a name="uo-setautoselldelay-1-간격-설정-350-ms---직접-스크립트"></a>
#### 1. 간격 설정 350 ms - 직접 스크립트

**매개변수와 실행 흐름:**

- 값=350 — 허용되는 자동 작업 사이의 밀리초입니다.
- 설정은 현재 프로필에 저장되며 다른 스크립트에 표시됩니다.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

<a name="uo-setautoselldelay-2-추가-지연-제거---스크립트-기능"></a>
#### 2. 추가 지연 제거 - 스크립트 기능

**매개변수와 실행 흐름:**

- Value=0는 독립적인 의미를 갖습니다. 0이 아닌 이전 값으로 대체되지 않습니다.
- 지연만 변경됩니다. 룰, 리스트, 일반 자동매매 스위치는 별도로 설정됩니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setautoselldelay-3-계산된-값-적용---스크립트-클래스"></a>
#### 3. 계산된 값 적용 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 요청=70000이 최대값을 초과했습니다. Apply는 설정자 제한 후 프로필을 읽습니다.
- 프로필이 로드되면 결과는 65535가 됩니다. 표준 지연으로 되돌리려면 3를 사용하여 명시적으로 setter를 호출하세요.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setautoselldelay-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-setautoselldelay-uosetautoselldelayvalue--uosetautoselldelayany"></a>
#### `UO.SetAutoSellDelay(value)` — `UO.SetAutoSellDelay(Any)`

**매개변수:** `value` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](KO-Runtime-Helpers-E#helper-e262adfdf2cca49b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](KO-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetAutoSellDelay`](KO-Runtime-Helpers-3#helper-37b931df20630f69): `bridge.SetAutoSellDelay(state.AutoSellDelay)`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "setautoselldelay":

                    state.AutoSellDelay = Math.Max(0, Arg(0));

                    bridge.SetAutoSellDelay(state.AutoSellDelay);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uo-shop) · [Русский](RU-UO-Topic-shops-vendors#uo-shop) · [English](EN-UO-Topic-shops-vendors#uo-shop) · [Deutsch](DE-UO-Topic-shops-vendors#uo-shop) · [Français](FR-UO-Topic-shops-vendors#uo-shop) · [Italiano](IT-UO-Topic-shops-vendors#uo-shop) · [Español](ES-UO-Topic-shops-vendors#uo-shop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-shop) · [日本語](JA-UO-Topic-shops-vendors#uo-shop) · [한국어](KO-UO-Topic-shops-vendors#uo-shop)

<a name="uo-shop-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.Shop();
```

지역 무역 라인 목록을 인쇄합니다.

<a name="uo-shop-매개변수"></a>
### 매개변수

매개변수가 없습니다.

<a name="uo-shop-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-shop-동작"></a>
### 동작

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.
- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

<a name="uo-shop-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-shop-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 지역 무역 라인 목록을 인쇄합니다.

```csharp
UO.Shop();
```

<a name="uo-shop-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- ExecuteLegacyManualAlias는 브리지를 읽고 GetShopList는 "|"를 통해 행을 연결합니다. SystemMessage용. 판매자 메뉴가 열리지 않으며, 매수/매도가 이루어지지 않습니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 지정된 로컬 데이터만 수정하거나 표시합니다. 이 명령에는 서버 확인이 없습니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**매개변수:** 매개변수가 없습니다.

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-4#helper-4d33b58c3cd2975f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](KO-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](KO-Runtime-Helpers-B#helper-b861abcc841afd40): `bridge.GetShopList()`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uo-vendormenu) · [Русский](RU-UO-Topic-shops-vendors#uo-vendormenu) · [English](EN-UO-Topic-shops-vendors#uo-vendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uo-vendormenu) · [Français](FR-UO-Topic-shops-vendors#uo-vendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uo-vendormenu) · [Español](ES-UO-Topic-shops-vendors#uo-vendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-vendormenu) · [日本語](JA-UO-Topic-shops-vendors#uo-vendormenu) · [한국어](KO-UO-Topic-shops-vendors#uo-vendormenu)

<a name="uo-vendormenu-c-시그니처"></a>
### C# 시그니처

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

판매자를 이용하거나 영구 메뉴훅을 등록합니다.

<a name="uo-vendormenu-매개변수"></a>
### 매개변수

- `vendor` — 하나의 인수가 있는 양식: serial/판매자 개체의 별칭.
- `menu` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.
- `choice` — 제목과 메뉴 요소라는 두 개의 인수가 모두 텍스트로 포함된 양식입니다. 이것은 다른 작업입니다. 첫 번째 인수는 serial이 아닙니다.

<a name="uo-vendormenu-반환값"></a>
### 반환값

void - 값이 없습니다. 별도의 회선으로 전화하세요. 완료는 서버의 작업을 확인하지 않습니다.

<a name="uo-vendormenu-동작"></a>
### 동작

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.
- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 후크는 취소될 때까지 일치하는 다음 메뉴에서 작동합니다.
- 메뉴/선택 양식의 경우 관리자는 제목에 대소문자를 구분하지 않는 프롬프트가 포함된 첫 번째 메뉴를 선택합니다. SessionMenu는 이름에 choice가 포함되어 있고 대소문자를 구분하지 않는 첫 번째 항목을 선택합니다. 빈 텍스트는 누구에게나 적합합니다. 숫자 텍스트는 색인이 아닌 이름의 일부입니다. 성공적으로 선택하면 응답이 전송되고 로컬 메뉴가 닫힙니다. 일회성 후크는 선택한 후에만 삭제됩니다. 영구 후크가 남아 있습니다.

<a name="uo-vendormenu-독립-실행-c-스크립트"></a>
### 독립 실행 C# 스크립트

각 예제는 별도의 파일 `.csx`로 저장하고 IDE에서 실행할 수 있습니다. `UO` 개체와 대기 기능은 현재 게임 세션의 호스트를 제공합니다. 데모 serial 이름, 좌표, 주소를 자신의 것으로 바꾸세요.

<a name="uo-vendormenu-간단한-예제"></a>
#### 간단한 예제

이 코드를 별도의 `.csx` 파일로 실행하세요. 인수는 호출에 직접 표시됩니다. 예제의 이름, serial, 주소를 자신의 값으로 바꾸세요.

명령은 독립된 문입니다. 앞의 메시지는 호출 시작을 나타내며 서버 동작의 완료를 확인하지 않습니다.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-직접-통화---직접-스크립트"></a>
#### 1. 직접 통화 - 직접 스크립트

**매개변수와 실행 흐름:**

- 판매자를 이용하거나 영구 메뉴훅을 등록합니다.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-명시적-옵션---스크립트-기능"></a>
#### 2. 명시적 옵션 - 스크립트 기능

**매개변수와 실행 흐름:**

- 하나의 인수는 브리지를 호출합니다.UseObject. 두 인수는 bridge.AddMenuHook(menu,choice,true)를 호출합니다. 여기서 true는 반복 가능한 후크를 의미합니다.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-전체-도우미-기능---스크립트-클래스"></a>
#### 3. 전체 도우미 기능 - 스크립트 클래스

**매개변수와 실행 흐름:**

- 자동으로 구매하거나 판매하지 않습니다. 메뉴 열기 및 선택은 서버에 의해 결정됩니다. 등록된 후크는 취소될 때까지 일치하는 다음 메뉴에서 작동합니다.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-명령-구현"></a>
### 명령 구현

C#은 대소문자를 구분합니다. 정확한 UO 이름을 사용하세요. 숫자 플래그는 0과 비교하고 반환 형식이 bool일 때만 bool을 사용하세요.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**매개변수:** `vendor` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](KO-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**매개변수:** `menu` (Any), `choice` (Any)

**결과:** `void` / `Unit`.

**호출 시:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](KO-Runtime-Helpers-3#helper-33895f859f1c4a3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](KO-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](KO-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](KO-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](KO-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](KO-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

내부 구현 코드이며 독립 스크립트로 실행할 수 없습니다.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
