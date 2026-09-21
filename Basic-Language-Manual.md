# BASIC Language

[Home](Home) · [BASIC](Basic-Language-Manual) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Examples](Examples-and-Recipes) · [Languages](Languages)

Справочник поддерживаемого языка этого движка. Это не обещание совместимости со всеми возможностями VB.NET. Игровые команды пишутся с `UO.`, конструкции и встроенные функции BASIC — без этого префикса.

[en](Basic-Language-Manual-en) · [ru](Basic-Language-Manual) · [uk](Basic-Language-Manual-uk) · [fr](Basic-Language-Manual-fr) · [de](Basic-Language-Manual-de) · [it](Basic-Language-Manual-it) · [es](Basic-Language-Manual-es) · [zh-tw](Basic-Language-Manual-zh-tw) · [ja](Basic-Language-Manual-ja) · [ko](Basic-Language-Manual-ko)

<a id="language-overview"></a>
## Language Overview


[ApiNames](API-Basic-ApiNames) · [Types](API-Basic-Types) · [OptionExplicit](API-Basic-OptionExplicit)

<a id="program-structure"></a>
## Program Structure


Темы: `SUB Main()`, `Statements`, `Comments`, `Case Sensitivity`.


[Program](API-Basic-Program)

<a id="variables-constants"></a>
## Variables & Constants


Темы: `DIM`, `VAR`, `CONST`, `Scope`, `Lifetime`.


[Variables](API-Basic-Variables) · [Constants](API-Basic-Constants) · [OptionExplicit](API-Basic-OptionExplicit)

<a id="data-types"></a>
## Data Types


Темы: `INTEGER`, `STRING`, `BOOLEAN`, `DOUBLE`, `Arrays`, `List`, `Dictionary`, `Structure`, `Class`.


[Types](API-Basic-Types) · [Arrays](API-Basic-Arrays) · [List](API-Basic-List) · [Dictionary](API-Basic-Dictionary) · [Structure](API-Basic-Structure) · [Class](API-Basic-Class)

<a id="literals"></a>
## Literals


Темы: `Decimal`, `Hex`, `String`, `TRUE`, `FALSE`.


[Literals](API-Basic-Literals)

<a id="operators"></a>
## Operators


Темы: `Arithmetic`, `Comparison`, `Logic`, `Short Circuit`, `Concatenation`, `Compound Assignment`.


[Arithmetic](API-Basic-Arithmetic) · [Comparison](API-Basic-Comparison) · [Logic](API-Basic-Logic) · [ShortCircuit](API-Basic-ShortCircuit) · [Concatenation](API-Basic-Concatenation) · [CompoundAssignment](API-Basic-CompoundAssignment)

<a id="conditions"></a>
## Conditions


Темы: `IF`, `ELSEIF`, `ELSE`, `SELECT CASE`.


[If](API-Basic-If) · [SelectCase](API-Basic-SelectCase)

<a id="loops"></a>
## Loops


Темы: `FOR`, `FOR EACH`, `WHILE`, `DO / LOOP`, `BREAK`, `CONTINUE`.


[For](API-Basic-For) · [ForEach](API-Basic-ForEach) · [While](API-Basic-While) · [Do](API-Basic-Do) · [Continue](API-Basic-Continue)

<a id="procedures"></a>
## Procedures


Темы: `SUB`, `CALL`, `Parameters`, `BYVAL`, `BYREF`, `OPTIONAL`, `PARAMARRAY`.


[Sub](API-Basic-Sub) · [Safe Call](API-Basic-SafeCall) · [Parameters](API-Basic-Parameters) · [ByVal](API-Basic-ByVal) · [ByRef](API-Basic-ByRef) · [Optional](API-Basic-Optional) · [ParamArray](API-Basic-ParamArray) · [NamedArguments](API-Basic-NamedArguments)

<a id="functions"></a>
## Functions


Темы: `FUNCTION`, `RETURN`, `Return Types`.


[Function](API-Basic-Function) · [Parameters](API-Basic-Parameters) · [ByVal](API-Basic-ByVal) · [ByRef](API-Basic-ByRef) · [Optional](API-Basic-Optional) · [ParamArray](API-Basic-ParamArray)

<a id="arrays-collections"></a>
## Arrays & Collections


Темы: `Arrays`, `REDIM`, `PRESERVE`, `List`, `Dictionary`.


[Arrays](API-Basic-Arrays) · [List](API-Basic-List) · [Dictionary](API-Basic-Dictionary) · [ForEach](API-Basic-ForEach)

<a id="modules-includes"></a>
## Modules & Includes


Темы: `INCLUDE`, `MODULE`, `PUBLIC`, `PRIVATE`.


