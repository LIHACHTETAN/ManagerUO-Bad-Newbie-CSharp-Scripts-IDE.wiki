[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-script engine

The source code compiles Roslyn. The compiled script executes the usual .NET 10/CoreCLR.

<!-- CSharp-CACHE-START -->
A static field belongs to its type and is shared by its instances within one execution. Each run of `.csx`, `.cs` or `.csproj` isolates user-defined types and their static fields; caching compiled code does not preserve those fields across runs. Static data in shared .NET and host libraries remains shared: keep character-specific data out of it.
<!-- CSharp-CACHE-END -->

Cancellation checkpoints are added to controlled statements and loops. They do not roll back actions that already occurred. `finally` blocks retain resource cleanup. Third-party blocking calls need their own cancellation support. Use `WaitAsync` for script waits and pass `Cancellation` to asynchronous operations that accept a token.

Dynamically compiled scripts have the capabilities of regular .NET code. File and game API permissions are determined by the local process and the selected session.

The cancellation request is cooperative. `Task.Delay` without `Cancellation` transfer, waiting for third-party task and library call without cancel support can continue after pressing `Stop`. Once a cancellation request is made, further gaming activities of that execution are prohibited; this does not force any .NET code to terminate immediately.
<!-- EXECUTION-OWNERSHIP -->

## Execution state and gameplay settings

The setting belongs to this script execution. A new run copies the independent engine/chat defaults once, not the graphical Profile. A script setter changes neither the GUI nor other runs already executing. Named objects, types, equipment sets, Ignore lists and globals deliberately retain their documented shared scope.

A standalone chat command changes the lasting engine context: later commands read that value and new runs copy it. Existing runs keep their own values. Chat automation has its own controller and keeps operating after the command returns; GUI automation uses separate settings.

The graphical C# IDE checkbox controls the editor, not engine execution. Explicit session-module permission in Manager is a separate control.

[Execution state and gameplay settings](EN-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Automatic worker stack growth

On Windows x64, a dedicated script worker starts with a 32 MiB stack reservation. Memory is committed as pages are used. If a checkpoint detects low stack space, the engine can restart the still-current run with 64 MiB and then 128 MiB. The script starts from the beginning, so external actions already performed can occur again.

`Stop`, a disconnect or a session change cancels a pending restart. If the run reaches the 128 MiB limit, check for deep recursion and large stack allocations. The guard applies at checked execution points on the dedicated worker before overflow.
