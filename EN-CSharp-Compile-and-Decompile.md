[Українська](CSharp-Compile-and-Decompile) · [Русский](RU-CSharp-Compile-and-Decompile) · [English](EN-CSharp-Compile-and-Decompile) · [Deutsch](DE-CSharp-Compile-and-Decompile) · [Français](FR-CSharp-Compile-and-Decompile) · [Italiano](IT-CSharp-Compile-and-Decompile) · [Español](ES-CSharp-Compile-and-Decompile) · [繁體中文](ZH-TW-CSharp-Compile-and-Decompile) · [日本語](JA-CSharp-Compile-and-Decompile) · [한국어](KO-CSharp-Compile-and-Decompile)

# C# compilation and decompilation

[Home](EN-Home) · [C# IDE](EN-CSharp-IDE) · [C# compilation and decompilation](EN-CSharp-Compile-and-Decompile) · [Protected C# scripts and passwords](EN-CSharp-Protected-Scripts)

Open `.csx`, `.cs` or an SDK `.csproj`, save changes and choose Compile. Select an output `.dll`. Diagnostics include file, line and column; click an error to open its location. Compilation does not execute game commands.

A companion `.dll.csharp.json` stores execution metadata and dependencies. Keep both files together. Select an executable assembly in AutoLoad and use Run. A library without an entry point is referenced by another script or project.

Decompile reads a managed `.NET` `.dll` or `.exe` and opens C# for viewing and saving. For a native apphost EXE select its corresponding `.dll`. Comments, original formatting and some names cannot be recovered exactly.
