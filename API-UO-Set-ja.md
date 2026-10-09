# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

3 つの legacy 設定のいずれかを変更します。

## 正確な構文

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## パラメーター

- `name` — 大文字と小文字を区別しない文字列: "finddistance"、"grabdelay"、または "equipfordress"。不明な名前は黙って無視されます。
- `value` — Integer または decimal/0x-テキスト。文字列形式の場合は TryStr2Int;無効なテキストはエラーではなく、0 になります。
- `valueStr` — Integer または decimal/0x-テキスト。文字列形式の場合は TryStr2Int;無効なテキストはエラーではなく、0 になります。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- finddistance は bridge.SetFindDistance を呼び出し、grabdelay は bridge.SetGrabDelay を呼び出し、equipfordress は state.UseEquipForDress を割り当てます。これらは 3 つの個別の設定です。普遍的な setter の任意のプロパティはありません。
- 文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. Set

3 つの legacy 設定のいずれかを変更します。

finddistance は bridge.SetFindDistance を呼び出し、grabdelay は bridge.SetGrabDelay を呼び出し、equipfordress は state.UseEquipForDress を割り当てます。これらは 3 つの個別の設定です。普遍的な setter の任意のプロパティはありません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `Set`.

#### 2. SetFindDistance

finddistance は bridge.SetFindDistance を呼び出し、grabdelay は bridge.SetGrabDelay を呼び出し、equipfordress は state.UseEquipForDress を割り当てます。これらは 3 つの個別の設定です。普遍的な setter の任意のプロパティはありません。

文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetFindDistance`.

#### 3. SetGrabDelay

文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetGrabDelay`.

文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 3 つの legacy 設定のいずれかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 3 つの legacy 設定のいずれかを変更します。

    # 3 つの legacy 設定のいずれかを変更します。
    UO.Set("finddistance", 10)
End Sub
```

**パラメーターと実行の説明:**

- 3 つの legacy 設定のいずれかを変更します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 3 つの legacy 設定のいずれかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # finddistance は bridge.SetFindDistance、grabdelay - bridge.SetGrabDelay、equipfordress を呼び出します
    # state.UseEquipForDressを割り当てます。これらは 3 つの個別の設定です。ユニバーサル setter
    # 任意のプロパティはありません。

    # finddistance は bridge.SetFindDistance を呼び出し、grabdelay は bridge.SetGrabDelay を呼び出し、equipfordress は state.UseEquipForDress を割り当てます。これらは 3 つの個別の設定です。普遍的な setter の任意のプロパティはありません。
    UO.Set("grabdelay", "250")
End Sub
```

**パラメーターと実行の説明:**

- finddistance は bridge.SetFindDistance を呼び出し、grabdelay は bridge.SetGrabDelay を呼び出し、equipfordress は state.UseEquipForDress を割り当てます。これらは 3 つの個別の設定です。普遍的な setter の任意のプロパティはありません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 3 つの legacy 設定のいずれかを変更します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスが発生する可能性があります
    # 認識された設定に 0 を書き込みます。 Set 自身は物を探したり、服を着替えたりしません。

    # 文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**パラメーターと実行の説明:**

- 文字列値は、最初に TryStr2Int から fallback=0 に変換されます。したがって、タイプミスにより、認識された設定に 0 が書き込まれる可能性があります。 Set 自身は物を探したり、服を着替えたりしません。

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
