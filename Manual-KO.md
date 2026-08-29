# ClassicUO — 한국어 안내서

<!-- LOCALIZED-NAVIGATION:START -->
## 빠른 시작

- [홈](Manual-KO)
- [프로젝트 소개](Manual-KO)
- [설치](KO-Installation)
- [에디션 및 패키지 구성](Manual-KO)
- [언어](Languages)

## ClassicUO / Bad Newbie

- [Bad Newbie 기능](KO-Bad-Newbie)
- [글꼴 및 색상](KO-Bad-Newbie)
- [Hover Cards 및 Info Bar](KO-Bad-Newbie)
- [시전 및 이동](KO-Bad-Newbie)
- [현지화](KO-Bad-Newbie)
- [설정 및 프로필](KO-Bad-Newbie)

## Age of Power

- [세계 개요](KO-Age-of-Power)
- [콘솔 명령어](KO-Age-of-Power-Console-Commands)
- [퀘스트 및 NPC](KO-Age-of-Power-Quests)
- [제작 — 목차](KO-Age-of-Power-Crafting)
- [아이템 카탈로그: 자원, 기술 및 도구](KO-Item-Guide-Age-of-Power)
- [자원 및 획득 방법](KO-Age-of-Power-Resources)

## Yoko Injection

- [Runtime](KO-Yoko)
- [Yoko IDE](KO-Yoko)
- [스크립트 빠른 시작](KO-Yoko)
- [AutoLoad 및 매크로](KO-AutoLoad)
- [API 매뉴얼 및 Inspector](KO-API-Manual)
- [전체 Runtime API](Runtime-API-Manual)
- [API 알파벳 색인](Runtime-API-Alphabetical-Index)
- [Runtime API 감사](Runtime-API-Audit)

## 개발 및 게시

- [아키텍처](KO-Build-and-Testing)
- [소스에서 빌드](KO-Build-and-Testing)
- [테스트](KO-Build-and-Testing)
- [문제 해결](KO-Troubleshooting)
- [FAQ](KO-Troubleshooting)
- [보안 및 규칙](KO-Troubleshooting)
- [파일 업로드 순서](KO-Build-and-Testing)
- [Wiki 게시](KO-Build-and-Testing)
<!-- LOCALIZED-NAVIGATION:END -->

![ClassicUO Age of Power — 키이우, 전사, 우크라이나 상징](images/wiki-hero-kyiv-warrior.png)

## 상세 안내

- [설치 및 첫 실행](KO-Installation)
- [Bad Newbie 기능 및 설정](KO-Bad-Newbie)
- [Age of Power 개요](KO-Age-of-Power)
- [서버 콘솔 명령어](KO-Age-of-Power-Console-Commands)
- [퀘스트](KO-Age-of-Power-Quests)
- [제작](KO-Age-of-Power-Crafting)
- [자원](KO-Age-of-Power-Resources)
- [Yoko Runtime 및 IDE](KO-Yoko)
- [AutoLoad, 매크로 및 스크립트 저장](KO-AutoLoad)
- [API Manual 및 Inspector](KO-API-Manual)
- [소스 빌드 및 테스트](KO-Build-and-Testing)
- [문제 해결](KO-Troubleshooting)

## 이 에디션 소개

**ClassicUO — Bad Newbie & Yoko Injection Edition**은 Windows x64용 비공식 빌드입니다. ClassicUO, Bad Newbie 확장 설정, Yoko Injection Runtime, 별도의 Eclipse Theia IDE 창, 현재 Runtime 등록 정보로 생성되는 API Manual을 통합합니다.

Ultima Online 게임 데이터는 포함되지 않습니다. Electronic Arts, Broadsword, Ultima Online 또는 ClassicUO 팀의 공식 제품이 아닙니다.

## 패키지 구성

- `client` — Yoko가 포함된 실행 가능한 전체 클라이언트;
- `project` — 전체 에디션 소스 코드;
- `client-without-yoko` — Bad Newbie만 포함된 클라이언트;
- `project-without-yoko` — Yoko가 없는 소스 코드;
- `open-font-pack` — 선택 가능한 오픈 라이선스 글꼴;
- `verification` — 빌드 및 테스트 보고서.

## 설치

1. 릴리스 압축 파일을 쓰기 가능한 별도 폴더에 풉니다.
2. `client` 또는 `client-without-yoko`를 선택합니다.
3. `ClassicUO.exe`를 실행합니다.
4. 합법적으로 보유한 Ultima Online 데이터 폴더를 지정합니다.
5. 서버와 계정을 설정합니다.

ZIP의 SHA-256을 인접한 `.sha256.txt` 파일의 값과 비교하십시오.

## Bad Newbie

**Options → Bad Newbie**를 엽니다. 주요 기능:

