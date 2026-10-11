[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# トラブルシューティング

## ファイルは実行されません

`.csx` として保存し、検証を実行して Roslyn 診断を修正します。コードは上から下に実行されます。クラス`Program`は必要ありません。

## ヒントはありません

接続されたフルセッションのC# Scripts IDEを使用します。ファイルがC# スクリプトとして認識されていることを確認します。ヒントはセッション ブリッジを介して Roslyn から取得されます。

## 操作が完了するまで待つのをやめる

`WaitAsync` を使用し、`Cancellation` を非同期操作に渡します。キャンセルをサポートするには、サードパーティの任意のブロック呼び出しは必要ありません。

## マネージャーとスタンドアロンクライアントは異なります

選択したプロファイル、セッション、およびインストール ディレクトリを確認します。異なるアセンブリの実行可能ファイルを混合しないでください。 [構成](JA-Installation)