[Include](API-Basic-Include) · [Module](API-Basic-Module) · [Visibility](API-Basic-Visibility)

<a id="classes"></a>
## Classes


Темы: `CLASS`, `NEW`, `ME`, `PROPERTY`, `Methods`, `Visibility`.


[Class](API-Basic-Class) · [With](API-Basic-With) · [Visibility](API-Basic-Visibility)

<a id="structures-enums"></a>
## Structures & Enums


Темы: `STRUCTURE`, `ENUM`.


[Structure](API-Basic-Structure) · [Enum](API-Basic-Enum)

<a id="error-handling"></a>
## Error Handling


Темы: `TRY`, `CATCH`, `FINALLY`, `THROW`, `ON ERROR`, `RESUME`.


[Try](API-Basic-Try) · [OnError](API-Basic-OnError) · [Goto](API-Basic-Goto)

<a id="events-callbacks"></a>
## Events & Callbacks


Темы: `EVENT`, `AddHandler`, `RemoveHandler`, `RaiseEvent`, `AddressOf`, `UO Game Events`.


[Callbacks](API-Basic-Callbacks) · [Events](API-Basic-Events) · [GameEvents](API-Basic-GameEvents)

<a id="timers"></a>
## Timers


Темы: `CreateTimer`, `Script Timers`.


[Timers](API-Basic-Timers)

<a id="async"></a>
## Async


Темы: `ASYNC`, `AWAIT`, `DELAY`.


[Async](API-Basic-Async)

<a id="wait-timing"></a>
## Wait & Timing


Темы: `UO.Wait`, `wait`, `Delay`, `Wait Until`, `Timeout`.


[WaitUntil](API-Basic-WaitUntil) · [Timers](API-Basic-Timers) · [Async](API-Basic-Async)

<a id="files-data"></a>
## Files & Data


Темы: `File`, `JSON`, `MemoryStream`, `Config`.


[Config](API-Basic-Config) · [Using](API-Basic-Using)

<a id="native-dll"></a>
## Native DLL


Темы: `DECLARE`, `LIB`, `ALIAS`.


[Declare](API-Basic-Declare) · [Windows](API-Basic-Windows)

<a id="built-in-basic-functions"></a>
## Built-in BASIC Functions


Темы: `String`, `Math`, `Conversion`, `Date / Time`, `Collections`.


### String


[ASC](API-ASC) · [Chr](API-Chr) · [contains](API-contains) · [GetWord](API-GetWord) · [GetWordCount](API-GetWordCount) · [InStr](API-InStr) · [InStrRev](API-InStrRev) · [LCase](API-LCase) · [left](API-left) · [len](API-len) · [LTrim](API-LTrim) · [mid](API-mid) · [remain](API-remain) · [Replace](API-Replace) · [right](API-right) · [RTrim](API-RTrim) · [Space](API-Space) · [StrComp](API-StrComp) · [String](API-String) · [Trim](API-Trim) · [UCase](API-UCase)


### Math


[Abs](API-Abs) · [Atn](API-Atn) · [BasicMod](API-BasicMod) · [BasicXor](API-BasicXor) · [Cos](API-Cos) · [Exp](API-Exp) · [Fix](API-Fix) · [Int](API-Int) · [Log](API-Log) · [Rnd](API-Rnd) · [Round](API-Round) · [Sgn](API-Sgn) · [Sin](API-Sin) · [Sqr](API-Sqr) · [Tan](API-Tan) · [RGB](API-RGB)


### Conversion


[CBool](API-CBool) · [CDbl](API-CDbl) · [CInt](API-CInt) · [CLng](API-CLng) · [CSng](API-CSng) · [CStr](API-CStr) · [Hex](API-Hex) · [IsNumeric](API-IsNumeric) · [str](API-Str) · [val](API-val)


### Date / Time


[CreateTimer](API-CreateTimer) · [Delay](API-Delay) · [Now](API-Now) · [sleep](API-sleep) · [Timer](API-Timer) · [wait](API-wait)


### Collections


[ArrayContains](API-ArrayContains) · [Dictionary](API-Dictionary) · [GetArrayLength](API-GetArrayLength) · [List](API-List)


### Files / JSON / Data


[File](API-File) · [JsonBoolean](API-JsonBoolean) · [JsonKind](API-JsonKind) · [JsonLoad](API-JsonLoad) · [JsonNull](API-JsonNull) · [JsonParse](API-JsonParse) · [JsonSave](API-JsonSave) · [JsonStringify](API-JsonStringify) · [MemoryStream](API-MemoryStream)


### Messages


[message](API-message) · [messagebox](API-messagebox)
