[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# 보호된 C# 스크립트와 비밀번호

[Home](KO-Home) · [C# IDE](KO-CSharp-IDE) · [C# 컴파일과 디컴파일](KO-CSharp-Compile-and-Decompile) · [보호된 C# 스크립트와 비밀번호](KO-CSharp-Protected-Scripts)

`.csx`, `.cs` 또는 `.csproj`를 저장하고 암호화를 선택한 뒤 비밀번호를 확인 입력하여 `.cse`를 저장하세요. 실행 코드와 별도로 암호화된 원본이 포함됩니다. 원본 소스는 따로 보관하세요.

`.cse` 실행에는 비밀번호가 필요 없습니다. AutoLoad나 스크립트 모음에 추가해 실행하세요. IDE는 메타데이터를 표시하며 일시 정지, 계속, 중지와 이름 있는 루틴은 같은 C# runtime을 사용합니다.

원본을 복원하려면 복호화를 선택하고 올바른 비밀번호를 입력하세요. 매번 복호화할 때 입력이 필요합니다. 잘못된 비밀번호는 코드를 표시하거나 출력을 변경하지 않습니다. `.csproj`는 빈 폴더에 프로젝트, 코드, 리소스와 설정을 복원합니다. 암호화 전에 외부 소스를 프로젝트 내부로 옮기거나 참조를 수정하세요.

비밀번호는 암호화와 복호화에만 사용합니다. 정확한 원본은 보호되지만 실행 코드는 디컴파일로 대략 복원할 수 있습니다. 비밀번호는 스크립트, 설정이나 로그에 저장되지 않습니다.
