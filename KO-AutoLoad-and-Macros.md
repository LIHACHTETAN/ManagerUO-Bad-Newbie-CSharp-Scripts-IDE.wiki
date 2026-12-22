[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad 및 관리자

작업 스크립트의 확장자는 `.csx`입니다.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

독립형 전체 클라이언트에서는 선택한 AutoLoad가 캐릭터 프로필에 저장됩니다. 관리자에서 스크립트 목록은 특정 프로필에 저장됩니다. 편집기에 파일을 추가한다고 해서 그 자체로 다음 실행 세트에 기록되는 것은 아닙니다.

스크립트는 프로필이 속한 세션에서 실행됩니다. 게임 보기를 닫거나 IDE로 인해 다른 캐릭터의 상태가 뒤섞여서는 안 됩니다.

<a name="autoload-launch-rules"></a>
## AutoLoad 시작 규칙

코드와 종속성이 그대로면 일반 실행과 AutoLoad에서 검증된 컴파일 결과를 다시 사용할 수 있습니다. 편집 후 파일을 저장하면 다음에 디스크에서 실행할 때 새 코드가 적용됩니다.

Manager 프로필과 Full 클라이언트의 C# Scripts IDE 옵션에 있는 확인란 세 개는 선택한 캐릭터의 AutoLoad 시작을 제어합니다. 스크립트 패널과 편집기의 Run 버튼에서 일반 실행할 때는 각 실행의 설정을 사용합니다.

- **AutoLoad 프로시저를 한 번에 하나만 실행.** 캐릭터의 AutoLoad 프로시저가 준비 중이거나 실행 중, 일시 정지 또는 중지 처리 중이면 새 AutoLoad 시작을 건너뜁니다.
- **파일마다 이름 있는 AutoLoad 프로시저 하나만 실행.** 이름 있는 프로시저가 준비 중이거나 실행 중, 일시 정지 또는 중지 처리 중이면 같은 파일의 다른 이름 있는 AutoLoad 시작을 건너뜁니다. 첫 확인란이 꺼져 있으면 서로 다른 파일의 프로시저를 동시에 실행할 수 있습니다.
- **같은 프로시저의 반복 실행 건너뛰기.** 기본적으로 켜져 있습니다. 같은 파일과 프로시저를 준비하는 동안 반복 요청을 건너뜁니다. 이미 실행 중이거나 일시 정지 또는 중지 처리 중인 프로시저의 중복 시작은 확인란 상태와 관계없이 건너뜁니다.

첫 두 확인란이 모두 꺼져 있으면 같은 파일의 다른 이름 있는 프로시저를 동시에 실행할 수 있습니다. 건너뛴 요청은 즉시 폐기됩니다. 프로시저나 파일이 비면 키 또는 버튼을 다시 누르세요. 프로시저를 명시적으로 중지하려면 Stop 또는 [`UO.Terminate`](KO-UO-Commands-25#entry-api-uo-terminate)를 사용하세요.

## 예시 AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

스크립트는 마지막 문 다음에 끝납니다. 백그라운드 실행을 저장하려면 대기 및 종료 조건이 포함된 루프를 작성하세요. 프로필을 중지하고 중지하면 실행이 취소됩니다.

## 저장 및 다시 로드

저장해도 실행 중인 스크립트가 다시 시작되지는 않습니다. 다음에 Manager에서 파일을 시작하거나 선택한 AutoLoad 명령을 호출하면 디스크에 저장한 코드를 읽습니다. 편집기의 Run은 현재 문서 내용을 사용합니다.

Reload는 선택한 AutoLoad의 이전 실행만 중지하고 정리가 끝날 때까지 기다립니다. 게임 창과 Manager는 계속 응답합니다. 처리 중 다시 누르면 작업이 진행 중임을 알립니다. 다른 파일과 프로필은 계속 실행됩니다.

이전 코드가 15초 안에 끝나지 않으면 무한 Loading 대신 오류를 표시합니다. 비동기 대기에 Cancellation을 전달하고 정리가 끝난 뒤 Reload를 다시 시도하세요. 새 실행은 이전 실행과 겹치지 않습니다. 컴파일 오류에는 진단이 포함됩니다. 수정하고 저장한 뒤 Reload를 다시 시도할 수 있습니다.

```csharp
await Task.Delay(100, Cancellation);
```
