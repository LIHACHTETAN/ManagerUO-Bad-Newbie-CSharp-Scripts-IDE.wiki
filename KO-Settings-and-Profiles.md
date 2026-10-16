[Українська](Settings-and-Profiles) · [Русский](RU-Settings-and-Profiles) · [English](EN-Settings-and-Profiles) · [Deutsch](DE-Settings-and-Profiles) · [Français](FR-Settings-and-Profiles) · [Italiano](IT-Settings-and-Profiles) · [Español](ES-Settings-and-Profiles) · [繁體中文](ZH-TW-Settings-and-Profiles) · [日本語](JA-Settings-and-Profiles) · [한국어](KO-Settings-and-Profiles)

# 설정 및 프로필


## 저장영역

일부 매개변수는 설치 시 전역적으로 사용되며 일부는 캐릭터 프로필에 저장됩니다.

### 캐릭터 프로필

- 선택된 AutoLoad-파일;
- 객체의 로컬 서명;
- 대부분의 게임 인터페이스 설정;
- 특정 캐릭터의 레이아웃 및 매개변수.

### 전역 설정

- FPS 및 관련 일반 설치 매개변수를 제한합니다.
- 프로필을 전환할 때 저장해야 하는 설정입니다.

## 적용하다

설정 페이지에서 **적용**은 다음을 수행해야 합니다.

1. 필드와 체크박스의 현재 상태를 읽습니다.
2. 활성 클라이언트에 설정을 적용합니다.
3. 올바른 프로필 영역에 적어 두십시오.
4. 페이지를 다시 열 때 확인란을 재설정하지 마세요.

## 중요한 수정 사항

- 실험적 플래그는 적용 후에 저장됩니다.
- FPS는 다시 시작한 후 자동으로 60로 돌아가지 않습니다.
- 클릭 자동 이동을 비활성화하면 이미 예약된 연속이 중지됩니다.
- 표준 UO 단축키를 비활성화해도 사용자 지정 할당은 삭제되지 않습니다.
- 자동 문 열림은 특정 serial 문을 사용하고 반복 요청을 제한합니다.

## 지원

업데이트하기 전에 설정 디렉터리와 사용자 고유의 스크립트를 복사하세요. 프로필을 삭제하지 않고 게시하지 마세요. 프로필에는 캐릭터 이름, 서버 주소, 경로 및 사용자 정의 매크로가 포함될 수 있습니다.

[홈](KO-Home) · [C#](KO-CSharp-Language-Manual) · [IDE](KO-CSharp-IDE) · [API](KO-Runtime-API-Alphabetical-Index) · [예](KO-Examples-and-Recipes)

<!-- MANAGER-PORTABLE -->
<a name="manager-data"></a>
## 관리자: 삭제 및 로컬 데이터

프로필 카드에서 프로필 삭제를 선택하거나 그룹을 선택하고 삭제를 누르세요. 확인 창에 대상 이름이 표시됩니다. 그룹을 삭제하면 소속 프로필도 삭제되며 스크립트 파일은 디스크에 남습니다.

활성 세션을 먼저 중지하세요. 실행 중인 세션이 있으면 해당 프로필이나 그룹을 삭제할 수 없습니다. 확인을 취소하면 데이터가 유지됩니다.

기본 Game Manager 폴더는 Manager 프로그램 옆에 있으며 프로필, 설정, 레이아웃, WebView2 데이터와 새 인증 정보를 저장합니다. Credentials의 암호는 Windows DPAPI로 암호화됩니다. 다른 Windows 사용자나 컴퓨터에서는 다시 입력해야 합니다. 이전 Windows Credential Manager 기록은 교체할 때까지 읽을 수 있습니다.

[명령 모드와 오프라인 IDE](KO-Command-Modes-and-Offline-IDE)
