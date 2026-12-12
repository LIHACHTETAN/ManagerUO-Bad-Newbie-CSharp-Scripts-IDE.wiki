[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# 건축 전체 가이드 C#

버전 열은 참조의 대상 버전 또는 미리 보기 상태를 표시합니다. 각 구문이 처음 도입된 버전은 버전 기록에서 확인하세요. [C# 버전 기록](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [C# 14 기능](KO-CSharp-14-Examples)

자체 포함된 예에서는 일반적인 C# 14: 기본 또는 최상위 코드, 다중 파일 `.csproj` 및 특별히 표시된 `.csx`가 있는 개별 `.cs` 프로그램을 설명합니다. 각 프로그램은 별도로 시작됩니다. `Console.WriteLine` 콘솔에 씁니다. 게임 로그의 경우 ICSharpScript의 `context.UO.Print(...)` 또는 .csx의 `UO.Print(...)`를 사용하세요.

[실용 가이드](KO-CSharp-Language-Manual) · [프로그램 구조](KO-CSharp-Structure) · [그룹 UO](KO-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

결과:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 키워드 및 컨텍스트

| 건설 | 설명 및 전체 예 | 상태 |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](KO-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](KO-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](KO-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](KO-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](KO-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](KO-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](KO-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](KO-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](KO-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](KO-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](KO-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](KO-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](KO-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](KO-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](KO-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](KO-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](KO-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](KO-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](KO-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](KO-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](KO-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](KO-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](KO-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](KO-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](KO-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](KO-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](KO-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](KO-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](KO-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](KO-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](KO-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](KO-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](KO-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](KO-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](KO-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](KO-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](KO-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](KO-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](KO-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](KO-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](KO-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](KO-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](KO-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](KO-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](KO-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](KO-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](KO-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](KO-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](KO-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](KO-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](KO-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](KO-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](KO-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](KO-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](KO-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](KO-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](KO-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](KO-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](KO-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](KO-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](KO-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](KO-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](KO-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](KO-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](KO-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](KO-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](KO-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](KO-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](KO-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](KO-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](KO-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](KO-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](KO-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](KO-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](KO-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](KO-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](KO-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](KO-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](KO-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](KO-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](KO-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](KO-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](KO-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](KO-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](KO-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](KO-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](KO-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](KO-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](KO-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](KO-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](KO-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](KO-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](KO-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](KO-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](KO-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](KO-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](KO-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](KO-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](KO-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](KO-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](KO-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — 함수 포인터 호출 규칙](KO-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](KO-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](KO-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](KO-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](KO-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](KO-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](KO-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](KO-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](KO-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial`은 부분형](KO-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial`은 부분 용어입니다.](KO-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](KO-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](KO-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](KO-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](KO-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](KO-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](KO-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](KO-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — 함수 포인터 호출 규칙](KO-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged`는 유형 매개변수 제약조건입니다.](KO-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](KO-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](KO-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — 필터 조건](KO-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where`는 유형 매개변수 제약조건입니다.](KO-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](KO-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](KO-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](KO-CSharp-Keyword-yield) | C# 14 |

## 연산자 및 표현식

- [산술](KO-CSharp-Operator-Arithmetic)
- [증감](KO-CSharp-Operator-Increment)
- [비교](KO-CSharp-Operator-Comparison)
- [평등](KO-CSharp-Operator-Equality)
- [논리연산](KO-CSharp-Operator-Logical)
- [비트 및 시프트](KO-CSharp-Operator-Bitwise)
- [과제](KO-CSharp-Operator-Assignment)
- [null의 값](KO-CSharp-Operator-Null-Coalescing)
- [조건식](KO-CSharp-Operator-Conditional)
- [회원, 호출 및 색인](KO-CSharp-Operator-Member-Access)
- [null 허용 경고 억제](KO-CSharp-Operator-Null-Forgiving)
- [끝 지수 및 범위](KO-CSharp-Operator-Index-Range)
- [수집 및 확산](KO-CSharp-Operator-Collection-Expression)
- [람다식과 신체식](KO-CSharp-Operator-Lambda)
- [명시적 변환](KO-CSharp-Operator-Cast)
- [닉네임 한정자](KO-CSharp-Operator-Alias-Qualifier)
- [포인터를 사용한 작업](KO-CSharp-Operator-Pointer)
- [문자열 형식](KO-CSharp-Operator-Interpolation)
- [null을 통한 할당-조건부](KO-CSharp-Operator-Null-Conditional-Assignment)

## 지시어

- [조건부 컴파일](KO-CSharp-Directive-Conditional)
- [컴파일 기호](KO-CSharp-Directive-Define)
- [널링 가능 컨텍스트](KO-CSharp-Directive-Nullable)
- [코드 축소](KO-CSharp-Directive-Region)
- [컴파일러 메시지](KO-CSharp-Directive-Warning)
- [명시적 컴파일 오류](KO-CSharp-Directive-Error)
- [진단관리](KO-CSharp-Directive-Pragma)
- [원래 위치 표시](KO-CSharp-Directive-Line)
- [.csx 소스 연결 중](KO-CSharp-Directive-Load)
- [어셈블리를 .csx에 연결](KO-CSharp-Directive-Reference)

C# 구문과 .NET 라이브러리는 서로 다른 수준입니다. 추가 라이브러리의 경우 종속성은 .csproj에 선언됩니다. 현재 공식 카탈로그의 완성도를 위해 미리보기 페이지가 포함되어 있으며 향후 플랫폼에 대한 요구 사항을 명확하게 나타냅니다.

공식 카탈로그: [키워드 Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) 및 [연산자 Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
