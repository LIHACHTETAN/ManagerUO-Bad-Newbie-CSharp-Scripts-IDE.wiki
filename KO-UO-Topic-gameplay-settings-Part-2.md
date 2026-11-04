[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# 실행 상태와 게임 설정 — 2

[Home](KO-Home) · [A–Z](KO-Runtime-API-Alphabetical-Index) · [실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[1](KO-UO-Topic-gameplay-settings) · [2](KO-UO-Topic-gameplay-settings-Part-2) · [3](KO-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — 자동 구매 지연.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — 자동 구매.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — 구매 규칙 목록.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — 구매 규칙.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — 전리품 대상 가방.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — 전리품 획득 지연.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — 자동 전리품 획득.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — 바닥 물건 획득.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — 전리품 규칙 목록.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — 획득 반경.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — 전리품 규칙.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — 자동 판매 지연.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — 자동 판매.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — 판매 규칙 목록.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — 판매 규칙.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 구매 지연.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 자동 구매 지연. 밀리초. 값은 0…65535 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautobuydelay-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 구매.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙 목록.

<a name="uo-backnewbieautobuylists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautobuylists-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautobuylists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-backnewbieautobuylists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 구매 규칙.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautobuyrules-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautobuyrules-fields"></a>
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


<a name="uo-backnewbieautobuyrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### C# 시그니처

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 대상 가방.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `uint` | 로드된 컨테이너의 serial입니다. `0`은 현재 배낭입니다. 알 수 없거나 부적합한 가방을 지정해도 접근할 수 있게 되지는 않습니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### 반환값

`uint` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 획득 지연.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 전리품 획득 지연. 밀리초. 값은 0…10000 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootdelay-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 전리품 획득.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootenabled-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 바닥 물건 획득.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootfromground-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙 목록.

<a name="uo-backnewbieautolootlists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootlists-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautolootlists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-backnewbieautolootlists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 획득 반경.

<a name="uo-backnewbieautolootrange-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 획득 반경. 월드 타일. 값은 0…30 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootrange-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 전리품 규칙.

<a name="uo-backnewbieautolootrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautolootrules-behavior"></a>
### 실제 동작

별도 세션 컨트롤러가 이미 로드된 물건과 활성 규칙을 검사합니다. 접근 가능한 컨테이너/시체 또는 허용한 바닥 획득과 적합한 배낭이 필요합니다. 읽기는 숨긴 내용을 가져오지 않으며 이동 결과는 서버가 확정합니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautolootrules-fields"></a>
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


<a name="uo-backnewbieautolootrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### C# 시그니처

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 판매 지연.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `int` | 자동 판매 지연. 밀리초. 값은 0…65535 범위로 제한됩니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### 반환값

`int` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautoselldelay-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### C# 시그니처

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 자동 판매.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### 반환값

`bool` — 현재 값입니다. 읽기는 동작을 시작하지 않습니다. 설정 메서드는 값을 반환하지 않습니다.

기본값: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautosellenabled-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙 목록.

<a name="uo-backnewbieautoselllists-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### 반환값

`GameplayRuleList[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautoselllists-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautoselllists-fields"></a>
### 요소 필드

| C# / JSON | 형식 | 의미 |
| --- | --- | --- |
| `Id` / `id` | `string` | 목록 ID이며 초기값은 default입니다. |
| `Name` / `name` | `string` | 표시용 이름으로 이름 필터가 아닙니다. |
| `Enabled` / `enabled` | `bool` | `true`는 해당 정책을 켜고 `false`는 끕니다. |


<a name="uo-backnewbieautoselllists-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### C# 시그니처

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### 목적

인수가 없으면 읽고 인수 하나로 변경 — 판매 규칙.

<a name="uo-backnewbieautosellrules-parameters"></a>
### 매개변수

| 매개변수 | 형식 | 의미 |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다. |

매개변수가 없습니다. → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### 반환값

`GameplayItemRule[]` — C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

기본값: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### 적용 범위

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

<a name="uo-backnewbieautosellrules-behavior"></a>
### 실제 동작

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

<a name="uo-backnewbieautosellrules-fields"></a>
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


<a name="uo-backnewbieautosellrules-examples"></a>
### 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### 채팅에서 실행

현재 채팅 접두사를 사용합니다. 초기값은 `,`입니다. 인수는 공백으로 구분합니다. 읽기는 현재 값을 출력하며 설정은 결과를 출력하지 않습니다. Bool은 `true`/`false` 또는 `1`/`0`을 받습니다. 공백이 포함된 문자열과 전체 JSON 인수는 따옴표로 묶으세요. C#과 채팅은 같은 네이티브 명령 등록을 사용합니다.

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### 관련 명령

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
