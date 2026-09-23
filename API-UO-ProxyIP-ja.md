# UO.ProxyIP

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Proxy](UO-Topic-proxy)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

接続前に経路を確認するため、現在のプロファイルのプロキシホストを読みます。

## 正確な構文

```text
UO.ProxyIP() -> Any
```

## パラメーター

引数はありません。

## 戻り値

String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

## 動作

- 引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

### 内部関数：呼び出しから結果まで

引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

#### 1. ExecuteLegacyManualAlias

接続前に経路を確認するため、現在のプロファイルのプロキシホストを読みます。

String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

プロジェクトのソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 関数 `ExecuteLegacyManualAlias`.

#### 2. ProxyAddress

引数なし。オフラインでもこのセッションの設定を読みます。プロキシの有効化、無効化、通信、再接続、認証情報の公開はしません。管理プロキシのない単独 Full は直接接続値を返します。変更適用にはプロファイル編集とセッション再起動が必要です。ログインとゲーム通信は同じ設定を使います。

String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

プロジェクトのソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 関数 `ProxyAddress`.




## 使用例

### UO.ProxyIP — 1

```vb
# UO.ProxyIP — 1
#
# 接続前に経路を確認するため、現在のプロファイルのプロキシホストを読みます。
#
# String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

SUB Main()
    # Main は現在の設定を返します。proxy.example.invalid:1080 なら "proxy.example.invalid"、1080、UseProxy = 1。直接なら
    # ""、0、0。例のドメインは仮の値で、実際のプロキシではありません。

    RETURN UO.ProxyIP()
END SUB
```

**パラメーターと実行の説明:**

- Main は現在の設定を返します。proxy.example.invalid:1080 なら "proxy.example.invalid"、1080、UseProxy = 1。直接なら ""、0、0。例のドメインは仮の値で、実際のプロキシではありません。

### UO.ProxyIP — 2

```vb
# UO.ProxyIP — 2
#
# 接続前に経路を確認するため、現在のプロファイルのプロキシホストを読みます。
#
# String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

SUB Main()
    # リストは完全一致で許可する名前 2 個です。UseProxy が真のときだけループで確認し、一致なら 1、それ以外は 0。名前を置き換えてください。遠隔プロキシの身元確認ではありません。

    DIM allowed[1]
    allowed[0] = "proxy.example.invalid"
    allowed[1] = "127.0.0.1"
    IF UO.UseProxy() THEN
        VAR index = 0
        WHILE index < GetArrayLength(allowed)
            IF UO.ProxyIP() = allowed[index] THEN
                RETURN 1
            END IF
            index = index + 1
        WEND
    END IF
    RETURN 0
END SUB
```

**パラメーターと実行の説明:**

- リストは完全一致で許可する名前 2 個です。UseProxy が真のときだけループで確認し、一致なら 1、それ以外は 0。名前を置き換えてください。遠隔プロキシの身元確認ではありません。

### UO.ProxyIP — 3

```vb
# UO.ProxyIP — 3
#
# 接続前に経路を確認するため、現在のプロファイルのプロキシホストを読みます。
#
# String：設定されたプロキシ IP または DNS ホスト名。直接接続は空文字列です。DNS を解決せず、ゲームサーバーのアドレスも返しません。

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

[Русский](API-UO-ProxyIP) · [English](API-UO-ProxyIP-en) · [Українська](API-UO-ProxyIP-uk) · [Français](API-UO-ProxyIP-fr) · [Deutsch](API-UO-ProxyIP-de) · [Italiano](API-UO-ProxyIP-it) · [Español](API-UO-ProxyIP-es) · [繁體中文](API-UO-ProxyIP-zh-tw) · [日本語](API-UO-ProxyIP-ja) · [한국어](API-UO-ProxyIP-ko)
