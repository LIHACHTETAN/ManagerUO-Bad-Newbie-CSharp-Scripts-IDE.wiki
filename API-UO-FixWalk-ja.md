# UO.FixWalk

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

従来のネイティブ クライアント パッチ FixWalk が不要になったという通知を出力します (ClassicUO)。

## 正確な構文

```text
UO.FixWalk() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

Unit - 戻り値はありません。

## 動作

- ExecuteLegacyManualAlias ブランチは SystemMessage のみを呼び出します。動き、音声、コンテナ、ネットワーク プロトコルは修正されません。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. ExecuteLegacyManualAlias

従来のネイティブ クライアント パッチ FixWalk が不要になったという通知を出力します (ClassicUO)。 ExecuteLegacyManualAlias ブランチは SystemMessage のみを呼び出します。動き、音声、コンテナ、ネットワーク プロトコルは修正されません。

```csharp
case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### 互換性に関する通知

```vb
# 互換性に関する通知
#
# 従来のネイティブ クライアント パッチ FixWalk が不要になったという通知を出力します (ClassicUO)。
#
# Unit - 戻り値はありません。

SUB Main()
    # このメッセージは、古いパッチが必要ないことを説明しています。

    # このメッセージは、古いパッチが必要ないことを説明しています。
    UO.FixWalk()
END SUB
```

**パラメーターと実行の説明:**

- このメッセージは、古いパッチが必要ないことを説明しています。

### 電話での手続き

```vb
# 電話での手続き
#
# 従来のネイティブ クライアント パッチ FixWalk が不要になったという通知を出力します (ClassicUO)。
#
# Unit - 戻り値はありません。

SUB CompatibilityNotice()
    # 互換性のある呼び出しではメッセージのみが出力されます。
    UO.FixWalk()
END SUB

SUB Main()
    # 互換性手順によってゲームの世界が変わるわけではありません。

    CompatibilityNotice()
END SUB
```

**パラメーターと実行の説明:**

- 互換性手順によってゲームの世界が変わるわけではありません。

### スクリプトの続き

```vb
# スクリプトの続き
#
# 従来のネイティブ クライアント パッチ FixWalk が不要になったという通知を出力します (ClassicUO)。
#
# Unit - 戻り値はありません。

SUB Main()
    # 診断メッセージの後、実行は続行されます。

    # 診断メッセージの後、実行は続行されます。
    UO.FixWalk()
    UO.Print('continued')
END SUB
```

**パラメーターと実行の説明:**

- 診断メッセージの後、実行は続行されます。

---

[ru](API-UO-FixWalk) · [en](API-UO-FixWalk-en) · [uk](API-UO-FixWalk-uk) · [de](API-UO-FixWalk-de) · [fr](API-UO-FixWalk-fr) · [it](API-UO-FixWalk-it) · [es](API-UO-FixWalk-es) · [zh-tw](API-UO-FixWalk-zh-tw) · [ja](API-UO-FixWalk-ja) · [ko](API-UO-FixWalk-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
