# 구매 및 판매: 규칙 소유자와 상인 제안

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI 편집기에 표시된 목록과 관계없이 활성화된 모든 목록(`Enabled=true`)의 규칙을 처리합니다. `default` 목록은 유지하며, 대상이 없어진 참조는 비활성 목록으로 복구합니다.

컨트롤러는 서버에서 실제 받은 상인 제안에 수량/가격 제한을 적용하고 구매/판매 요청을 보냅니다. 읽기만으로 거래를 열지 않습니다. 지연은 요청 뒤에 예약하며 Wait가 아니고 기존 마감 시간을 다시 정하지 않습니다. 스크립트 자동화는 실행 완료 또는 Stop 시 종료됩니다. 원하는 작업 동안 실행을 활성 상태로 유지하세요. 규칙만 설정하고 반환하는 스크립트는 백그라운드 컨트롤러를 남기지 않습니다.

스크립트 자동화는 실행이 활성 상태일 때 동작하며 종료 또는 Stop 시 해당 컨트롤러가 제거됩니다. 예제의 5000은 대기 밀리초이며 이 동안 원하는 NPC 제안을 직접 여세요. 규칙 설정은 상점을 열거나 거래 성공을 확인하지 않습니다.

이 실행의 default 목록 규칙을 만들거나 갱신하거나 삭제합니다. 새 규칙은 활성화하지만 비활성 목록을 자동으로 켜지는 않습니다. GUI 프로필은 바뀌지 않습니다.

-1 또는65535는 모든 색상이며0은 염색하지 않은 색입니다. 정확한 색상에는0…65534를 사용하세요.

제안 한 번의 양수 단위 상한으로 최대65535입니다. 0이나 음수는 규칙을 삭제하며 형식 지정 DTO의 Amount=0과 다릅니다. 배낭 목표 보유량이 아닙니다.

이 소유자의 구매/판매 규칙을 비우고 두 자동화를 끕니다. 목록 정의와 전리품 규칙은 유지하며 이미 서버에 전송한 요청은 취소하지 않습니다.

기본값: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C#은 형식이 지정된 배열을 사용합니다. 읽기는 별도 복사본을 반환하고 설정은 전체 배열을 대체합니다. 반환된 객체만 수정하면 자동화는 바뀌지 않습니다. 채팅에는 필드 이름이 snake_case인 JSON을 전달합니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)도 참고하세요.

## 독립 실행 예제

실행 전에 예제 serial이나 이름을 자신의 값으로 바꾸세요. 각 블록은 숨겨진 래퍼가 없는 완전한 독립 `.csx`입니다.

### 구매 규칙

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### 판매 규칙

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](KO-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](KO-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](KO-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](KO-UO-Topic-shops-vendors#uobuy) · [UO.Sell](KO-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](KO-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](KO-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](KO-UO-Topic-shops-vendors#uosendshopreply)
