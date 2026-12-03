[Українська](Home) · [English](EN-Home) · [Русский](RU-Home) · [Deutsch](DE-Home) · [Français](FR-Home) · [Italiano](IT-Home) · [Español](ES-Home) · [繁體中文](ZH-TW-Home) · [日本語](JA-Home) · [한국어](KO-Home)

# ClassicUO — BadNewbie & C# Scripts IDE

[V65.0.3 Rev9](https://github.com/LIHACHTETAN/ClassicUO-Bad-Newbie-CSharp-Scripts-IDE/releases/tag/v65.0.3-rev9) · 전체 API 참조는 Manager 및 Full Client 아카이브의 API Manual 폴더에 있습니다.

[게임 세션과 재연결](KO-Sessions-and-Reconnect) · [오류 번호와 해결 방법](KO-Errors)

## Manager UO

Manager UO는 게임 프로필과 세션을 관리합니다. 프로필에서 서버, 캐릭터, Full Client 실행 파일을 설정합니다. Manager에서 프로필을 연결하고 지도와 저널을 보며 스크립트를 시작하거나 중지하고 선택한 프로필의 게임 창을 열 수 있습니다.

[프로필과 설정](KO-Settings-and-Profiles) · [작업 공간, 지도, 저널](KO-Manager-Workspace-and-Journals) · [AutoLoad와 매크로](KO-AutoLoad-and-Macros)

## Full Client

Full Client는 ClassicUO 기반의 BadNewbie가 포함된 Ultima Online 그래픽 클라이언트입니다. 게임 창, 지도, 옵션, 단축키, 자동화 기능을 제공합니다. Manager에서 실행했을 때 그래픽 창을 닫아도 게임 세션과 실행 중인 스크립트는 유지됩니다. Full Client를 단독으로 실행할 수도 있습니다.

[BadNewbie 및 게임 인터페이스](KO-Bad-Newbie-Features) · [설치와 실행](KO-Installation)

## C# Scripts IDE

C# Scripts IDE에서 C# 스크립트를 만들고 편집하고 검사하고 실행할 수 있습니다. Manager와 Full Client에서 IDE를 열 수 있습니다. AutoLoad는 선택한 프로필에 맞춰 설정합니다.

[C# Scripts IDE 사용 방법](KO-CSharp-IDE)

## 시작하기

- [설치 및 구성](KO-Installation)
- [첫 번째 C#-스크립트](KO-CSharp-Quick-Start)
- [편집기 및 힌트](KO-CSharp-IDE)
- [C# 언어 및 표준 라이브러리](KO-CSharp-Language-Manual)
- [AutoLoad 및 매니저](KO-AutoLoad-and-Macros)
<!-- UO-HOME-NAV -->
- [작업별 UO 명령](KO-UO-API-by-Topic) — 이동, 대상 선택, 저널 등의 작업을 찾아볼 수 있습니다.
- [UO 명령 알파벳순 색인](KO-Runtime-API-Alphabetical-Index) — 명령의 정확한 이름으로 찾을 수 있습니다.
- [예](KO-Examples-and-Recipes)

## 클라이언트와 게임 세계

- [BadNewbie](KO-Bad-Newbie-Features)
- [프로필 및 설정](KO-Settings-and-Profiles)
- [카탈로그 및 디렉토리](KO-Reference-Catalogs)
- [다국어 게임 가이드](KO-Languages)

## 완전한 디자인 참고서

[C#](KO-CSharp-Complete-Reference) 구성에 대한 전체 참조 - 별도의 완전한 예가 포함된 키워드, 연산자 및 지시어.

- [EnhancedMap: 서버, 참가자와 공유 지도](KO-Settings-Enhanced-Map)

## Age of Power

- [샤드 안내](KO-Age-of-Power)


[Info / Hide / Mount / Global](KO-Information-and-Shared-Globals)

[명령 모드와 오프라인 IDE](KO-Command-Modes-and-Offline-IDE)
<!-- EXECUTION-OWNERSHIP -->

## 실행 상태와 게임 설정

이 설정은 현재 스크립트 실행에 속합니다. 새 실행은 독립된 엔진/채팅 기본값을 한 번 복사하며 GUI의 Profile을 읽지 않습니다. 스크립트 설정 메서드는 GUI나 이미 실행 중인 다른 스크립트를 변경하지 않습니다. 이름 있는 객체, 형식, 장비 세트, Ignore 목록과 전역 값은 문서에 명시된 공유 범위를 의도적으로 유지합니다.

독립된 채팅 명령은 지속되는 엔진 컨텍스트를 변경합니다. 다음 명령은 그 값을 읽고 새 실행은 복사하지만, 이미 실행 중인 스크립트의 값은 유지됩니다. 채팅 자동화에는 명령이 반환된 뒤에도 작동하는 별도 컨트롤러가 있습니다. GUI 자동화는 별도 설정을 사용합니다.

GUI의 C# IDE 체크 상자는 편집기만 제어하며 엔진 실행은 제어하지 않습니다. Manager의 명시적인 세션 모듈 권한은 별도 제어입니다.

[실행 상태와 게임 설정](KO-Script-Gameplay-Settings)

[Manager: 창, 로그 및 지도](KO-Manager-Workspace-and-Journals)

[Manager, 클라이언트 및 스크립트 오류](KO-Errors)
Manager 세션으로 작업하기
