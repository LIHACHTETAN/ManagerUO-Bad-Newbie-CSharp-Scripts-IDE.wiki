[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap: 서버, 참가자와 공유 지도

Manager와 Full Client의 내장 지도는 호환되는 EnhancedMap 서버에 연결할 수 있습니다. 두 프로그램은 서버 프로필, 지도 데이터 및 지도 서버 연결을 공유합니다.

Manager 창이 활성 상태이면 EnhancedMap은 선택한 프로필의 캐릭터 좌표를 전송합니다. Full Client의 게임 창이 활성 상태이면 해당 창의 캐릭터 좌표를 전송합니다. 좌표 출처를 바꿔도 기존 지도 서버 연결이 유지됩니다. 게임 창이 닫혀 있어도 Manager에서 접속 중인 캐릭터를 선택할 수 있습니다.

## 연결

1. Manager에서는 지도의 연결 영역을 엽니다. Full Client에서는 지도를 마우스 오른쪽 버튼으로 클릭한 뒤 **EnhancedMap 서버**를 선택합니다. Full Client의 연결 설정, 프로필 목록 및 하위 메뉴에는 어두운 반투명 컨텍스트 메뉴 스타일이 적용됩니다. 서버 프로필을 추가합니다.
2. 프로필 이름, 주소, 포트, 지도 서버 사용자 이름을 입력하고 저장합니다. 일반적인 포트는 8887이지만 해당 서버의 포트를 사용해야 합니다.
3. 비밀번호를 입력하고 연결합니다. 지도 서버 관리자가 계정 정보를 제공합니다.
4. 필요하면 비밀번호 저장, 자동 연결, 재연결을 켜고 재시도 간격을 설정합니다.

게임 중에도 EnhancedMap 설정을 열 수 있습니다. Manager는 저장된 비밀번호를 읽을 때 선택한 서버 프로필의 현재 정보를 확인합니다.

## 참가자, 카메라와 메시지

- 목록에는 같은 서버 방의 사용자가 표시됩니다. 수신한 체력, 스태미나, 마나를 각각 표시합니다.
- 지도에 표시는 대상을 중앙에 놓고, 추적은 참가자 위치에 따라 지도 카메라를 이동합니다. 캐릭터 이동에는 지도의 이동 동작을 사용합니다.
- 지도를 마우스 오른쪽 버튼으로 클릭하고 **위치로 이동**을 선택합니다. 어두운 반투명 창에 `X,Y`, `X,Y,Z` 또는 육분의 좌표를 입력할 수 있습니다. **좌표 표시**는 지도의 중심을 맞춥니다. **지정 좌표로 걷기**와 **지정 좌표로 달리기**는 캐릭터를 이동시킵니다.
- 채팅은 서버 참가자에게 텍스트를 보냅니다. 공유 표식에는 좌표, 지도, 설명이 포함되며 자신의 표식을 삭제할 수 있습니다.
- 알림은 좌표를 전송합니다. Panic은 캐릭터 갱신의 도움 요청 플래그를 켜며 해제, 게임 로그아웃, 연결 변경 때까지 유지됩니다.
- 게임을 나간 후에도 지도 서버에는 연결된 상태일 수 있습니다. 초기화된 위치 0,0에는 표식을 그리지 않습니다.

## 저장과 호환성

서버 설정은 `Game Manager/Enhanced Map/connections.json`에 저장됩니다. 연결 비밀번호는 현재 Windows 사용자에 맞게 보호되어 같은 이동식 폴더에 저장됩니다. 다른 컴퓨터에서는 다시 입력하세요. 서버 프로필은 공유되며 선택한 서버는 각 캐릭터 프로필에 속합니다.

EnhancedMap 바이너리 프로토콜 2와 3을 지원합니다. 호환되지 않는 서버에는 원인과 해결 방법을 표시합니다. 프로토콜 텍스트는 Latin-1을 사용하므로 지원하지 않는 문자는 바꿔야 합니다. 지도 데이터 영역에서 Definitions, Icon, Maps를 가져오며 잘못된 이미지에는 별도 진단이 표시됩니다.

## 서버 명령

최소 권한 1은 방 관리자, 2는 서버 관리자입니다. adduser, addroom, setpassword, setroompassword의 비밀번호는 별도의 가림 입력란에 입력하므로 아래 텍스트 인수에는 포함되지 않습니다. 권한은 서버가 확인합니다.

| 명령 | 텍스트 인수 | 최소 권한 |
| --- | --- | --- |
| `adduser` | 사용자 방 권한 | 1 |
| `removeuser` | 사용자 | 1 |
| `addroom` | 방 | 2 |
| `removeroom` | 방 | 2 |
| `setpassword` | 사용자 | 1 |
| `setroom` | 사용자 방 | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | 사용자 | 2 |
| `kick` | 사용자 | 1 |
| `ban` | 사용자 | 1 |
| `enableuser` | 사용자 | 1 |
| `allusersinroom` | 방(선택) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | 사용자 권한 | 2 |
| `setloginsys` | 0 또는 1 | 2 |
| `setroompassword` | 방 | 2 |
| `getroompassword` | 방 | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | 초 | 2 |
| `setmaxusersconnection` | 수량 | 2 |
| `sendmsg` | 메시지 | 2 |

sendmsg 지원 여부는 서버 버전에 따라 다릅니다. 방 규칙, 계정, 사용 가능한 명령도 서버가 결정합니다.

## C# 좌표 예제

연결된 캐릭터를 위한 완전한 짧은 .csx 예제입니다. Main 선언은 필요하지 않습니다.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](KO-UO-Commands-15#entry-api-uo-getx) · [UO.GetY](KO-UO-Commands-15#entry-api-uo-gety) · [C# Scripts IDE](KO-CSharp-IDE)

## Manager 지도 조작

버튼, 옵션, 연결, 표식, 좌표와 거리는 지도 위에 모여 있습니다. 지도 영역은 조작 패널 아래에서 시작됩니다. 좁은 창에서는 여러 줄로 배치되며 높이가 낮으면 상단 패널을 스크롤할 수 있습니다. 메뉴와 패널은 지도의 보이는 경계 안에 유지되며 Manager 탭과 분리된 창 모두에 적용됩니다.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## 그래픽 클라이언트에서 EnhancedMap 열기

Full_Client의 지도 안에서 오른쪽 버튼을 클릭하고 상황에 맞는 메뉴 중간의 **EnhancedMap 서버**를 선택하세요. 기존 연결, 참가자, 채팅, 표시 및 명령 창이 열리며 다시 선택하면 이미 열린 창을 앞으로 가져옵니다. 지도 위의 별도 버튼은 제거되었습니다. Manager 지도 상단의 컨트롤은 이전처럼 작동합니다.

<!-- OPTIONS-PAGE-HELP -->
Options에서 Default는 선택한 페이지를 초기화하고, Apply는 현재 페이지를 유지하며 변경 사항을 적용하고, Cancel은 아직 적용하지 않은 변경 사항을 버립니다. 긴 내용은 페이지 안에서 스크롤되며 컨트롤은 페이지 범위 안에 배치됩니다. Options가 열린 상태에서 게임 창 크기를 변경했다면 배치를 갱신하기 위해 Options를 닫았다가 다시 열어야 할 수 있습니다.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## 지도 영역

지도를 마우스 오른쪽 버튼으로 클릭하고 **지도 영역**을 엽니다. 한 변의 길이를 32, 64, 128, 256, 512, 1024칸으로 선택하거나 **전체 지도**를 선택합니다. 지도 위에서 마우스 휠을 굴려 확대하거나 축소합니다. 캐릭터 추적은 계속 유지됩니다.
