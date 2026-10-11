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

## 예시 AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

스크립트는 마지막 문 다음에 끝납니다. 백그라운드 실행을 저장하려면 대기 및 종료 조건이 포함된 루프를 작성하세요. 프로필을 중지하고 중지하면 실행이 취소됩니다.
