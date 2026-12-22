[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# 설치

[ManagerUO V70.0.2 Rev 14](KO-Rev14-Guide)

대상 플랫폼 - Windows x64. 전체 패키지를 쓰기 가능한 별도의 디렉터리에 압축을 풉니다. 울티마 게임 데이터 Online는 별도로 제공됩니다.

| 카탈로그 | 목적지 |
| --- | --- |
| `ManagerUO` | Manager, Full Client 및 C# Scripts IDE가 포함된 설치판 또는 포터블판 폴더 |
| `Project_Manager` | 관리자 소스 및 SessionHost |
| `Project_Full` | 정식 버전의 소스 |

포터블 프로그램은 설치된 .NET 10 Desktop Runtime x64를 사용합니다. Manager에는 Microsoft Edge WebView2 Runtime이 필요하고, C# IDE는 Node.js도 사용합니다. 전체 설치 프로그램에는 이러한 구성 요소와 Visual C++ Redistributable x64의 개별 설치 프로그램이 포함됩니다.

`ManagerUO` 폴더에서 `ClassicUO.Manager.exe`를 실행해 프로필을 관리합니다. Manager는 함께 제공되는 Full Client를 자동으로 찾습니다. 단독으로 플레이하려면 `ClassicUO.exe`를 실행합니다.

`ClassicUO.SessionHost.exe`, `ClassicUO.SessionTools.exe`, `ClassicUO.CompilerHost.exe` 및 공유 라이브러리는 두 실행 파일과 같은 폴더에 있습니다. `Theia` 편집기와 `API Manual`은 하위 폴더에 있습니다.
