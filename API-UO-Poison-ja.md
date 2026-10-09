# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

必要に応じて、特定のターゲットにスキル Poisoning を使用します。

## 正確な構文

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## パラメーター

- `target` — オプションの serial/ターゲット エイリアス。引数なし - UseSkill("Poisoning") のみ。引数付き - UseSkillAtTarget("Poisoning"、target)。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 登録されているlegacyコマンドはgetter毒耐性、毒ステータスではありません。ブランチはスキルを呼び出し、1/0 を破棄します。
- ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

必要に応じて、特定のターゲットにスキル Poisoning を使用します。

登録されているlegacyコマンドはgetter毒耐性、毒ステータスではありません。ブランチはスキルを呼び出し、1/0 を破棄します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

登録されているlegacyコマンドはgetter毒耐性、毒ステータスではありません。ブランチはスキルを呼び出し、1/0 を破棄します。

ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseSkillAtTarget`.

#### 3. UseSkillCore

ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `UseSkillCore`.

ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 必要に応じて、特定のターゲットにスキル Poisoning を使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 必要に応じて、特定のターゲットにスキル Poisoning を使用します。

    # 必要に応じて、特定のターゲットにスキル Poisoning を使用します。
    UO.Poison()
End Sub
```

**パラメーターと実行の説明:**

- 必要に応じて、特定のターゲットにスキル Poisoning を使用します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 必要に応じて、特定のターゲットにスキル Poisoning を使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 登録されているlegacyコマンドはgetter毒耐性やステータスではありません
    # 中毒 ブランチはスキルを呼び出し、それを破棄します 1/0。

    # 登録されているlegacyコマンドはgetter毒耐性、毒ステータスではありません。ブランチはスキルを呼び出し、1/0 を破棄します。
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**パラメーターと実行の説明:**

- 登録されているlegacyコマンドはgetter毒耐性、毒ステータスではありません。ブランチはスキルを呼び出し、1/0 を破棄します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 必要に応じて、特定のターゲットにスキル Poisoning を使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ゴール UseSkillAtTarget を含むフォームでは、ポジティブな serial をチェックし、リクエストの前にゴールを準備します
    # スキル;スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。

    # ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**パラメーターと実行の説明:**

- ゴールのあるフォームでは、UseSkillAtTarget はポジティブな serial をチェックし、スキルをリクエストする前にゴールを準備します。スキルが受け入れられない場合は、target をキャンセルします。サーバーによるターゲットの汚染は保証されません。

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
