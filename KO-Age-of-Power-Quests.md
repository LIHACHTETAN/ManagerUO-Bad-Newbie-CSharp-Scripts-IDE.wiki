# Age of Power — 퀘스트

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

## Hunter Guild 기본 사항

1. 필요한 Hunter Guild NPC를 찾습니다. Xenos, Barton, Nolan, Tyrone은 의뢰를 판매하고 Mark는 의뢰를 제공하며 Mortram은 별도의 Cult 의뢰를 담당합니다.
2. 이용 가능한 퀘스트 NPC는 이름 앞에 `!`를 표시합니다. 의뢰를 받으면 `?`로 바뀌고 완료하면 `v`로 바뀝니다.
3. 의뢰에 필요한 Mutant는 붉은 해골과 교차된 뼈로 표시됩니다.
4. quest deed를 배낭에 보관하십시오. 꺼내면 진행 상황이 취소되며 캐릭터가 죽은 뒤에도 deed는 캐릭터에게 남습니다.
5. 목표를 완료한 뒤 `v`를 표시하는 NPC에게 돌아갑니다.

퀘스트 아이콘에는 `AOP-fonts.zip`이 필요합니다. 의뢰 사이에는 대기 시간이 있으며 02.06.2025에 단축되었습니다.

## 퀘스트 NPC 위치

| NPC | 위치 | 좌표 | 역할 |
| --- | --- | --- | --- |
| Benedict | Britain | — | quest potions를 받습니다. |
| Xenos | Yew | `475, 846` | Hunter Guild 의뢰 세 개를 판매합니다. |
| Barton | Skara Brae | `891, 2390` | Hunter Guild 의뢰 세 개를 판매합니다. |
| Nolan | Trinsic, Paladin Island | `1983, 2735` | Hunter Guild 의뢰 세 개를 판매합니다. |
| Tyrone | Britain | — | Hunter Guild 의뢰 네 개를 판매합니다. |
| Mark | Orc Fort | — | 요새를 지배하는 길드 구성원에게 의뢰 세 개를 제공합니다. |
| Mortram | Vesper, 중앙 광장 서쪽 | `2857, 808` | Cultist 의뢰, Blood Crossbow 설계도 및 Shards of the Cult. |
| Van | Vesper, 중앙 광장 서쪽 | `2857, 808` | Blood Crossbow의 poison 및 fire 업그레이드 조리법을 판매합니다. |
| Mika | Vesper, 중앙 광장 서쪽 | `2857, 808` | Cultist 비밀 문서를 받고 근처 제단을 진행시킵니다. |

### NPC 및 지형지물 갤러리

| 이미지 | NPC | 위치와 좌표 |
| --- | --- | --- |
| ![Benedict — Britain](images/aop/npc/npc-benedict-britain.jpeg) | Benedict | Britain |
| ![Xenos — Yew](images/aop/npc/npc-xenos-yew.jpeg) | Xenos | Yew; `475, 846` |
| ![Barton — Skara Brae](images/aop/npc/npc-barton-skara-brae.jpeg) | Barton | Skara Brae; `891, 2390` |
| ![Nolan — Trinsic](images/aop/npc/npc-nolan-trinsic.jpeg) | Nolan | Trinsic, Paladin Island; `1983, 2735` |
| ![Tyrone — Britain](images/aop/npc/npc-tyrone-britain.jpeg) | Tyrone | Britain |
| ![Mark — Orc Fort](images/aop/npc/npc-mark-orc-fort.png) | Mark | Orc Fort |
| ![Mortram — Vesper](images/aop/npc/npc-mortram-vesper.png) | Mortram | Vesper, 중앙 광장 서쪽; `2857, 808` |
| ![Van — Vesper](images/aop/npc/npc-van-vesper.png) | Van | Vesper, 중앙 광장 서쪽; `2857, 808` |
| ![Mika — Vesper](images/aop/npc/npc-mika-vesper.png) | Mika | Vesper, 중앙 광장 서쪽; `2857, 808` |

## 상시 의뢰

### Mutant Lord of Abyss

- **NPC:** `Xenos`
- **위치:** Yew
- **좌표:** `475, 846`
- **획득:** Xenos에게서 의뢰를 구매하고 quest deed를 배낭에 보관합니다.
- **목표:** `10 Mutant Lord of Abyss`를 처치합니다. 유효한 대상에는 붉은 해골과 교차된 뼈가 표시됩니다.
- **완료:** `v` 표시가 나타나면 Xenos에게 돌아갑니다.
- **보상:** `60 000` gold, `2 000` fame 및 6일 동안 사용할 수 있는 직업별 이름 있는 무기: warrior — `No-Dachi`; mage — `Amethyst Staff`; archer — `Composite bow`.

#### 보상 아이템 유형

