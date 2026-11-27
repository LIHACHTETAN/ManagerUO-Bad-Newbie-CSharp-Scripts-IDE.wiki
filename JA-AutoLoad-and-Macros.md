[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoadとマネージャー

作業スクリプトの拡張子は `.csx` です。

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

スタンドアロンのフルクライアントでは、選択したAutoLoadがキャラクタープロファイルに保存されます。マネージャーでは、スクリプトのリストが特定のプロファイルに保存されます。ファイルをエディターに追加しても、それ自体は次の実行セットに書き込まれません。

スクリプトは、プロファイルが属するセッションで実行されます。ゲームビューを閉じるか、IDE で、異なるキャラクターの状態が混同されないように注意してください。

<a name="autoload-launch-rules"></a>
## AutoLoad の起動ルール

Manager のプロファイルと Full クライアントの C# Scripts IDE オプションにある 3 つのチェックボックスは、選択中のキャラクターの AutoLoad 起動を制御します。スクリプトパネルやエディターの Run ボタンからの通常起動には、それぞれの実行設定が適用されます。

- **AutoLoad プロシージャを一度に 1 つだけ実行。** キャラクターの AutoLoad プロシージャが準備中、実行中、一時停止中、停止処理中の場合、新しい AutoLoad 起動はスキップされます。
- **ファイルごとに名前付き AutoLoad プロシージャを 1 つだけ実行。** 名前付きプロシージャが準備中、実行中、一時停止中、停止処理中の場合、同じファイルの別の名前付き AutoLoad 起動はスキップされます。最初のチェックボックスがオフなら、別々のファイルのプロシージャを同時に実行できます。
- **同じプロシージャの再起動をスキップ。** 既定でオンです。同じファイルとプロシージャの準備中に繰り返された要求はスキップされます。実行中、一時停止中、停止処理中のプロシージャの重複起動は、チェックボックスの状態にかかわらずスキップされます。

最初の 2 つのチェックボックスがオフなら、同じファイル内の別々の名前付きプロシージャを同時に実行できます。スキップされた要求は直ちに破棄されます。プロシージャまたはファイルが空いてからキーやボタンを押し直してください。明示的に停止するには Stop または [`UO.Terminate`](JA-UO-Topic-scripts-runtime#uoterminate) を使用します。

## 例 AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

スクリプトは最後のステートメントの後に終了します。バックグラウンド実行を保存するには、待機条件と終了条件を含むループを作成します。プロファイルを停止し、Stop を実行すると、その実行がキャンセルされます。

## 保存と再読み込み

保存しても実行中のスクリプトは再起動しません。Manager から次にファイルを起動するときや、選択した AutoLoad のコマンドを呼ぶときは、ディスクに保存したコードを読み込みます。エディターの Run は現在の文書内容を使用します。

Reload は選択した AutoLoad の以前の実行だけを停止し、後処理の完了を待ちます。ゲーム画面と Manager は応答を続けます。処理中の再クリックは操作中であることを表示します。他のファイルやプロファイルは実行を続けます。

以前のコードが 15 秒で終了しない場合、Loading の代わりにエラーを表示します。非同期の待機には Cancellation を渡し、後処理の完了後に Reload を再試行してください。新旧の実行は重なりません。コンパイルエラーには診断が表示されます。修正して保存後、Reload を再試行できます。

```csharp
await Task.Delay(100, Cancellation);
```

[ゲームセッションと再接続](JA-Sessions-and-Reconnect)
