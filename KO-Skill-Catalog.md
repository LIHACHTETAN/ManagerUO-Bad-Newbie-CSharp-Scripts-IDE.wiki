[Українська](Skill-Catalog) · [Русский](RU-Skill-Catalog) · [English](EN-Skill-Catalog) · [Deutsch](DE-Skill-Catalog) · [Français](FR-Skill-Catalog) · [Italiano](IT-Skill-Catalog) · [Español](ES-Skill-Catalog) · [繁體中文](ZH-TW-Skill-Catalog) · [日本語](JA-Skill-Catalog) · [한국어](KO-Skill-Catalog)

# 스킬: 이름과 숫자

[홈](KO-Home) · [카탈로그](KO-Reference-Catalogs) · [API 작업별](KO-UO-API-by-Topic)

[UO.UseSkill](KO-UO-Topic-skills#uo-useskill) · [UO.SkillVal](KO-UO-Topic-skills#uo-skillval) · [UO.GetSkillValue](KO-UO-Topic-skills#uo-getskillvalue) · [UO.GetSkillCurrentValue](KO-UO-Topic-skills#uo-getskillcurrentvalue) · [UO.SetSkillLockState](KO-UO-Topic-skills#uo-setskilllockstate)

ALL 52 아래에는 내장 사전 UseSkill/SkillVal의 이름이 있습니다. 이는 임의의 서버가 클라이언트에 보낼 수 있는 모든 기술의 목록이 아닙니다. GetSkillValue/GetSkillCurrentValue/GetSkillCap는 로드된 스킬 이름으로 검색됩니다.Name 또는 처음부터 색인: 추가 스킬이 있을 수 있습니다. 특히, Cast 카탈로그에 Bushido/신비주의 학파가 존재하더라도 UseSkill 사전에 동일한 이름의 줄이 추가되지 않습니다.

이름 UseSkill는 대소문자를 구분하지 않는 방식으로 비교되지만 자동 밑줄 대체나 공백 자르기는 수행되지 않습니다. 표의 정확한 이름을 따옴표로 묶으십시오. 내부 ID는 프로토콜을 설명하기 위해 표시됩니다. 0부터 시작하는 인덱스는 GetSkillValue 및 그 계열을 나타냅니다. 명령군 간에 이 번호를 교환하지 마십시오.

스킬 이름이 버튼으로 활성화될 수 있다는 것을 보장하지는 않습니다. 예를 들어, 은신은 UseSkill를 통해 실행되고, Magery는 Cast를 통해 실행되며, 채광에는 일반적으로 도구와 대상이 필요합니다. 기술 값을 얻는 것 자체가 기술을 훈련시키는 것은 아닙니다. 사용 규칙은 서버에서 설정합니다.

| 이름 UseSkill / SkillVal | 내부 ID | 표준지수 GetSkillValue |
| --- | ---: | ---: |
| `Alchemy` | 1 | 0 |
| `Anatomy` | 2 | 1 |
| `Animal Lore` | 3 | 2 |
| `Item ID` | 4 | 3 |
| `Arms Lore` | 5 | 4 |
| `Parrying` | 6 | 5 |
| `Begging` | 7 | 6 |
| `Blacksmithing` | 8 | 7 |
| `Bowcraft` | 9 | 8 |
| `Peacemaking` | 10 | 9 |
| `Camping` | 11 | 10 |
| `Carpentry` | 12 | 11 |
| `Cartography` | 13 | 12 |
| `Cooking` | 14 | 13 |
| `Detect Hidden` | 15 | 14 |
| `Enticement` | 16 | 15 |
| `Evaluate Intelligence` | 17 | 16 |
| `Healing` | 18 | 17 |
| `Fishing` | 19 | 18 |
| `Forensic Evaluation` | 20 | 19 |
| `Herding` | 21 | 20 |
| `Hiding` | 22 | 21 |
| `Provocation` | 23 | 22 |
| `Inscription` | 24 | 23 |
| `Lockpicking` | 25 | 24 |
| `Magery` | 26 | 25 |
| `Magic Resistance` | 27 | 26 |
| `Tactics` | 28 | 27 |
| `Snooping` | 29 | 28 |
| `Musicianship` | 30 | 29 |
| `Poisoning` | 31 | 30 |
| `Archery` | 32 | 31 |
| `Spirit Speak` | 33 | 32 |
| `Stealing` | 34 | 33 |
| `Tailoring` | 35 | 34 |
| `Animal Taming` | 36 | 35 |
| `Taste Identification` | 37 | 36 |
| `Tinkering` | 38 | 37 |
| `Tracking` | 39 | 38 |
| `Veterinary` | 40 | 39 |
| `Swordsmanship` | 41 | 40 |
| `Mace Fighting` | 42 | 41 |
| `Fencing` | 43 | 42 |
| `Wrestling` | 44 | 43 |
| `Lumberjacking` | 45 | 44 |
| `Mining` | 46 | 45 |
| `Meditation` | 47 | 46 |
| `Stealth` | 48 | 47 |
| `Remove Trap` | 49 | 48 |
| `Necromancy` | 50 | 49 |
| `Focus` | 51 | 50 |
| `Chivalry` | 52 | 51 |

## 이름 차이

내장된 사전에는 Item ID, Enticement, Evaluate Intelligence, Bowcraft, Magic Resistance가 저장됩니다. 업로드된 데이터는 아이템 식별, 불일치, 평가 Intelligence, 보우크래프트/플레칭, 주문 저항이라고 부를 수 있습니다. 읽기의 경우 서버가 표준 순서를 유지하는 경우 해당 표준 인덱스 3, 15, 16, 8, 26를 지정할 수 있습니다. UseSkill의 경우 표의 행을 정확하게 사용하세요. 이 표의 스텔스는 게임의 스텔스 이동 스킬입니다.

## 완전한 예

### 값을 읽는 대신 숨기기를 실행하세요.



Hiding은 스킬명, 1000는 예시의 Delay입니다. UseSkill=1는 요청이 수락되었음을 의미하고, Hidden=1는 클라이언트가 이미 수신한 숨겨진 플래그입니다. 이것은 다른 수표입니다.

### 임계값 이후 알려진 기술의 성장 차단



채굴은 로드된 스킬을 선택합니다. 100.0—수정자가 없는 임계값, 2—차단 모드. 이 명령은 곡괭이를 사용하는 대신 성장 설정을 변경합니다.

### 지수별 부스트 및 기본 가치 비교



GetSkillValue 및 GetSkillCurrentValue는 95.1와 같은 일반 점수를 반환합니다. SkillVal는 10분의 1 정수를 사용합니다: 951. 변환 없이 동일한 임계값과 비교하지 마십시오.

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
