# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

表示される季節をローカルに変更します。

## 正確な構文

```text
UO.SetSeason(season:Any) -> Unit
```

## パラメーター

- `season` — Integer: 0..4; 0 未満/4 より上の値は、最も近い境界に制限されます。この番号はクライアントの enum Season に対応します。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。
- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

表示される季節をローカルに変更します。

Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetSeason`.

サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 表示される季節をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 表示される季節をローカルに変更します。

    # 表示される季節をローカルに変更します。
    UO.SetSeason(0)
End Sub
```

**パラメーターと実行の説明:**

- 表示される季節をローカルに変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 表示される季節をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはディスプレイです
    # これはクライアントの世界に関するものであり、サーバーの季節を変更するためのリクエストではありません。

    # Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。
    UO.SetSeason(4)
End Sub
```

**パラメーターと実行の説明:**

- Bridge.SetSeason は _world.ChangeSeason((Season)clamp(season,0,4), -1) を呼び出します。これはクライアントの世界の表示であり、サーバーの季節を変更する要求ではありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 表示される季節をローカルに変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは地図やサーバーの天気を変更しません
    # またはカレンダーの日付。

    # サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**パラメーターと実行の説明:**

- サーバーのデータにより、後で季節が再び変更される可能性があります。このコマンドは、地図、サーバーの天気、カレンダーの日付を変更しません。

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
