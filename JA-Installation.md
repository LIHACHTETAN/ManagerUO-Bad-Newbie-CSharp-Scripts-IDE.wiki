[Українська](Installation) · [Русский](RU-Installation) · [English](EN-Installation) · [Deutsch](DE-Installation) · [Français](FR-Installation) · [Italiano](IT-Installation) · [Español](ES-Installation) · [繁體中文](ZH-TW-Installation) · [日本語](JA-Installation) · [한국어](KO-Installation)

# インストール

ターゲット プラットフォーム - Windows x64。パッケージ全体を別の書き込み可能なディレクトリに解凍します。 Ultima Online ゲームデータは別途提供されます。

|カタログ |目的地 |
| --- | --- |
| `Manager` |プロファイルおよびセッションマネージャー |
| `Full_Client` | C# Scripts IDE を備えたフルクライアント |
| `Client` | Bad Newbie のゲームクライアント |
| `Project_Manager` |マネージャーのソースと SessionHost |
| `Project_Full` |完全版のソース |
| `Project_Client` |通常版の出典 |

ポータブル版は、インストール済みの .NET 10 Desktop Runtime x64 を使います。Manager には Microsoft Edge WebView2 Runtime が必要で、C# IDE は Node.js も使用します。フル版セットアップには、これらのコンポーネントと Visual C++ Redistributable x64 の個別インストーラーが含まれます。

マネージャーの起動: `Manager/ClassicUO.Manager.exe`。自律起動: `Full_Client/ClassicUO.exe` または `Client/ClassicUO.exe`。
