# AdfurikunNative

## Properties

| Property 名 | 説明                                 |
| :---------- | :----------------------------------- |
| appId       | アドフリくん広告枠 ID が渡されます。 |
| height      | アドフリくん広告枠 ID が渡されます。 |
| weight      | アドフリくん広告枠 ID が渡されます。 |

## Callbacks

| Callback 名              | 説明                                        |
| :----------------------- | :------------------------------------------ |
| onAdLoadFinish           | Native 広告ロード完了した時呼ばれる         |
| onAdLoadError            | Native 広告ロード失敗した時呼ばれる         |
| onADFMediaViewPlayStart  | Native 広告再生をスタートした時点で呼ばれる |
| onADFMediaViewPlayFinish | Native 広告再生を完了した時点で呼ばれる     |
| onADFMediaViewPlayFail   | Native 広告再生を失敗した時点で呼ばれる     |
| onADFMediaViewClick      | Native 広告を Click されて時点で呼ばれる    |

## 関数

| 関数名 | 説明                    |
| :----- | :---------------------- |
| loadAd | native 広告をロードする |
| loadAdWithTimeout | native 広告をロードする |
| playAd | native 広告を表示する   |