- 시야 거리 및 영토 표시선;
- 최대 5개의 추가 타일을 사용하는 장애물 우회;
- 자신, 다른 플레이어, NPC/몬스터별 독립 시전 표시기;
- `0–200`픽셀의 표시기 길이. `0`은 숨김;
- UI, journal, chat, overhead, 이름, 피해량, tooltip, hover 카드, 시전 이름별 글꼴·크기·색상;
- `Fonts` 폴더의 `.ttf` 및 `.otf`;
- 캐릭터, 아이템, backpack, 중첩 컨테이너, 장비, tile용 hover 카드;
- Info Bar, AutoLoot, AutoBuy 및 AutoSell.

**Use original game/source color**를 사용하면 글꼴을 변경해도 원래의 동적 UO hue가 유지되며 글자가 검게 변하지 않습니다.

Hover 카드는 서버 이름, 로컬 라벨, serial, graphic/body/tile ID, hue, 수량, 좌표, container, layer 및 수신된 속성처럼 클라이언트가 실제로 가진 정보만 표시합니다. 서버가 보내지 않은 숨겨진 값은 추측하지 않습니다.

## Yoko Runtime

Yoko BASIC 진입점:

```vb
SUB Main()
    UO.Print('Yoko started')
END SUB
```

파일을 열거나 수정하면 전체 문서가 즉시 인덱싱됩니다. 끝까지 스크롤할 필요가 없습니다. 여러 스크립트를 동시에 실행할 수 있으며 각 스크립트는 독립적인 상태를 가집니다.

긴 반복문에는 `UO.Wait(...)`를 사용하여 클라이언트 UI가 계속 응답하도록 해야 합니다.

## Yoko IDE

IDE는 **Eclipse Theia**와 Monaco를 사용합니다. Explorer, Editor, Outline, Problems, Output, Debug Console, API Inspector, Variables, Watch, Call Stack 및 API Manual이 포함됩니다.

상태 색상: 녹색—실행 중, 노란색—일시 정지, 검정/일반 테마 색상—선택되어 있고 중지됨.

| 동작 | 키 |
| --- | --- |
| 현재 스크립트 실행 | `F5` |
| 디버깅 없이 `SUB Main` 시작 | `Ctrl+F5` |
| 디버깅 시작 | `F4` |
| 문법 검사 | `F6` |
| 일시 정지/재개 | `F7` |
| Continue | `F8` |
| Breakpoint 전환 | `F9` |
| Step Over | `F10` |
| Step Into | `F11` |
| Step Out | `Shift+F11` |
| 중지 | `Shift+F5` |
| 디버깅 다시 시작 | `Ctrl+Shift+F5` |
| 커서 기호 API 문서 | `Ctrl+F1` |

단계 실행 명령은 디버거가 명령문에서 멈춘 상태일 때 사용할 수 있습니다. 현재 실행 줄은 강조 표시됩니다.

## AutoLoad 및 매크로

AutoLoad 파일은 `Autoload` 바로 아래에, 일반 스크립트는 `Autoload\Scripts`에 둡니다. `.sc`, `.inj`, `.bas`, `.txt`를 지원합니다.

**Options → Yoko Injection**에서 활성 파일을 선택합니다. 선택은 캐릭터별로 저장됩니다. 게임 화면에 들어갈 때 선택된 AutoLoad의 `SUB Main()`만 실행됩니다.

**Options → Macros → Classic**:

- **Yoko Auto Load**는 선택한 AutoLoad의 프로시저를 표시하고 키에 연결합니다;
- **Yoko Example**은 완전한 `SUB Main() ... END SUB` 스크립트를 일반 매크로 프로필에 저장합니다.

IDE의 새 이름 없는 파일은 `Autoload\Scripts`에 저장되고, 열어 둔 파일은 원래 경로에 저장됩니다.

## API Manual

Runtime 등록이 유일한 기준입니다. Manual은 실제 시그니처, 매개변수, 기본값, 반환/효과, 허용값, 데이터 경로 및 유효한 Yoko 예제를 표시합니다. 사용자 `SUB`와 `FUNCTION`은 Outline에만 표시됩니다.

API 감사 결과: 누락, 미등록, 잘못된 시그니처, 중복 및 잘못된 예제가 모두 `0`입니다.

## 빠른 문제 해결

- API Manual이 비어 있음: 전체 `client`를 확인하고 이전 IDE 파일을 덮어쓰지 마십시오.
- `Already running: Main`: 다시 시작하기 전에 기존 인스턴스를 중지하십시오.
- F10/F11 비활성: Debug를 시작하고 breakpoint에서 멈추십시오.
- 클라이언트가 멈춤: 반복문에 `UO.Wait(...)`를 추가하십시오.
- NPC 표시기가 없음: NPC/Monster 옵션, 길이, 시야 및 서버 이벤트를 확인하십시오.

자동화를 사용하기 전에 서버 규칙을 확인하십시오. 로그인 정보, 개인 프로필, 로그 또는 보호되는 게임 데이터를 공개하지 마십시오.

<!-- LOCALIZED-NAVIGATION:START -->
**탐색:**
- [안내서](Manual-KO)
- [설치](KO-Installation)
- [Bad Newbie](KO-Bad-Newbie)
- [Yoko Runtime 및 IDE](KO-Yoko)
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
