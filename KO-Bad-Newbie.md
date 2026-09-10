# Bad Newbie 기능 및 설정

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

**Options → Bad Newbie**는 인터페이스, 월드 표시, 이동 및 일부 자동화 옵션을 한곳에서 관리합니다. 변경 후 **Apply**를 누르십시오. 캐릭터 전용 값은 해당 캐릭터 프로필에, 전역 값은 클라이언트 설치 설정에 저장됩니다.

## 이동, 시야 및 영토 표시선

- 시야 거리를 tile 단위로 설정;
- stamina 검사를 무시하는 옵션;
- 영토 표시선의 반경, 굵기 및 색상;
- 장애물 우회 시 `1–5`개의 추가 tile을 경로 계산에 사용;
- 우회가 필요할 때만 추가 거리를 사용하고 평상시에는 확인된 최단 경로를 선택;
- 각 step 전에 통과 가능 여부를 다시 확인하고 월드 상태가 바뀌면 경로를 다시 계산.

추가 tile 설정은 시전 감지 반경이 아닙니다. 시전 감지는 현재 시야와 클라이언트가 실제로 받은 이벤트를 기준으로 합니다.

## 시전 표시기

다음 세 그룹을 독립적으로 설정할 수 있습니다.

1. 자신의 캐릭터;
2. 다른 플레이어;
3. NPC/몬스터.

각 그룹에는 활성화, 왼쪽/오른쪽/위/아래 위치, 색상, 굵기 및 텍스트 설정이 있습니다. 표시기 길이는 `0–200`픽셀이며 한 단위는 한 픽셀입니다. `0`은 숨김입니다. 시전 이름은 실제 glyph 너비로 측정되어 표시기 바로 옆에 배치됩니다.

Other Player와 NPC/Monster는 클라이언트의 실제 객체 종류로 분류됩니다. 원거리 시전을 감지할 수 있는지는 서버가 speech, action code, animation 등의 필요한 이벤트를 보내는지에도 달려 있습니다.

## 글꼴, 크기 및 색상

다음 텍스트 그룹을 각각 설정할 수 있습니다.

- ClassicUO UI와 메뉴;
- journal과 chat;
- viewport message와 overhead speech;
- 이름과 피해량 표시;
- tooltip과 World Hover;
- 시전 라벨.

클라이언트는 `Fonts` 폴더에서 `.ttf`와 `.otf`를 불러옵니다. 파일을 추가한 뒤 **Reload Fonts folder**를 사용하면 되며 Windows에 글꼴을 설치할 필요가 없습니다.

**Use original game/source color**를 켜면 글꼴 모양만 바뀌고 원래의 동적 UO hue가 유지됩니다. 이 옵션을 끄고 사용자 색상을 선택한 경우에만 지정 색상을 사용합니다.

## World Hover 카드

Hover 카드는 mobile, 지면 아이템, backpack, 중첩 컨테이너, 장착 아이템, static, multi 및 land tile을 지원합니다. 다음을 설정할 수 있습니다.

- 표시 지연 시간;
- 배경색과 배경 투명도;
- 글자색과 글자 투명도;
- 글꼴과 크기;
- 가로 또는 세로 열 배치;
- 표시할 필드.

서버 이름, 로컬 라벨, serial, graphic/body/tile ID, hue, 수량, 좌표, container, layer 및 수신된 속성처럼 클라이언트가 실제로 확보한 값만 표시합니다. 서버가 보내지 않은 숨겨진 피해, 방어 또는 보너스는 추측하지 않습니다.

서버의 정확한 이름이 필요하면 아이템을 한 번 클릭할 때와 유사한 요청 경로를 사용하며 동일 serial에 대한 요청을 제한합니다. **Label item...** 로컬 이름은 캐릭터 프로필에 저장되고 빈 이름을 지정하면 제거됩니다.

## Info Bar

Info Bar는 25개의 실시간 캐릭터 값을 지원합니다. 각 셀은 텍스트와 숫자의 실제 너비를 측정하고, 외곽선과 구분선을 사용하며, 폭을 줄이면 다시 배치됩니다. 내용이 이웃 셀을 넘어가지 않아야 합니다.

Weapon Damage는 확인 가능한 범위만 표시합니다. 우선순위는 서버 확장 status, 무기 OPL, 알려진 클라이언트 기본 데이터입니다. 정보가 없으면 추측한 숫자 대신 `N/A`를 표시합니다.

## 아이템 자동화 및 Experimental

- AutoLoot, AutoBuy, AutoSell은 graphic, hue, 수량, 가격 및 이름으로 규칙 생성;
- 게임 target으로 객체 선택;
- **Auto Open Doors**는 이동 전에 구체적인 door serial을 사용하고 같은 문에 대한 연속 동작을 제한;
- Experimental 체크 상태는 **Apply** 후 저장;
- click automove를 끄면 이미 진행 중인 자동 이동도 취소;
- FPS는 설치 전체 설정이며 적용 후 캐릭터 변경과 재시작 뒤에도 유지.

예상과 다르게 동작하면 이전 파일이 섞이지 않았는지 확인한 뒤 [문제 해결](KO-Troubleshooting)을 보십시오.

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
