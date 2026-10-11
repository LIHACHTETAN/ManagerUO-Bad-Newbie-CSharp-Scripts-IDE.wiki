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

## 例 AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

スクリプトは最後のステートメントの後に終了します。バックグラウンド実行を保存するには、待機条件と終了条件を含むループを作成します。プロファイルを停止し、Stop を実行すると、その実行がキャンセルされます。
