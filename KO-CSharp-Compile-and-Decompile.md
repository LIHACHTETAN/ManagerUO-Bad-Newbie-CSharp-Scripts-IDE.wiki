[Українська](CSharp-Compile-and-Decompile) · [Русский](RU-CSharp-Compile-and-Decompile) · [English](EN-CSharp-Compile-and-Decompile) · [Deutsch](DE-CSharp-Compile-and-Decompile) · [Français](FR-CSharp-Compile-and-Decompile) · [Italiano](IT-CSharp-Compile-and-Decompile) · [Español](ES-CSharp-Compile-and-Decompile) · [繁體中文](ZH-TW-CSharp-Compile-and-Decompile) · [日本語](JA-CSharp-Compile-and-Decompile) · [한국어](KO-CSharp-Compile-and-Decompile)

# C# 컴파일과 디컴파일

[Home](KO-Home) · [C# IDE](KO-CSharp-IDE) · [C# 컴파일과 디컴파일](KO-CSharp-Compile-and-Decompile) · [보호된 C# 스크립트와 비밀번호](KO-CSharp-Protected-Scripts)

`.csx`, `.cs` 또는 SDK 프로젝트 `.csproj`를 열고 저장한 뒤 컴파일과 출력 `.dll`을 선택하세요. 진단은 파일, 행, 열을 표시하며 클릭하면 코드로 이동합니다. 컴파일은 게임 명령을 실행하지 않습니다.

동반 파일 `.dll.csharp.json`에는 실행 정보와 종속성이 들어 있습니다. 이동할 때 두 파일을 함께 보관하세요. 실행 가능한 어셈블리는 AutoLoad에서 실행하고 진입점이 없는 라이브러리는 다른 스크립트나 프로젝트에서 참조합니다.

디컴파일은 관리되는 `.NET` `.dll` 또는 `.exe`를 읽고 확인 및 저장할 C# 코드를 엽니다. 네이티브 EXE는 해당 `.dll`을 선택하세요. 주석, 원래 서식과 일부 이름은 정확하게 복원되지 않습니다.
