[Українська](CSharp-Compile-and-Decompile) · [Русский](RU-CSharp-Compile-and-Decompile) · [English](EN-CSharp-Compile-and-Decompile) · [Deutsch](DE-CSharp-Compile-and-Decompile) · [Français](FR-CSharp-Compile-and-Decompile) · [Italiano](IT-CSharp-Compile-and-Decompile) · [Español](ES-CSharp-Compile-and-Decompile) · [繁體中文](ZH-TW-CSharp-Compile-and-Decompile) · [日本語](JA-CSharp-Compile-and-Decompile) · [한국어](KO-CSharp-Compile-and-Decompile)

# C# のコンパイルと逆コンパイル

[Home](JA-Home) · [C# IDE](JA-CSharp-IDE) · [C# のコンパイルと逆コンパイル](JA-CSharp-Compile-and-Decompile) · [保護された C# スクリプトとパスワード](JA-CSharp-Protected-Scripts)

`.csx`、`.cs`、SDK プロジェクト `.csproj` を開いて保存し、コンパイルと出力 `.dll` を選択します。診断にはファイル、行、列が表示され、クリックでコードへ移動できます。コンパイルはゲーム操作を実行しません。

付属の `.dll.csharp.json` に実行情報と依存関係を保存します。移動時は両方のファイルを保持してください。実行可能なアセンブリは AutoLoad から実行し、エントリーポイントのないライブラリは他のスクリプトやプロジェクトから参照します。

逆コンパイルはマネージド `.NET` の `.dll` または `.exe` を読み、閲覧・保存できる C# を開きます。ネイティブ EXE では対応する `.dll` を選択します。コメント、元の書式、一部の名前は正確には復元できません。
