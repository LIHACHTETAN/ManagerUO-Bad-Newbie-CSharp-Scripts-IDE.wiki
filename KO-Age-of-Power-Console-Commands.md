[Українська](Age-of-Power-Console-Commands) · [Русский](RU-Age-of-Power-Console-Commands) · [English](EN-Age-of-Power-Console-Commands) · [Deutsch](DE-Age-of-Power-Console-Commands) · [Français](FR-Age-of-Power-Console-Commands) · [Italiano](IT-Age-of-Power-Console-Commands) · [Español](ES-Age-of-Power-Console-Commands) · [繁體中文](ZH-TW-Age-of-Power-Console-Commands) · [日本語](JA-Age-of-Power-Console-Commands) · [한국어](KO-Age-of-Power-Console-Commands)

# Age of Power - 콘솔 플레이어 팀

[Age of Power](KO-Age-of-Power) · [출처](KO-Age-of-Power-Sources)

[이 명령어들은 무엇인가요](#이-명령은-무엇입니까) · [기본 명령어](#기본-명령) · [상인](#상인) · [일반 명령어](#일반-명령) · [소통](#의사소통) · [제작](#선박) · [캐릭터 및 스킬](#캐릭터와-스킬) · [감옥 및 능력치](#감옥과-통계) · [동물 관리](#동물-관리) · [집 관리](#홈-관리) · [선박 관리](#선박-통제) · [은행 계좌](#은행-계좌) · [길드](#동업-조합) · [기타 명령어 캐릭터](#그-외-캐릭터-명령어)


> 목록은 복사를 위해 정규화되었으며 서버의 내부 구현을 설명하지 않습니다.

## 이 명령은 무엇입니까?

명령어 Age of Power는 게임에서 캐릭터가 말하는 문구입니다. ClassicUO 이를 일반 음성 패킷으로 서버에 전송하면 서버는 해당 라인이 명령인지 일반 음성인지 결정합니다. 런타임 API C# Scripts IDE에는 포함되지 않으며 [런타임 API 매뉴얼](KO-Runtime-API-Manual)에 추가하면 안 됩니다.

원본 목록에서는 인쇄 문자 `‘`가 접두어로 사용됩니다. 여기서는 복사할 때 일반적인 ASCII-아포스트로피 `'`를 사용합니다.

### 수동 입력

게임 입력 줄을 열고 전체 명령을 작성한 후 `Enter`를 누르세요.

```text
'pc status
```


`UO.Say`를 사용하여 해당 라인이 음성으로 서버에 전송되는지 확인하세요.




## 기본 명령

| 명령/문구 | 목적지 |
| --- | --- |
| `bank` | 은행가 근처에서 그는 개인 은행 금고를 엽니다. |
| `guards` | 도시 경비 구역에서는 살인자와 범죄자에 대한 경비병을 부릅니다. |

## 상인

`<имя>`를 NPC 판매자의 정확한 이름으로 바꾸세요.

| 명령/문구 | 목적 및 조건 |
| --- | --- |
| `<имя> buy` | 근처에 있는 NPC 제품 목록을 엽니다. |
| `<имя> sell` | NPC에서 구매할 준비가 된 backpack의 항목을 표시합니다. |
| `<имя> balance` | 자신의 판매자의 재정 상태를 알아보세요. |
| `<имя> gold` | 상인에게서 획득한 골드를 가져가세요. |
| `<имя> deed` | 자신의 판매자를 제거하십시오. 요구사항 40 000 골드가 은행계좌에 지정되고, 판매되지 않은 아이템은 은행으로 이동됩니다. |
| `'pc allprice` | 가방에 들어있는 모든 품목의 가격을 설정하세요. |

## 일반 명령

| 팀 | 목적지 |
| --- | --- |
| `'time` | 현재 시간을 표시합니다. |
| `'name` | 이름을 표시합니다. |
| `'where` | 캐릭터의 현재 좌표를 표시합니다. |
| `'changepack` | 메인 backpack 변경; 새로운 backpack는 현재 버전에 있어야 합니다. |
| `'rstats <radius>` | 주어진 반경 안에 있는 사물의 수를 표시합니다. |
| `'allnames` | 명령이 목록에 있지만 해당 설명은 표시되지 않습니다. |
| `'resend` | 새로 고침 화면; 도움말에서는 텍스처 표시 오류에 권장됩니다. |

## 의사소통

| 명령/접두사 | 목적지 |
| --- | --- |
| `! <текст>` | 소리지르다: 비명을 지르다. 범위 - `SumStat / 10` 단계. |
| `; <текст>` | 속삭임: 속삭임. 범위 - 여러 단계 또는 `SumStat / 100`. |
| `'asay <текст>` | 동맹 길드원 모두에게 보내는 메시지입니다. |
| `'gsay <текст>` | 온라인에 있는 길드원에게 보내는 메시지입니다. |
| `'rsay <текст>` | 자신의 종족에게 보내는 메시지입니다. 호빗, 엘프, 드워프, 드로우, 뱀파이어, 오크가 나열되어 있습니다. |

## 선박

| 팀 | 목적지 |
| --- | --- |
| `'pc craft <число>` | 시도가 성공하면 선택한 아이템의 생산을 지정된 횟수만큼 반복합니다. |
| `'craftcreate 0` | 창조된 것을 파괴하라. 설명에서는 이를 훈련 시 리소스 절약 모드로 정의합니다. |
| `'craftcreate 1` | 만든 것을 다시 남겨주세요. |
| `'pc craft pack` | 생성된 아이템을 보관할 가방을 선택하세요. 한도 - 가방당 241 품목. |

## 캐릭터와 스킬

| 팀 | 목적지 |
| --- | --- |
| `'pc heal self` | 붕대로 치료하십시오. |
| `'pc heal lt` | 마지막 목표 붕대로 치료하십시오. |
| `'pc quaf <тип>` | 표시된 종류의 물약을 마십니다. 사용 가능한 유형: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. 명령어는 정확히 `quaf`로 입력되고, 독의 종류는 `posion`로 입력됩니다. |
| `'pc follow start` | 따라야 할 목표를 선택하십시오. 반복되는 통화는 따라가기를 멈춥니다. |
| `'pc recharge on` / `'pc recharge off` | Mark의 룬 재충전 모드를 활성화 또는 비활성화합니다. 표시된 확률은 30%입니다. |
| `'pc repeat on` / `'pc repeat off` | 자동 반복 리소스 추출을 활성화하거나 비활성화합니다. |
| `'pc autoarm on` / `'pc autoarm off` | `pc heal` 및 `pc quaf` 이후 무기 자동 장착을 활성화 또는 비활성화합니다. |
| `'pc mine <направление>` | 캐릭터를 기준으로 선택한 방향으로 광석을 채굴합니다. 목록은 `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`로 작성됩니다. `nw` 옵션이 지정되지 않았기 때문에 반복 `ne`가 유지됩니다. |
| `'pc <skill>` | 스킬을 전체 이름으로 사용하거나 다음 표에 지정된 약어를 ​​사용하세요. |

### 스킬 이름 및 약어

| 스킬 | 유효한 옵션 |
| --- | --- |
| Anatomy | `ANATOMY`, `ANAT` |
| Animal Lore | `ANIMALLORE`, `ANLORE`, `ANL` |
| Animal Taming | `TAMING`, `TAME` |
| Arms Lore | `ARMSLORE`, `ARLORE`, `ARL` |
| Begging | `BEGGING`, `BEG` |
| Blacksmithing | `BLACKSMITHING`, `BLACKSMITH`, `BS` |
| Cartography | `CARTOGRAPHY`, `CT`, `CART` |
| Detecting Hidden | `DETECTINGHIDDEN`, `DETECTH`, `DH` |
| Enticement | `ENTICEMENT`, `ENT` |
| Evaluating Intelligence | `EVALUATINGINTEL`, `EVALINT`, `EI` |
| Forensic Evaluation | `FORENSICS`, `FR` |
| Hiding | `HIDING`, `HIDE` |
| Inscription | `INSCRIPTION`, `INSCRIPT`, `INSCR` |
| 품목 식별 | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| 맛 식별 | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 감옥과 통계

| 명령/문구 | 목적지 |
| --- | --- |
| `jail time left` | 감옥에 있는 동안 남은 시간을 초 단위로 표시합니다. |
| `i want to be weakened` | 파란색 인간형 NPC 근처에서 Strength를 1만큼 감소시킵니다. **중요:** 페이지에는 `weaked` 옵션이 인쇄되고 설명에는 `weakened`; 서버에서 허용하는 정확한 버전은 게임에서 확인해야 합니다. |
| `i want to be slower` | 해당 NPC 근처에서 Dexterity를 1만큼 줄입니다. |
| `i want to be stupid` | 해당 NPC 근처에서 Intelligence를 1만큼 줄입니다. |
| `i want to lock my <str\|dex\|int>` | 선택한 능력치의 성장을 차단합니다. |
| `i want to unlock my <str\|dex\|int>` | 선택한 통계의 성장을 잠금 해제하세요. |

서버는 지연된 다운그레이드 명령의 여러 재시도를 처리할 수 있습니다. 맹목적으로 반복하지 마십시오. 5회 반복하면 능력치가 5단위 감소할 수 있다는 경고가 있습니다.

## 동물 관리

`<имя>`를 애완동물 이름으로 바꾸세요.

| 문구 | 목적지 |
| --- | --- |
| `<имя> come` | 애완동물에게 전화하세요. |
| `<имя> kill` | 선택한 대상에게 공격 명령을 내립니다. |
| `<имя> follow` | 주인을 따르라고 명령하세요. |
| `<имя> stop` | 애완 동물을 중지하십시오. |
| `<имя> release` | 애완동물을 풀어주세요. |
| `<имя> transfer` | 타겟을 통해 애완동물을 다른 주인에게 양도하세요. |

## 홈 관리

집 안에서 문구를 말하고, 나타나는 타겟에서 원하는 물건을 선택하세요.

| 문구 | 목적지 |
| --- | --- |
| `I wish to lock this down` | 집에 있는 물건을 안전하게 보관하세요. |
| `I wish to secure this` | 소유자와 친구만 컨테이너에 접근할 수 있도록 하세요. |
| `I wish to release this` | 고정을 해제하거나 보안을 설정하세요. |
| `I wish to remove this` | 서버 규칙에 따라 집에서 선택한 항목을 삭제합니다. |

## 선박 통제

| 문구 | 목적지 |
| --- | --- |
| `Forward` | 앞으로 나아가십시오. |
| `Backward` | 뒤로 이동을 시작합니다. |
| `Turn left` | 좌회전하세요. |
| `Turn right` | 우회전하세요. |
| `Turn around` | 180도 회전합니다. |
| `One left` | 한 셀을 왼쪽으로 이동합니다. |
| `One right` | 한 셀을 오른쪽으로 이동합니다. |
| `Drop anchor` | 닻을 내리고 멈추세요. |
| `Raise anchor` | 닻을 올리세요. |
| `Convert to deed` | 배를 행동으로 옮기십시오. |

## 은행 계좌

이 팀은 은행가 근처에서 일합니다.

| 팀 | 목적 및 조건 |
| --- | --- |
| `'bank add` | 금을 선택하고 은행 계좌에 입금하세요. 표시된 수수료는 1%입니다. |
| `'bank withdraw` | 계정에서 금을 인출하세요. 표시된 수수료는 4%입니다. |
| `'bank balance` | 계정 잔액을 표시합니다. |
| `'bank bill <число>` | 지정된 금액에 대한 수표를 만듭니다. 표시된 가격은 250 골드입니다. |

## 동업 조합

팀은 길드 스톤 근처에서 작업합니다.

| 팀 | 목적 및 조건 |
| --- | --- |
| `'guild cloak 1` | 일반 길드 망토를 구입하세요. 표시된 가격은 1 000 금, 50% - 재무부입니다. |
| `'guild cloak 2` | `+5` 물리 방어력과 모든 마법 저항력이 `+5`인 망토를 구입하세요. 표시된 가격은 10 000 금, 50% - 재무부입니다. |
| `'guild cloak 3` | 옵션 2과 속성 및 가격이 동일합니다. |
| `'guild cloak 4` | `+9` 물리 방어력과 모든 마법 저항력이 `+9`인 망토를 구입하세요. 표시된 가격은 100 000 금, 50% - 재무부입니다. |
| `'guild cloak 5` | 옵션 2과 속성 및 가격이 동일합니다. |
| `'guild pay` | 길드세를 납부합니다. |
| `'guild pay 0` | 모든 빚을 갚으십시오. |
| `'guild pay <число>` | 지정된 금액을 지불하세요. |
| `'guild balance` | 길드 금고의 상태를 표시합니다. |

### 길드 마스터에게만 해당

| 팀 | 목적 및 조건 |
| --- | --- |
| `'guild tax` | 모든 참가자에게서 확립된 세금을 제거합니다. |
| `'guild tax <число>` | 모든 참가자에 대한 세금을 설정합니다. |
| `'guild tax <число> <serial>` | 특정 캐릭터에 대한 세금을 설정합니다. |
| `'guild showtax` | 부채 테이블을 표시합니다. |
| `'guild withdraw <число>` | 수표로 재무부에서 돈을 인출하십시오. 최소 - 1 000 골드; 수표 비용은 250 골드입니다. |

## 그 외 캐릭터 명령어

| 팀 | 목적지 |
| --- | --- |
| `'pc status` | 카르마, 명성, 킬, 포만감, 마법 저항력을 보여주세요. |
| `'pc net` | 서버 메시지 및 개체를 표시하기 위한 설정 세트를 엽니다. |
| `'pc net all on` / `'pc net all off` | 모든 시스템 메시지를 활성화하거나 비활성화합니다. |
| `'pc norrobe on` / `'pc norrobe off` | 부활 가운의 부활을 활성화 또는 비활성화합니다. 철자 `norrobe`는 수정 없이 그대로 유지되었습니다. |
| `'pc lock <пароль>` | 캐릭터의 은행 접근을 차단합니다. 비밀번호는 Wiki/스크립트에 게시되거나 저장될 수 없습니다. |
| `'pc unlock <пароль>` | 은행 접근 차단을 해제하세요. 비밀번호는 Wiki/스크립트에 게시되거나 저장될 수 없습니다. |

참고: [Age of Power](KO-Age-of-Power), [퀘스트](KO-Age-of-Power-Quests), [제작 및 자원](KO-Age-of-Power-Crafting), [안전 및 규칙](KO-Security-and-Server-Rules).

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
