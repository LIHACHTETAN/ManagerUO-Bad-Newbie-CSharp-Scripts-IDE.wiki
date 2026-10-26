[Українська](Reference-Catalogs) · [Русский](RU-Reference-Catalogs) · [English](EN-Reference-Catalogs) · [Deutsch](DE-Reference-Catalogs) · [Français](FR-Reference-Catalogs) · [Italiano](IT-Reference-Catalogs) · [Español](ES-Reference-Catalogs) · [繁體中文](ZH-TW-Reference-Catalogs) · [日本語](JA-Reference-Catalogs) · [한국어](KO-Reference-Catalogs)

# 카탈로그: 매개변수에 지정할 수 있는 내용

[홈](KO-Home) · [API 작업별](KO-UO-API-by-Topic) · [모든 명령 A~Z](KO-Runtime-API-Alphabetical-Index)

하고 싶은 일을 선택하세요. 카탈로그에는 실제 이름과 의미가 포함되어 있습니다. 명령 링크(구문, 매개변수, 결과 및 전체 예제)를 따라가세요.

| 문제 | 어디로 갈까 | 당신은 무엇을 찾을 것인가 |
| --- | --- | --- |
| 주문 시전 | [모든 주문](KO-Spell-Catalog) | 182 8개 학교의 기록, 정확한 이름, 글로벌 ID, 단어, 시약 및 도전과제 Cast |
| 마법 학교를 선택하세요 | [마법](KO-Spells-Magery) · [강령술](KO-Spells-Necromancy) · [기사도](KO-Spells-Chivalry) · [부시도](KO-Spells-Bushido) · [닌술](KO-Spells-Ninjitsu) · [주문술](KO-Spells-Spellweaving) · [신비주의](KO-Spells-Mysticism) · [마스터리](KO-Spells-Mastery) | 선택된 학교의 별도 후보 목록 |
| 기술 사용 또는 테스트 | [스킬](KO-Skill-Catalog) | 모든 UseSkill 사전 이름, 활성화 및 읽기 차이점, 색인 및 예 |
| 상품 구매 또는 판매 | [스토어 목록](KO-Shop-Lists) | 규칙을 설정하고, 매장을 열고, 제안을 처리하는 방법 규칙은 GetShopList와 어떻게 다릅니까 |
| 항목 또는 컨테이너 선택 | [아이템](KO-UO-Topic-items) · [목표](KO-UO-Topic-targeting) | 직렬, type, 컨테이너 및 타겟팅 작업 |
| 상수 또는 레이어 이해 | [상수 및 특수값](KO-Constants-and-Special-Values) | 장비 레이어, 개체 이름, 방향 및 특수 값 |

## 종종 이해하기 어려운 상황

- **나를 숨기고 싶어요:** [UseSkill("숨기기")](KO-UO-Topic-skills#uouseskill-1). 이렇게 하려면 self, 거리 또는 악명을 추가하지 마세요.
- **캐릭터에게 스킬을 지시하고 싶습니다:** [UseSkill](KO-UO-Topic-skills#uouseskill-1)는 하나의 이름을 사용합니다. 대상은 WaitTargetObject를 별도로 준비합니다.
- **이동 주문을 사용하고 싶습니다:** [Cast](KO-UO-Topic-magic#uocast-1)는 [주문 목록](KO-Spell-Catalog)에서 이름을 따왔습니다. 룬은 [대상](KO-UO-Topic-targeting#uowaittargetobject-1)을 별도로 설정하세요.
- **항공편을 확인하고 싶습니다:** [Flying](KO-UO-Topic-character#uoflying)은 상태를 읽습니다. [ToggleFly](KO-UO-Topic-character-Part-4#uotogglefly)가 전환을 요청합니다.
- **동시에 여러 가지 악명을 얻고 싶습니다.** [FindNotoriety](KO-UO-Topic-search-Part-2#uofindnotoriety)가 마스크 5|6에 대해 설명합니다. Cast는 이러한 필터를 허용하지 않습니다.


[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)
