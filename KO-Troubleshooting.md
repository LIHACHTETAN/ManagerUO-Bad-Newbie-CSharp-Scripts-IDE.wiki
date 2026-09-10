# 문제 해결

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

## API Manual이 비어 있음

1. `client-without-yoko`가 아니라 전체 `client`를 사용하는지 확인합니다.
2. `ClassicUO.exe`만 다른 폴더로 복사해 실행하지 마십시오.
3. Basic IDE/API payload가 전체 클라이언트의 다른 파일과 같은 세트인지 확인합니다.
4. IDE와 ClassicUO를 닫고 전체 클라이언트 폴더에서 다시 시작합니다.
5. 이전 아카이브의 IDE, extension 또는 Runtime 파일을 현재 폴더에 덮어쓰지 마십시오.
6. Output/Logs에서 Runtime metadata 또는 local Theia host 로드 오류를 확인합니다.

화면 틀은 열리지만 API navigation이 완전히 비어 있으면 frontend가 시작되었지만 Runtime catalog를 받지 못한 경우가 많습니다.

## Run이 `launch.json`을 엶

Basic extension의 **Run Current Script**, **Start Script (`SUB Main`) / Run Without Debugging** 또는 **Start Debugging**을 사용하십시오. 일반 Theia/VS Code 명령은 일치하는 debug configuration이 없으면 `launch.json`을 열 수 있습니다.

## `Already running: Main`

Runtime이 같은 스크립트의 `Main` 인스턴스를 active로 유지하고 있습니다. Explorer에서 올바른 스크립트를 선택하고 Stop을 누르십시오. UI 상태가 오래되었다면 IDE를 닫았다 다시 열어 실행 중인 ClassicUO Runtime에서 상태를 다시 읽으십시오. 중지하기 전에 같은 entry point를 중복 실행하지 마십시오.

## `F10`/`F11`이 작동하지 않음

step command는 debugger가 실행 가능한 문장에서 멈춘 경우에만 작동합니다.

1. **Start Debugging** 실행;
2. `F9`로 breakpoint를 설정하거나 첫 중지까지 대기;
3. `F10`, `F11` 또는 `Shift+F11` 사용.

스크립트가 완전히 stopped 상태라면 `selected script is not running`은 정상 메시지입니다.

## 끝까지 스크롤해야 실행됨

이 현상은 이전 구성 요소의 오류입니다. 현재 문서는 열거나 변경할 때 전체가 인덱싱됩니다. IDE, language extension 및 Runtime이 같은 전체 클라이언트에서 온 파일인지 확인하십시오.

## 녹색 또는 노란색 상태 점이 없음

- Explorer에서 해당 스크립트 선택;
- Output에서 실행 성공 확인;
- 상태 Reload/Refresh 수행;
- IDE가 같은 ClassicUO 인스턴스에 연결되었는지 확인;
- 서로 다른 두 클라이언트가 같은 IDE payload를 공유하지 않도록 함.

녹색은 running, 노란색은 paused, 검정/일반 테마 색상은 선택되었고 stopped 상태입니다.

## Basic 명령 실행 시 클라이언트가 잠시 멈춤

- 긴 반복문에 `UO.Wait(...)` 추가;
- 대기 없는 active infinite loop 제거;
- 매 iteration마다 큰 동기 검색을 실행하지 않음;
- 무거운 작업을 yielding 가능한 작은 단계로 분할;
- Macro, Runtime 및 IDE 파일이 같은 클라이언트 세트인지 확인.

## Basic Auto Load에 procedure가 없음

- **Options → Basic IDE**에서 올바른 AutoLoad를 선택하고 **Apply**;
- 파일이 `Autoload` 최상위에 있는지 확인;
- 확장자가 `.sc`, `.inj`, `.bas`, `.txt`인지 확인;
- procedure 문법이 완전한지 확인;
- Macros 페이지를 다시 열어 목록 새로 고침.

## 글꼴이 검게 표시됨

**Use original game/source color**를 켜고 **Apply**를 누르십시오. 이 옵션은 사용자 글꼴에서도 원래 동적 UO hue를 유지합니다. 계속 검다면 이전 font renderer 또는 설정 파일이 섞였는지 확인하십시오.

## NPC/몬스터 시전 표시기가 없음

NPC/Monster 독립 옵션이 켜져 있고 길이가 `0`보다 크며 위치와 색상이 보이고 대상이 시야 안에 있는지 확인합니다. 서버가 필요한 speech, action code 또는 animation을 보내지 않으면 모든 원거리 시전을 감지할 수 없습니다.

## 시전 이름이 표시기에서 떨어져 있음

self/Other Player/NPC/Monster 중 같은 그룹의 설정을 사용하고 있는지, 이전 UI 파일이 섞이지 않았는지 확인합니다. 텍스트는 실제 glyph 너비로 다시 측정되어 표시기 옆에 배치되어야 합니다.

## `Texture not found for sprite`

현재 Ultima Online 데이터에 해당 sprite가 없다는 뜻입니다. 클라이언트는 실패 결과를 cache하고 fallback을 사용합니다. 중요한 객체라면 로컬 client data와 서버의 호환성을 확인하십시오.

## FPS가 기본값으로 돌아감

**Apply**를 눌렀는지, 클라이언트 폴더에 쓰기 권한이 있는지, 다른 폴더의 설정을 섞지 않았는지 확인하십시오. FPS는 설치 전체 설정이며 캐릭터를 바꿔도 달라지지 않아야 합니다.

## Auto Open Doors가 작동하지 않음

옵션이 적용되었고 문이 동작 거리 안에 있으며 서버가 사용을 허용하는지 확인합니다. 클라이언트는 이동 전에 구체적인 door serial을 사용하고 같은 문에 대한 짧은 시간 내 반복 동작을 제한합니다.

## 지원 요청에 포함할 정보

- `client` 또는 `client-without-yoko` 중 무엇을 사용했는지;
- 정확한 재현 단계;
- Output/Logs의 관련 오류 부분;
- 계정, 비밀번호 및 비공개 서버 정보를 제거한 최소 스크립트;
- 항상 발생하는지, 특정 shard/데이터에서만 발생하는지.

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
