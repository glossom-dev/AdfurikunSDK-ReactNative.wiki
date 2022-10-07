# AdfurikunRectangle

## Properties

| Property 名 | 説明                                 |
| :---------- | :----------------------------------- |
| appId       | アドフリくん広告枠 ID が渡されます。 |

## Callbacks

| Callback 名              | 説明                                           |
| :----------------------- | :--------------------------------------------- |
| onAdLoadFinish           | Rectangle 広告ロード完了した時呼ばれる         |
| onAdLoadError            | Rectangle 広告ロード失敗した時呼ばれる         |
| onADFMediaViewPlayStart  | Rectangle 広告再生をスタートした時点で呼ばれる |
| onADFMediaViewPlayFinish | Rectangle 広告再生を完了した時点で呼ばれる     |
| onADFMediaViewPlayFail   | Rectangle 広告再生を失敗した時点で呼ばれる     |
| onADFMediaViewClick      | Rectangle 広告を Click されて時点で呼ばれる    |

## 関数

| 関数名 | 説明                       |
| :----- | :------------------------- |
| loadAd | Rectangle 広告をロードする |
| loadAdWithTimeout | native 広告をロードする |
| playAd | Rectangle 広告を表示する   |