| No-Dachi | Composite Bow |
| --- | --- |
| ![No-Dachi 삽화](images/aop/quest/reward-no-dachi-illustration.jpg) | ![Composite Bow 삽화](images/aop/quest/reward-composite-bow-illustration.jpg) |

| No-Dachi | Composite Bow |
| --- | --- |
| ![No-Dachi 아이콘](images/aop/quest/reward-no-dachi.gif) | ![Composite Bow 아이콘](images/aop/quest/reward-composite-bow.gif) |

이 이미지는 기본 아이템 유형을 보여 줍니다. 임시 퀘스트 보상은 색상, 이름 또는 추가 속성이 다를 수 있습니다.

### Mutant elder gazer

- **NPC:** `Xenos`
- **위치:** Yew
- **좌표:** `475, 846`
- **획득:** Xenos에게 `3 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant elder gazer`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Xenos에게 돌아갑니다.
- **보상:** `38 000` gold 및 `850` fame.

### Mutant ogre lord

- **NPC:** `Xenos`
- **위치:** Yew
- **좌표:** `475, 846`
- **획득:** Xenos에게 `3 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant ogre lord`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Xenos에게 돌아갑니다.
- **보상:** `31 500` gold 및 `700` fame.

### Mutant Collector of souls

- **NPC:** `Barton`
- **위치:** Skara Brae
- **좌표:** `891, 2390`
- **획득:** Barton에게 `5 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `10 Mutant Collector of souls`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Barton에게 돌아갑니다.
- **보상:** `60 000` gold, `2 000` fame 및 `Lesser potion of weapon master`. 다른 보상 종류에는 `No-Dachi`, `Amber staff`, `Composite bow`가 나열되지만 직업 연결이나 아이템 수량은 없습니다.

### Mutant basilisk

- **NPC:** `Barton`
- **위치:** Skara Brae
- **좌표:** `891, 2390`
- **획득:** Barton에게 `3 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant basilisk`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Barton에게 돌아갑니다.
- **보상:** `36 000` gold 및 `800` fame.

### Mutant Fire gargoyle

- **NPC:** `Barton`
- **위치:** Skara Brae
- **좌표:** `891, 2390`
- **획득:** Barton에게 `1 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `20 Mutant Fire gargoyle`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Barton에게 돌아갑니다.
- **보상:** `21 000` gold 및 `360` fame.

### Mutant stone harpy

- **NPC:** `Nolan`
- **위치:** Trinsic, Paladin Island
- **좌표:** `1983, 2735`
- **획득:** Nolan에게 `1 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `20 Mutant stone harpy`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Nolan에게 돌아갑니다.
- **보상:** `18 000` gold 및 `300` fame.

### Mutant ancient brown wyrm

- **NPC:** `Nolan`
- **위치:** Trinsic, Paladin Island
- **좌표:** `1983, 2735`
- **획득:** Nolan에게 `5 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `10 Mutant ancient brown wyrm`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Nolan에게 돌아갑니다.
- **보상:** `120 000` gold, `4 000` fame 및 6일 동안 사용할 수 있는 직업별 이름 있는 무기: warrior — `No-Dachi`; mage — `Amber staff`; archer — `Composite bow`.

### Mutant elder lich

- **NPC:** `Nolan`
- **위치:** Trinsic, Paladin Island
- **좌표:** `1983, 2735`
- **획득:** Nolan에게 `3 000` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant elder lich`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Nolan에게 돌아갑니다.
- **보상:** `45 000` gold 및 `1 000` fame.

### Giant rat

- **NPC:** `Tyrone`
- **위치:** Britain
- **좌표:** —
- **획득:** Tyrone에게서 의뢰를 받고 deed를 배낭에 보관합니다.
- **목표:** `10 Giant rat`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Tyrone에게 돌아갑니다.
- **보상:** —

### Mutant bone Magi

- **NPC:** `Tyrone`
- **위치:** Britain
- **좌표:** —
- **획득:** Tyrone에게 `500` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `10 Mutant bone Magi`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Tyrone에게 돌아갑니다.
- **보상:** `3 600` gold 및 `70` fame.

### Mutant skeletal knight

- **NPC:** `Tyrone`
- **위치:** Britain
- **좌표:** —
- **획득:** Tyrone에게 `500` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant skeletal knight`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Tyrone에게 돌아갑니다.
- **보상:** `15 700` gold 및 `350` fame.

### Mutant mummy

- **NPC:** `Tyrone`
- **위치:** Britain
- **좌표:** —
- **획득:** Tyrone에게 `500` gold를 지불하고 의뢰를 구매한 뒤 deed를 배낭에 보관합니다.
- **목표:** `15 Mutant mummy`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Tyrone에게 돌아갑니다.
- **보상:** `11 200` gold 및 `245` fame.

### Fire lord

- **NPC:** `Mark`
- **위치:** Orc Fort
- **좌표:** —
- **획득:** Orc Fort를 지배하는 길드의 구성원이 되어 Mark에게서 의뢰를 받고 deed를 배낭에 보관합니다.
- **목표:** `20 Fire lord`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Mark에게 돌아갑니다.
- **보상:** —

