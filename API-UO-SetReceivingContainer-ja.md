# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

将来の Grab の受信コンテナを指定します。

## 正確な構文

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## パラメーター

- `id` — オプションの serial/エイリアス。 "my"/"backpack" - 現在のバックパック。正の ID は、存在を確認せずに保存されます。 0/negative/引数なしは設定をクリアします。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer は State.ReceivingContainer を割り当てます。この呼び出しではアイテムは転送されません。
- クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。
- 通常のクライアント host では、この状態データは manager.GetPersistentState から取得し、同じ世界・プロファイルのスクリプト、チャット、マクロで共有します。単一スクリプト専用ではありません。別プロセスや明示的に独立した InjectionRuntimeState は別状態です。プロファイルの読み込み・消去で置き換わり、保存した serial は現在の世界で確認が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. SetReceivingContainer

将来の Grab の受信コンテナを指定します。

特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer は State.ReceivingContainer を割り当てます。この呼び出しではアイテムは転送されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetReceivingContainer`.

#### 2. SetReceivingContainer

特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer は State.ReceivingContainer を割り当てます。この呼び出しではアイテムは転送されません。

クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UnsetReceivingContainer`.

クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 将来の Grab の受信コンテナを指定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 将来の Grab の受信コンテナを指定します。

    # 将来の Grab の受信コンテナを指定します。
    UO.SetReceivingContainer("backpack")
End Sub
```

**パラメーターと実行の説明:**

- 将来の Grab の受信コンテナを指定します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 将来の Grab の受信コンテナを指定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer
    # State.ReceivingContainerを割り当てます。この呼び出しではアイテムは転送されません。

    # 特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer は State.ReceivingContainer を割り当てます。この呼び出しではアイテムは転送されません。
    UO.SetReceivingContainer()
End Sub
```

**パラメーターと実行の説明:**

- 特殊な my/backpack を除き、文字列には GetObject を使用できます。 Bridge.SetReceivingContainer は State.ReceivingContainer を割り当てます。この呼び出しではアイテムは転送されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 将来の Grab の受信コンテナを指定します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # クリア後、Grabは明確な目的もなくバックパックを使用します。正の ID 自体はそうではありません
    # コンテナがロードされているか、サーバーにアクセスできることを確認します。

    # クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**パラメーターと実行の説明:**

- クリア後、Grabは明確な目的もなくバックパックを使用します。肯定的な ID は、それ自体では、コンテナーがロードされているか、サーバーにアクセス可能であることを確認しません。

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
