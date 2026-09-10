# Age of Power — 플레이어 콘솔 명령어

<!-- LOCALIZED-NAVIGATION:START -->
**탐색:**
- [안내서](Manual-KO)
- [설치](KO-Installation)
- [Bad Newbie](KO-Bad-Newbie)
- [Basic Runtime 및 IDE](KO-Basic)
- [AutoLoad 및 매크로](KO-AutoLoad)
- [API 매뉴얼](KO-API-Manual)
- [전체 Runtime API](Runtime-API-Manual)
- [빌드 및 테스트](KO-Build-and-Testing)
- [문제 해결](KO-Troubleshooting)
- [언어](Languages)

**Age of Power:**
- [개요](KO-Age-of-Power)
- [서버 명령어](KO-Age-of-Power-Console-Commands)
- [퀘스트](KO-Age-of-Power-Quests)
- [제작](KO-Age-of-Power-Crafting)
- [자원](KO-Age-of-Power-Resources)
- [아이템 카탈로그](KO-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

## 명령어의 개요

Age of Power 명령어는 캐릭터가 게임 안에서 말하는 문구입니다. ClassicUO는 이를 일반 발화 패킷으로 서버에 보내며, 서버가 문자열을 명령어 또는 일반 대화로 판단합니다. 이 명령어는 Basic IDE Runtime API에 속하지 않으므로 [Basic API 설명서](EU-API-Manual)에 추가하지 마십시오.

명령어를 안전하게 복사할 수 있도록 일반 ASCII 아포스트로피 `'`를 명령어 접두사로 사용하십시오.

### 수동 입력

게임 내 입력줄을 열고 전체 명령어를 입력한 다음 `Enter`를 누르십시오:

```text
'pc status
```

### Basic 스크립트에서 명령어 호출

문자열이 발화로 서버에 전송되도록 `UO.Say`를 사용하십시오:

```basic
SUB Main()
    UO.Say("'pc status")
END SUB
```

서버 명령어에는 로컬 `UO.Exec(...)` 호출을 사용하지 마십시오. 이 호출은 Basic Runtime 명령어용입니다.

## 주요 명령어

| 명령어 또는 문구 | 용도 |
| --- | --- |
| `bank` | banker 근처에서 사용하면 캐릭터의 개인 bank box를 엽니다. |
| `guards` | 도시 Guard Zone 안에서 Murderer 또는 Criminal을 상대할 guard를 부릅니다. |

## 상인

`<name>`을 NPC vendor의 정확한 이름으로 바꾸십시오.

| 명령어 또는 문구 | 용도와 조건 |
| --- | --- |
| `<name> buy` | 근처 NPC의 상품 목록을 엽니다. |
| `<name> sell` | NPC가 구매하려는 backpack 물품을 표시합니다. |
| `<name> balance` | 자신이 소유한 vendor의 잔액을 표시합니다. |
| `<name> gold` | 자신이 소유한 vendor에게서 번 gold를 회수합니다. |
| `<name> deed` | 자신이 소유한 vendor를 제거합니다. 은행 계좌에 40 000 gold가 있어야 하며, 팔리지 않은 물품은 은행으로 이동합니다. |
| `'pc allprice` | 가방 안 모든 상품의 가격을 설정합니다. |

## 일반 명령어

| 명령어 | 용도 |
| --- | --- |
| `'time` | 현재 시간을 표시합니다. |
| `'name` | 이름을 표시합니다. |
| `'where` | 캐릭터의 현재 좌표를 표시합니다. |
| `'changepack` | 주 backpack을 변경합니다. 새 backpack은 현재 backpack 안에 있어야 합니다. |
| `'rstats <radius>` | 지정한 반경 안의 물품 수를 표시합니다. |
| `'allnames` | 설명이 없습니다. |
| `'resend` | 화면을 새로 고칩니다. 텍스처가 잘못 표시될 때 사용하십시오. |

## 통신

| 명령어 또는 접두사 | 용도 |
| --- | --- |
| `! <text>` | 외칩니다. 범위: `SumStat / 10`걸음. |
| `; <text>` | 속삭입니다. 범위: 여러 걸음 또는 `SumStat / 100`. |
| `'asay <text>` | 동맹 guild의 모든 구성원에게 메시지를 보냅니다. |
| `'gsay <text>` | 자신의 guild에서 접속 중인 구성원에게 메시지를 보냅니다. |
| `'rsay <text>` | 같은 종족의 구성원에게 메시지를 보냅니다: hobbits, elves, dwarves, drow, vampires, orcs. |

## 제작

| 명령어 | 용도 |
| --- | --- |
| `'pc craft <number>` | 한 번 성공하면 선택한 물품의 제작을 지정 횟수만큼 반복합니다. |
| `'craftcreate 0` | 자원을 아끼는 훈련 모드로서 제작한 물품을 파괴합니다. |
| `'craftcreate 1` | 제작한 물품을 다시 보관합니다. |
| `'pc craft pack` | 제작 물품을 넣을 가방을 선택합니다. 제한: 가방당 241개. |

## 캐릭터와 기술

| 명령어 | 용도 |
| --- | --- |
| `'pc heal self` | 자신에게 bandages를 사용합니다. |
| `'pc heal lt` | 마지막 대상에게 bandages를 사용합니다. |
| `'pc quaf <type>` | 지정한 potion 유형을 마십니다: `agile`, `cure`, `expl`, `heal`, `ns`, `posion`, `refresh`, `str`, `mana`, `lsd`. 사용 가능한 철자에는 `quaf`와 `posion`이 포함됩니다. |
| `'pc follow start` | 따라갈 대상을 선택합니다. 다시 호출하면 따라가기를 멈춥니다. |
| `'pc recharge on` / `'pc recharge off` | Mark 중 rune 충전을 켜거나 끕니다. 확률: 30%. |
| `'pc repeat on` / `'pc repeat off` | 자원 채집 자동 반복을 켜거나 끕니다. |
| `'pc autoarm on` / `'pc autoarm off` | `pc heal`과 `pc quaf` 뒤 무기 자동 재장착을 켜거나 끕니다. |
| `'pc mine <direction>` | 캐릭터를 기준으로 선택한 방향에서 ore를 채굴합니다: `center\|n\|s\|e\|w\|ne\|se\|sw\|ne`. |
| `'pc <skill>` | 기술의 전체 이름이나 아래 표의 약어 중 하나를 사용합니다. |

### 기술 이름과 약어

| 기술 | 허용 형식 |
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
| Item Identification | `ITEMID`, `II` |
| Meditation | `MEDITATION`, `MED` |
| Peacemaking | `PEACEMAKING`, `PM` |
| Poisoning | `POISONING`, `POISON` |
| Provocation | `PROVOCATION`, `PROV` |
| Remove Trap | `REMOVETRAPS`, `RTRAP`, `REMOVET`, `RT` |
| Spirit Speak | `SPIRITSPEAK`, `SPIRITS`, `SPIRIT`, `SS` |
| Stealing | `STEALING`, `STEAL` |
| Stealth | `STEALTH`, `STLTH` |
| Taste Identification | `TASTEID`, `TASTE` |
| Tracking | `TRACKING`, `TRACK` |

## 감옥과 능력치

| 명령어 또는 문구 | 용도 |
| --- | --- |
| `jail time left` | 캐릭터가 감옥에 있을 때 남은 수감 시간을 초 단위로 표시합니다. |
| `i want to be weakened` | 파란색 humanoid NPC 근처에서 Strength를 한 점 낮춥니다. |
| `i want to be slower` | 해당 NPC 근처에서 Dexterity를 한 점 낮춥니다. |
| `i want to be stupid` | 해당 NPC 근처에서 Intelligence를 한 점 낮춥니다. |
| `i want to lock my <str\|dex\|int>` | 선택한 능력치의 성장을 잠급니다. |
| `i want to unlock my <str\|dex\|int>` | 선택한 능력치의 성장 잠금을 해제합니다. |

서버가 반복된 능력치 감소 명령어 여러 개를 지연 처리할 수 있습니다. 무작정 반복하지 마십시오. 다섯 번 반복하면 능력치가 다섯 점 낮아질 수 있습니다.

## 애완동물 제어

`<name>`을 애완동물 이름으로 바꾸십시오.

| 문구 | 용도 |
| --- | --- |
| `<name> come` | 애완동물을 자신에게 부릅니다. |
| `<name> kill` | 애완동물에게 선택한 대상을 공격하라고 명령합니다. |
| `<name> follow` | 애완동물에게 주인을 따라가라고 명령합니다. |
| `<name> stop` | 애완동물을 멈춥니다. |
| `<name> release` | 애완동물을 풀어 줍니다. |
| `<name> transfer` | 대상 커서로 애완동물을 다른 주인에게 양도합니다. |

## 집 제어

집 안에서 이 문구를 말하고 나타나는 대상 커서로 필요한 물체를 선택하십시오.

| 문구 | 용도 |
| --- | --- |
| `I wish to lock this down` | 집 안의 물품을 고정합니다. |
| `I wish to secure this` | container를 집주인과 친구만 이용할 수 있게 합니다. |
| `I wish to release this` | 고정되거나 보호된 물품을 해제합니다. |
| `I wish to remove this` | 서버 규칙에 따라 선택한 집 물품을 제거합니다. |

## 선박 제어

| 문구 | 용도 |
| --- | --- |
| `Forward` | 앞으로 이동하기 시작합니다. |
| `Backward` | 뒤로 이동하기 시작합니다. |
| `Turn left` | 왼쪽으로 돕니다. |
| `Turn right` | 오른쪽으로 돕니다. |
| `Turn around` | 선박을 180도 회전합니다. |
| `One left` | 왼쪽으로 한 타일 이동합니다. |
| `One right` | 오른쪽으로 한 타일 이동합니다. |
| `Drop anchor` | 닻을 내리고 선박을 멈춥니다. |
| `Raise anchor` | 닻을 올립니다. |
| `Convert to deed` | 선박을 다시 deed로 변환합니다. |

## 은행 계좌

이 명령어는 banker 근처에서 작동합니다.

| 명령어 | 용도와 조건 |
| --- | --- |
| `'bank add` | gold를 선택해 은행 계좌에 입금합니다. 수수료는 1%입니다. |
| `'bank withdraw` | 계좌에서 gold를 인출합니다. 수수료는 4%입니다. |
| `'bank balance` | 계좌 잔액을 표시합니다. |
| `'bank bill <number>` | 지정 금액의 check를 만듭니다. 비용은 250 gold입니다. |

## 길드

이 명령어는 guild stone 근처에서 작동합니다.

| 명령어 | 용도와 조건 |
| --- | --- |
| `'guild cloak 1` | 표준 guild cloak를 구입합니다. 가격은 1 000 gold이며 50%가 treasury에 들어갑니다. |
| `'guild cloak 2` | 물리 방어 `+5`와 모든 마법 저항 `+5`가 있는 cloak를 구입합니다. 가격은 10 000 gold이며 50%가 treasury에 들어갑니다. |
| `'guild cloak 3` | 속성과 가격이 형태 2와 같습니다. |
| `'guild cloak 4` | 물리 방어 `+9`와 모든 마법 저항 `+9`가 있는 cloak를 구입합니다. 가격은 100 000 gold이며 50%가 treasury에 들어갑니다. |
| `'guild cloak 5` | 속성과 가격이 형태 2와 같습니다. |
| `'guild pay` | guild tax를 냅니다. |
| `'guild pay 0` | 미납액 전부를 냅니다. |
| `'guild pay <number>` | 지정 금액을 냅니다. |
| `'guild balance` | guild treasury 잔액을 표시합니다. |

### 길드 Master only

| 명령어 | 용도와 조건 |
| --- | --- |
| `'guild tax` | 모든 구성원에게 설정된 세금을 징수합니다. |
| `'guild tax <number>` | 모든 구성원의 세금을 설정합니다. |
| `'guild tax <number> <serial>` | 한 캐릭터의 세금을 설정합니다. |
| `'guild showtax` | 미납액 표를 표시합니다. |
| `'guild withdraw <number>` | treasury의 돈을 check로 인출합니다. 최소: 1 000 gold, check 비용: 250 gold. |

## 기타 캐릭터 명령어

| 명령어 | 용도 |
| --- | --- |
| `'pc status` | karma, fame, kills, 포만도, 마법 저항을 표시합니다. |
| `'pc net` | 서버 메시지와 물체의 표시 설정을 엽니다. |
| `'pc net all on` / `'pc net all off` | 모든 시스템 메시지를 켜거나 끕니다. |
| `'pc norrobe on` / `'pc norrobe off` | resurrection robe를 입은 상태의 부활을 켜거나 끕니다. `norrobe`는 이 명령어에서 쓰는 철자입니다. |
| `'pc lock <password>` | 캐릭터의 은행 접근을 잠급니다. 비밀번호를 Wiki나 스크립트에 절대로 기록하거나 저장하지 마십시오. |
| `'pc unlock <password>` | 은행 접근 잠금을 해제합니다. 비밀번호를 Wiki나 스크립트에 절대로 기록하거나 저장하지 마십시오. |

함께 보기: [Age of Power](KO-Age-of-Power), [퀘스트](KO-Age-of-Power-Quests), [제작과 자원](KO-Age-of-Power-Crafting), [영문 설명서](Manual-EU).

<!-- LOCALIZED-NAVIGATION:START -->
**탐색:**
- [안내서](Manual-KO)
- [설치](KO-Installation)
- [Bad Newbie](KO-Bad-Newbie)
- [Basic Runtime 및 IDE](KO-Basic)
- [AutoLoad 및 매크로](KO-AutoLoad)
- [API 매뉴얼](KO-API-Manual)
- [전체 Runtime API](Runtime-API-Manual)
- [빌드 및 테스트](KO-Build-and-Testing)
- [문제 해결](KO-Troubleshooting)
- [언어](Languages)

**Age of Power:**
- [개요](KO-Age-of-Power)
- [서버 명령어](KO-Age-of-Power-Console-Commands)
- [퀘스트](KO-Age-of-Power-Quests)
- [제작](KO-Age-of-Power-Crafting)
- [자원](KO-Age-of-Power-Resources)
- [아이템 카탈로그](KO-Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
