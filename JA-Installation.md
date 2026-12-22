[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# インストール

[ManagerUO V70.0.2 Rev 14](JA-Rev14-Guide)

ターゲット プラットフォーム - Windows x64。パッケージ全体を別の書き込み可能なディレクトリに解凍します。 Ultima Online ゲームデータは別途提供されます。

|カタログ |目的地 |
| --- | --- |
| `ManagerUO` | Manager、Full Client、C# Scripts IDE を収めたインストール版またはポータブル版のフォルダー |
| `Project_Manager` |マネージャーのソースと SessionHost |
| `Project_Full` |完全版のソース |

ポータブル版は、インストール済みの .NET 10 Desktop Runtime x64 を使います。Manager には Microsoft Edge WebView2 Runtime が必要で、C# IDE は Node.js も使用します。フル版セットアップには、これらのコンポーネントと Visual C++ Redistributable x64 の個別インストーラーが含まれます。

`ManagerUO` フォルダーで `ClassicUO.Manager.exe` を起動すると、プロファイルを管理できます。Manager は同梱の Full Client を自動で検出します。単体でプレイするには `ClassicUO.exe` を起動します。

`ClassicUO.SessionHost.exe`、`ClassicUO.SessionTools.exe`、`ClassicUO.CompilerHost.exe` とその共有ライブラリは、2 つの起動ファイルと同じフォルダーにあります。エディターの `Theia` と `API Manual` はサブフォルダーにあります。
