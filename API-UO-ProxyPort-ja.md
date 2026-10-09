# UO.ProxyPort

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ホストとポートの組を確認するため、現在のプロファイルのプロキシポートを読みます。

## 正確な構文

```text
UO.ProxyPort() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

## 動作

- 引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

### 内部関数：呼び出しから結果まで

引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

#### 1. ExecuteLegacyManualAlias

ホストとポートの組を確認するため、現在のプロファイルのプロキシポートを読みます。

Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteLegacyManualAlias`.

#### 2. Invoke

ProxyPort → Invoke. 引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `Invoke`.




## 使用例

### UO.ProxyPort — 1

```vb
# UO.ProxyPort — 1
#
# ホストとポートの組を確認するため、現在のプロファイルのプロキシポートを読みます。
#
# Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

SUB Main()
    # Main は現在の設定を返します。proxy.example.invalid:1080 なら "proxy.example.invalid"、1080、UseProxy = 1。直接なら
    # ""、0、0。例のドメインは仮の値で、実際のプロキシではありません。

    RETURN UO.ProxyPort()
END SUB
```

**パラメーターと実行の説明:**

- Main は現在の設定を返します。proxy.example.invalid:1080 なら "proxy.example.invalid"、1080、UseProxy = 1。直接なら ""、0、0。例のドメインは仮の値で、実際のプロキシではありません。

### UO.ProxyPort — 2

```vb
# UO.ProxyPort — 2
#
# ホストとポートの組を確認するため、現在のプロファイルのプロキシポートを読みます。
#
# Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

SUB Main()
    # RouteLabel はホスト:ポート、または直接接続の "direct" を組み立てます。アカウントやパスワードは読みません。

    RETURN RouteLabel()
END SUB

SUB RouteLabel()
    IF UO.UseProxy() THEN
        RETURN UO.ProxyIP() + ":" + CStr(UO.ProxyPort())
    END IF
    RETURN "direct"
END SUB
```

**パラメーターと実行の説明:**

- RouteLabel はホスト:ポート、または直接接続の "direct" を組み立てます。アカウントやパスワードは読みません。

### UO.ProxyPort — 3

```vb
# UO.ProxyPort — 3
#
# ホストとポートの組を確認するため、現在のプロファイルのプロキシポートを読みます。
#
# Integer：設定されたプロキシポート 1..65535、直接接続は 0。ゲームサーバーのポートではありません。

SUB Main()
    # RequireRoute は address="proxy.example.invalid"、port=1080 を受け、3 設定すべてを確認してから UO.Connect
    # を呼びます。不一致は接続せず 0。一致は接続要求を出して 1 を返しますが、ログイン成功ではありません。仮の値を置き換え、UO.Connected を別途確認します。

    RETURN RequireRoute("proxy.example.invalid",1080)
END SUB

SUB RequireRoute(address,port)
    IF NOT UO.UseProxy() THEN
        RETURN 0
    END IF
    IF UO.ProxyIP() <> address OR UO.ProxyPort() <> port THEN
        RETURN 0
    END IF
    UO.Connect()
    RETURN 1
END SUB
```

**パラメーターと実行の説明:**

- RequireRoute は address="proxy.example.invalid"、port=1080 を受け、3 設定すべてを確認してから UO.Connect を呼びます。不一致は接続せず 0。一致は接続要求を出して 1 を返しますが、ログイン成功ではありません。仮の値を置き換え、UO.Connected を別途確認します。

---

[ru](API-UO-ProxyPort) · [en](API-UO-ProxyPort-en) · [uk](API-UO-ProxyPort-uk) · [de](API-UO-ProxyPort-de) · [fr](API-UO-ProxyPort-fr) · [it](API-UO-ProxyPort-it) · [es](API-UO-ProxyPort-es) · [zh-tw](API-UO-ProxyPort-zh-tw) · [ja](API-UO-ProxyPort-ja) · [ko](API-UO-ProxyPort-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
