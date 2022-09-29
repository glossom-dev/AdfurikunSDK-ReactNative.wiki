# AdfurikunBanner

## Properties

| Property 名 | 説明                                 |
| :---------- | :----------------------------------- |
| appId       | アドフリくん広告枠 ID が渡されます。 |

## Callbacks

| Callback 名              | 説明                                        |
| :----------------------- | :------------------------------------------ |
| onAdLoadFinish           | Banner 広告ロード完了した時呼ばれる         |
| onAdLoadError            | Banner 広告ロード失敗した時呼ばれる         |
| onADFMediaViewPlayStart  | Banner 広告再生をスタートした時点で呼ばれる |
| onADFMediaViewPlayFinish | Banner 広告再生を完了した時点で呼ばれる     |
| onADFMediaViewPlayFail   | Banner 広告再生を失敗した時点で呼ばれる     |
| onADFMediaViewClick      | Banner 広告を Click されて時点で呼ばれる    |

## 関数

| 関数名 | 説明                    |
| :----- | :---------------------- |
| loadAd | Banner 広告をロードする |
| loadAdWithTimeout | native 広告をロードする |
| playAd | Banner 広告を表示する   |
