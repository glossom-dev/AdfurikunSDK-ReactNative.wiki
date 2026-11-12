# ver3.x.x系から4.x.x系への移行について
ver3.x.x系から4.x.x系への移行に際して、一部のAPIが変更または廃止されました。<br>
以下の内容を確認し、必要に応じてコードの修正を行ってください。

## 動画リワード広告
### 変更されるAPI
`AdfurikunRewardCallbackResult`
```typescript
function notifyCallback(item: AdfurikunRewardCallbackResult): void {
  ・・・
  if (AdfurikunRewardCallbackType.onAdClose == item.type) {
    if (item.isRewarded) {
      // 報酬の付与
    }
  }
  ・・・
}  
```
  - 報酬付与の有無を示す`isRewarded`パラメータが追加されました。
  - 詳細は[[動画リワード広告クラスの説明]]をご参照ください。