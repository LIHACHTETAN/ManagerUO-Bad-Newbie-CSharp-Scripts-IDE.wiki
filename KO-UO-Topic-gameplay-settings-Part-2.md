[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 실행 상태와 게임 설정 — 2

[Home](KO-Home) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[1](KO-UO-Topic-gameplay-settings) · [2](KO-UO-Topic-gameplay-settings-Part-2) · [3](KO-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — 자동 구매 지연.
- [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — 자동 구매.
- [UO.AutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — 구매 규칙 목록.
- [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — 구매 규칙.
- [UO.AutoLootBagSerial](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — 전리품 대상 가방.
- [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — 전리품 획득 지연.
- [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — 자동 전리품 획득.
- [UO.AutoLootFromGround](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — 바닥 물건 획득.
- [UO.AutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — 전리품 규칙 목록.
- [UO.AutoLootRange](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — 획득 반경.
- [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — 전리품 규칙.
- [UO.AutoSellDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — 자동 판매 지연.
- [UO.AutoSellEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — 자동 판매.
- [UO.AutoSellLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — 판매 규칙 목록.
- [UO.AutoSellRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — 판매 규칙.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### C# 시그니처

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 구매 지연.

<a name="uo-autobuydelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 자동 구매 지연. 밀리초. 값은 0…65535 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-autobuydelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="uo-autobuydelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autobuydelay-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 구매.

<a name="uo-autobuyenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-autobuyenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autobuyenabled-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="uo-autobuylists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙 목록.

<a name="uo-autobuylists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autobuylists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autobuylists-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autobuylists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-autobuylists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙.

<a name="uo-autobuyrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autobuyrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autobuyrules-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autobuyrules-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Graphic` / `graphic` | `ushort` | 정확한 물건 graphic/type, 0…65535이며 serial이 아닙니다. |
| `Hue` / `hue` | `ushort` | AnyHue=false일 때 사용할 정확한 색상, 0…65535입니다. |
| `AnyHue` / `any_hue` | `bool` | true는 모든 색상을 허용합니다. |
| `Amount` / `amount` | `ushort` | 0은 사용 가능한 전체 묶음이며 다른 값은 수량 제한입니다. 상인에서는 같은 제안 안의 이 규칙과 일치하는 항목을 합산합니다. |
| `MaxPrice` / `max_price` | `uint` | 상인 제안의 최대 단가이며 0은 무제한입니다. 전리품에는 사용하지 않습니다. |
| `MatchName` / `match_name` | `string` | 선택적 이름 부분 문자열로 대소문자를 구별하지 않으며 비어 있으면 모든 이름입니다. |
| `Enabled` / `enabled` | `bool` | true이고 소속 목록도 Enabled=true일 때만 적용합니다. |


<a name="uo-autobuyrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### C# 시그니처

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 대상 가방.

<a name="uo-autolootbagserial-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `uint` | 로드된 컨테이너의 serial입니다. `0`은 현재 배낭입니다. 알 수 없거나 부적합한 가방을 지정해도 접근할 수 있게 되지는 않습니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootbagserial-returns"></a>
### 반환값

`uint` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootbagserial-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### C# 시그니처

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 획득 지연.

<a name="uo-autolootdelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 전리품 획득 지연. 밀리초. 값은 0…10000 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootdelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `600`.

<a name="uo-autolootdelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootdelay-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 전리품 획득.

<a name="uo-autolootenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-autolootenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootenabled-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### C# 시그니처

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 바닥 물건 획득.

<a name="uo-autolootfromground-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootfromground-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-autolootfromground-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootfromground-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="uo-autolootlists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙 목록.

<a name="uo-autolootlists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootlists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootlists-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autolootlists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-autolootlists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="uo-autolootrange-signatures"></a>
### C# 시그니처

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 획득 반경.

<a name="uo-autolootrange-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 획득 반경. 월드 타일. 값은 0…30 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootrange-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `2`.

<a name="uo-autolootrange-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootrange-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="uo-autolootrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙.

<a name="uo-autolootrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autolootrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-autolootrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autolootrules-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autolootrules-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Graphic` / `graphic` | `ushort` | 정확한 물건 graphic/type, 0…65535이며 serial이 아닙니다. |
| `Hue` / `hue` | `ushort` | AnyHue=false일 때 사용할 정확한 색상, 0…65535입니다. |
| `AnyHue` / `any_hue` | `bool` | true는 모든 색상을 허용합니다. |
| `Amount` / `amount` | `ushort` | 0은 사용 가능한 전체 묶음이며 다른 값은 수량 제한입니다. 상인에서는 같은 제안 안의 이 규칙과 일치하는 항목을 합산합니다. |
| `MaxPrice` / `max_price` | `uint` | 상인 제안의 최대 단가이며 0은 무제한입니다. 전리품에는 사용하지 않습니다. |
| `MatchName` / `match_name` | `string` | 선택적 이름 부분 문자열로 대소문자를 구별하지 않으며 비어 있으면 모든 이름입니다. |
| `Enabled` / `enabled` | `bool` | true이고 소속 목록도 Enabled=true일 때만 적용합니다. |


<a name="uo-autolootrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### C# 시그니처

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 판매 지연.

<a name="uo-autoselldelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 자동 판매 지연. 밀리초. 값은 0…65535 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-autoselldelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="uo-autoselldelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autoselldelay-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 판매.

<a name="uo-autosellenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-autosellenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-autosellenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autosellenabled-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="uo-autoselllists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙 목록.

<a name="uo-autoselllists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autoselllists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autoselllists-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autoselllists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-autoselllists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="uo-autosellrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙.

<a name="uo-autosellrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-autosellrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-autosellrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-autosellrules-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-autosellrules-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Graphic` / `graphic` | `ushort` | 정확한 물건 graphic/type, 0…65535이며 serial이 아닙니다. |
| `Hue` / `hue` | `ushort` | AnyHue=false일 때 사용할 정확한 색상, 0…65535입니다. |
| `AnyHue` / `any_hue` | `bool` | true는 모든 색상을 허용합니다. |
| `Amount` / `amount` | `ushort` | 0은 사용 가능한 전체 묶음이며 다른 값은 수량 제한입니다. 상인에서는 같은 제안 안의 이 규칙과 일치하는 항목을 합산합니다. |
| `MaxPrice` / `max_price` | `uint` | 상인 제안의 최대 단가이며 0은 무제한입니다. 전리품에는 사용하지 않습니다. |
| `MatchName` / `match_name` | `string` | 선택적 이름 부분 문자열로 대소문자를 구별하지 않으며 비어 있으면 모든 이름입니다. |
| `Enabled` / `enabled` | `bool` | true이고 소속 목록도 Enabled=true일 때만 적용합니다. |


<a name="uo-autosellrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)
