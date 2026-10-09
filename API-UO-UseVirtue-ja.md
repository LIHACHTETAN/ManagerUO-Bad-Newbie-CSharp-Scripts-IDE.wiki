# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

美徳の適用を要求します。

## 正確な構文

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## パラメーター

- `VirtueName` — 名前 honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality は大文字と小文字が区別されず、外側のスペースが削除されるか、decimal テキストの ID 1..8 になります。

## 戻り値

Integer Boolean: 1 - 有効な ID 1..8 が Send_InvokeVirtueRequest 経由で送信されました。 0 - 不明な名前/無効な ID。これはサーバーへの影響を確認するものではありません。

## 動作

- 名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、 Justice=7、Spirituality=8。 Numeric parsing この関数は 0x 変換ではなく、int.TryParse を使用します。
- チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

美徳の適用を要求します。

名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、 Justice=7、Spirituality=8。 Numeric parsing この関数は 0x 変換ではなく、int.TryParse を使用します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、 Justice=7、Spirituality=8。 Numeric parsing この関数は 0x 変換ではなく、int.TryParse を使用します。

Integer Boolean: 1 - 有効な ID 1..8 が Send_InvokeVirtueRequest 経由で送信されました。 0 - 不明な名前/無効な ID。これはサーバーへの影響を確認するものではありません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseVirtue`.

チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 美徳の適用を要求します。
#
# Integer Boolean: 1 - 有効な ID 1..8 が Send_InvokeVirtueRequest 経由で送信されました。 0 —
# 不明な名前/無効な ID。これはサーバーへの影響を確認するものではありません。

Sub Main()
    # 美徳の適用を要求します。

    # 美徳の適用を要求します。
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**パラメーターと実行の説明:**

- 美徳の適用を要求します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 美徳の適用を要求します。
#
# Integer Boolean: 1 - 有効な ID 1..8 が Send_InvokeVirtueRequest 経由で送信されました。 0 —
# 不明な名前/無効な ID。これはサーバーへの影響を確認するものではありません。

Sub Main()
    # 名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、
    # Justice=7、Spirituality=8。 Numeric parsing この関数は int.TryParse を使用します。
    # 0x変換。

    # 名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、 Justice=7、Spirituality=8。 Numeric parsing この関数は 0x 変換ではなく、int.TryParse を使用します。
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**パラメーターと実行の説明:**

- 名前は ID に対応します: Honor=1、Sacrifice=2、Valor=3、Compassion=4、Honesty=5、Humility=6、 Justice=7、Spirituality=8。 Numeric parsing この関数は 0x 変換ではなく、int.TryParse を使用します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 美徳の適用を要求します。
#
# Integer Boolean: 1 - 有効な ID 1..8 が Send_InvokeVirtueRequest 経由で送信されました。 0 —
# 不明な名前/無効な ID。これはサーバーへの影響を確認するものではありません。

Sub Main()
    # チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これは
    # サーバーを定義します。

    # チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**パラメーターと実行の説明:**

- チーム自体はフォローアップの目標を設定したり、美徳ポイントや利用可能性をチェックしたりしません。これはサーバーによって決定されます。

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
