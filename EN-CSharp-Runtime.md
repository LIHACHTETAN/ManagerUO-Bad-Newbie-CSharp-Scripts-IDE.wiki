[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-script engine

The source code compiles Roslyn. The compiled script executes the usual .NET 10/CoreCLR.


The prepared code can be used across multiple sessions, but game objects and arguments are passed separately for each run. The compilation cache does not merge characters.

Undo points are added to controlled statements and loops. `finally` saves resource release. A blocking third-party call that does not support cancellation does not automatically become cancelable. For long waits, use `WaitAsync`, and for native asynchronous operations, pass `Cancellation`.

Dynamically compiled scripts have the capabilities of regular .NET code. File and game API permissions are determined by the local process and the selected session.

The cancellation request is cooperative. `Task.Delay` without `Cancellation` transfer, waiting for third-party task and library call without cancel support can continue after pressing `Stop`. Once a cancellation request is made, further gaming activities of that execution are prohibited; this does not force any .NET code to terminate immediately.
