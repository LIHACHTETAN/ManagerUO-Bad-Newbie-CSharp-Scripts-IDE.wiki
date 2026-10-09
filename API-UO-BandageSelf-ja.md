# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターを wait-target として配置し、バックパックから選択したタイプ `0x0E21` の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。

## 正確な構文

```text
UO.BandageSelf() -> Unit
```

## パラメーター

引数はありません。

## 戻り値

`Unit`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

## 動作

- Runtime はターゲットを `Self` に設定し、バックパックから hue と最もよく一致するタイプ `0x0E21` のアイテムを検索し、それを使用します。包帯が見つからない場合、検索によってシステム ログに報告されます。検索結果は呼び出し元のスクリプトに返されません。治療の可能性と結果はキャラクターのサーバー状態に依存します。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. BandageSelf

キャラクターを wait-target として配置し、バックパックから選択したタイプ `0x0E21` の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。 Runtime はターゲットを `Self` に設定し、バックパックから hue と最もよく一致するタイプ `0x0E21` のアイテムを検索し、それを使用します。包帯が見つからない場合、検索によってシステム ログに報告されます。検索結果は呼び出し元のスクリプトに返されません。治療の可能性と結果はキャラクターのサーバー状態に依存します。

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `BandageSelf`.

外部コマンド結果: `Unit`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。


## 使用例

### バックパックに入っている包帯を自分自身に一度使用してください。

```vb
# バックパックに入っている包帯を自分自身に一度使用してください。
#
# キャラクターを wait-target として配置し、バックパックから選択したタイプ `0x0E21`
# の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。
#
# `Unit`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

SUB Main()
    # バックパックに入っている包帯を自分自身に一度使用してください。

    # バックパックに入っている包帯を自分自身に一度使用してください。
    UO.BandageSelf()
END SUB
```

**パラメーターと実行の説明:**

- バックパックに入っている包帯を自分自身に一度使用してください。

### まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。

```vb
# まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。
#
# キャラクターを wait-target として配置し、バックパックから選択したタイプ `0x0E21`
# の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。
#
# `Unit`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

SUB Main()
    # まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。

    # まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**パラメーターと実行の説明:**

- まず接続を確認してから、アクションをディスパッチします。呼び出しは治療の終了を待ちません。

### この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。

```vb
# この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。
#
# キャラクターを wait-target として配置し、バックパックから選択したタイプ `0x0E21`
# の包帯を使用します。操作はクライアントによって送信され、サーバーによって非同期に実行されます。
#
# `Unit`。このメソッドは治療ステータスを返さず、包帯の巻き付けが完了するのを待ちません。

SUB ApplyBandage()
    # この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。
    UO.BandageSelf()
END SUB

SUB Main()
    # この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。

    ApplyBandage()
END SUB
```

**パラメーターと実行の説明:**

- この手順では包帯の使用のみが報告されており、治療の成功については報告されていません。

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
