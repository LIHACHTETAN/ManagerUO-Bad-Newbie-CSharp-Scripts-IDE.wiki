[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# 保護された C# スクリプトとパスワード

[Home](JA-Home) · [C# IDE](JA-CSharp-IDE) · [C# のコンパイルと逆コンパイル](JA-CSharp-Compile-and-Decompile) · [保護された C# スクリプトとパスワード](JA-CSharp-Protected-Scripts)

`.csx`、`.cs`、`.csproj` を保存し、暗号化を選択してパスワードを確認入力し、`.cse` を保存します。実行コードと、別に暗号化された元の内容を含みます。元のソースは別に保管してください。

`.cse` の実行にはパスワードが不要です。AutoLoad またはスクリプトセットへ追加して実行します。IDE はメタデータを表示し、一時停止、再開、停止、名前付きルーチンは同じ C# runtime を使用します。

元のソースを復元するには復号を選び、正しいパスワードを入力します。復号のたびに入力が必要です。誤ったパスワードではコードを表示せず出力も変更しません。`.csproj` は空のフォルダーへプロジェクト、コード、リソース、設定を復元します。外部ソースは暗号化前にプロジェクト内へ移すか参照を修正してください。

パスワードは暗号化と復号だけに使います。元の内容は保護されますが、実行コードは近似的に逆コンパイルできます。パスワードをスクリプト、設定、ログへ保存しません。
