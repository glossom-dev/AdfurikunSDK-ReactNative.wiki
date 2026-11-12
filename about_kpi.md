# KPI集計について

アドフリくんでは、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

## Method説明
特定のタイミングで`AdfurikunEventSender`クラスの`sendApplicationLog`関数を呼び出す事で、KPI 分析用のデータを送信します。

```typescript
static sendApplicationLog(log: string, appId: string)
```

|パラメータ|説明|
| :--: | :-- |
|`log`|アプリケーションアクション文字列（下記の表を参照）|
|`appId`|広告枠ID|

### アプリケーションアクション文字列の例

|ApplicationLog|説明|
| :--: | :-- |
|"show_cm_popup"|広告を再生するボタンが表示された時|
|"click_cm_popup"|ユーザーが再生ボタンをタッチした時|
|"not_ready_alert"|広告の準備が間に合わなくて、アプリケーションの方でユーザーに広告の準備ができなかったことをポップアップで表示した時|
|"reward_completed"|広告再生完了後、アプリケーションで報酬付与を成功した時|
|"reward_error"|広告再生完了後、アプリケーションで報酬付与を失敗した時|
|"page_before_show_cm" |広告視聴するポップアップが表示される1つ前の画面が表示された時|
|"page_on_show_cm"|アプリ側で広告設置しているページが表示された時|

### Sample Code

```typescript
    String appId = "000000000";

    function createReward(): void {
        reward = new AdfurikunReward(appId);
        reward.setCallback((item: AdfurikunRewardCallbackResult) => notifyCallback(item));
        AdfurikunEventSender.sendApplicationLog("page_on_show_cm", appId);
    }

    // 動画再生ボタン
    async function play() {
        AdfurikunEventSender.sendApplicationLog("show_cm_popup", appId);
        if (reward != null) {
            var isPrepared = await reward.isPrepared();
            if (isPrepared) {
                reward.play();
            }
        }
    }
```

## 再生時の追加情報送信

動画リワード広告の再生時に、`AdfurikunReward`クラス（インタースティシャル広告の場合は`AdfurikunInterstitial`）の
`play`関数の代わりに`playWithCustomParams`関数を使用することで、アドフリくんのサーバーに追加情報を送信することができます。<br>
これにより、KPI分析を行う際により正確・多様な分析ができるようになります。

  ```typescript
    play(customParams?: Map<string, string>)
  ```

  ### Sample Code

  ```typescript
    const customParam = new Map([["user_hash", "abcdef"]]);
    reward.play(customParam);
  ```

`customParams` は Map タイプですが、特に予め決められたキーは存在しません。<br>
実装の前にアドフリくんの担当者とご相談下さい。<br>
また、よく使われるキーは下記になります。

|キー|説明|
| :--: | :-- |
|"user_hash"|アプリケーションに登録されているユーザーID、またはそれに相当するHash値|

## DAUの計測

アプリケーション起動時に`AdfurikunSdk`クラスの`logApplicationLaunched`関数を呼び出す事で、より正確なDAUを計測できます。

  ```typescript
    static logApplicationLaunched(appIds: Array<string>, userId?: string)
  ```

|パラメータ|説明|
| :--: | :-- |
|`appIds`|DAUを計測する全ての広告枠IDを含む配列|
|`userId`|アプリケーション側で発行する、ユーザーを一意に識別するID。<br>`null`を指定した場合は、アドフリくんSDK側で自動的に発行されるIDが使用されます|

### Sample Code

  ```typescript
    let appIds: Array<string> = ["広告枠1","広告枠2","広告枠3"];
    let userId = "test_user_id"
    AdfurikunSdk.logApplicationLaunched(appIds, userId);
  ```