### White wyrm

- **NPC:** `Mark`
- **위치:** Orc Fort
- **좌표:** —
- **획득:** Orc Fort를 지배하는 길드의 구성원이 되어 Mark에게서 의뢰를 받고 deed를 배낭에 보관합니다.
- **목표:** `15 White wyrm`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Mark에게 돌아갑니다.
- **보상:** —

### Flame bird

- **NPC:** `Mark`
- **위치:** Orc Fort
- **좌표:** —
- **획득:** Orc Fort를 지배하는 길드의 구성원이 되어 Mark에게서 의뢰를 받고 deed를 배낭에 보관합니다.
- **목표:** `15 Flame bird`를 처치합니다.
- **완료:** `v` 표시가 나타나면 Mark에게 돌아갑니다.
- **보상:** Gold, fame, `Orc's warrior mask`, `Orc's archer mask`, `Orc's mage mask`; 수량과 선택 규칙은 명시되어 있지 않습니다.

## Britain — Benedict 물약 교환

- **NPC:** `Benedict`
- **위치:** Britain
- **좌표:** —
- **획득:** Benedict에게 quest potions를 가져갑니다.
- **목표:** Benedict에게 quest potions를 줍니다.
- **완료:** Benedict와 교환합니다.
- **보상:** `essence of fireproof` 및 `10 000` gold.

![NPC Benedict](images/aop/quest/benedict-npc-starinnyie-zelya.jpg)

## 상시 Cult 시스템 — Mortram, Van 및 Mika

NPC 세 명 모두 Vesper 중앙 광장 서쪽 `2857, 808`에 있습니다.

### Cultists

![Cultist 종류](images/aop/quest/cultist-reference.png)

### Mortram

- **NPC:** `Mortram`
- **위치:** Vesper, 중앙 광장 서쪽
- **좌표:** `2857, 808`
- **획득:** Mortram과 대화합니다.
- **목표:** Britain의 주요 던전에 있는 특히 위험한 Cult 구성원을 사냥합니다.
- **완료:** 의뢰를 마친 뒤 Mortram에게 돌아갑니다.
- **보상:** Gold 및 Blood Crossbow 제작 설계도.

### Van

- **NPC:** `Van`
- **위치:** Vesper, 중앙 광장 서쪽
- **좌표:** `2857, 808`
- **획득:** Blood Crossbow용 poison 업그레이드 조리법 또는 hot-blood/fire 업그레이드 조리법을 구매합니다. [무기 조리법](KO-Age-of-Power-Crafting-Weapons)도 참고하십시오.
- **목표:** 길들일 수 있는 위험한 독성 생물에게서 poison 재료를 얻거나 강력한 fire 생물에게서 hot blood를 얻습니다.
- **완료:** 선택한 Blood Crossbow 업그레이드를 제작합니다.
- **보상:** 피해, 속도 및 추가 속성이 높지만 수명이 크게 짧아진 Blood Crossbow.

### Mika와 제단

- **NPC:** `Mika`
- **위치:** Vesper, 중앙 광장 서쪽
- **좌표:** `2857, 808`
- **획득:** Britain의 주요 던전에 있는 Cult NPC가 떨어뜨리는 비밀 문서를 모읍니다.
- **목표:** 문서를 Mika에게 건네 공동 제단 활성화를 진행합니다.
- **완료:** 제단의 불꽃 4개가 모두 타오르고 오망성이 피로 덮이면 오망성 중앙에 우두머리 위치 힌트가 나타납니다.
- **보상:** Mika가 각 문서에 대한 대금을 지급합니다.

#### 제단 상태

| 비활성 제단 | 활성화된 제단 |
| --- | --- |
| ![비활성 Cult 제단](images/aop/quest/cult-altar-inactive.png) | ![활성화된 Cult 제단](images/aop/quest/cult-altar-active.png) |

## Shards of the Cult — Mortram — 19.08.2025

- **NPC:** `Mortram`
- **위치:** Vesper, 중앙 광장 서쪽
- **좌표:** `2857, 808`
- **획득:** Mortram에게서 Hunter Guild 의뢰를 받습니다.
- **목표:** 여러 던전에 있는 Cult 영혼의 유령 잔해인 `Void Remnant`를 파괴합니다.
- **완료:** Mortram에게 돌아갑니다.
- **보상:** Gold; archer — 균형 잡힌 활; warrior — 방패; mage — 마법사 모자.

과거의 날짜 지정 이벤트는 [퀘스트 보관함](KO-Age-of-Power-Quest-Archive)에 있습니다. 함께 보기: [Age of Power](KO-Age-of-Power), [콘솔 명령어](KO-Age-of-Power-Console-Commands), [제작](KO-Age-of-Power-Crafting).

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
