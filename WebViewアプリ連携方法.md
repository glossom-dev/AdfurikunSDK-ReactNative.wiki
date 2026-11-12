# WebViewアプリにおけるアドフリくん広告SDK連携マニュアル

このマニュアルでは、WebViewアプリでアドフリくんの動画リワード広告を表示させる連携方法を説明します。

# アドフリくんReactNative SDKの導入

[SDKの導入](https://github.com/glossom-dev/AdfurikunSDK-ReactNative/wiki/SDKの導入)ページを参考にアドフリくんReactNative SDKを導入します。

# Web→ReactNative連携方法

Web側からReactNative側のアドフリくんの関数を呼び出せるようにします。

## Web側の実装

Web側では、`window.ReactNativeWebView.postMessage`を使用してReactNative側にメッセージを送信します。
下記サンプルでは、`OnLoadClick()`関数で`load`、`OnPlayClick()`関数で`play`メッセージを送信しています。

```html
    <script>
        function OnLoadClick() {
            // ReactNative側にloadメッセージを送信
            window.ReactNativeWebView.postMessage(JSON.stringify({ type: 'load' }));
        }
        function OnPlayClick() {
            // ReactNative側にplayメッセージを送信
            window.ReactNativeWebView.postMessage(JSON.stringify({ type: 'play' }));
        }
    </script>
```

## ReactNative側の実装

ReactNative側では、`WebView`の`onMessage`イベントを使用して、Web側からのメッセージを受信します。

```javascript
  const rewardRef = React.useRef<AdfurikunReward | null>(null);
  const webviewRef = useRef<WebView>(null);

  React.useEffect(
    () => {
      rewardRef.current = new AdfurikunReward('アドフリくん広告枠ID');
      rewardRef.current.setCallback((item: AdfurikunRewardCallbackResult) => notifyCallback(item));
      return () => {
        destroy();
      }
    }, []);

  const onMessage = (event: WebViewMessageEvent) => {
    try {
      const data = JSON.parse(event.nativeEvent.data);
      if (data.type === 'load') {
        // Web側からloadメッセージを受信
        rewardRef.current?.load();
      } else if (data.type === 'play') {
        // Web側からplayメッセージを受信
        rewardRef.current?.play();
      }
    } catch (e) {
      // エラー処理
    }
  };
  
  return (
  <View style={{ flex: 1 }}>
    <WebView 
      ref={webviewRef}
      onMessage={onMessage}
      source={{ uri: 'Web側のURL' }} 
      style={{ flex: 1 }}
      originWhitelist={['*']}
      javaScriptEnabled={true}
    />
  </View>
  );
```

このコードでは、`load`メッセージの場合は動画リワード広告の読み込み、`play`メッセージの場合は広告再生を行っています。アドフリくんの動画リワード広告実装の詳細は[動画リワード広告実装方法](https://github.com/glossom-dev/AdfurikunSDK-ReactNative/wiki/動画リワード広告実装方法)を参考にして下さい。

# ReactNative→Web連携方法

ReactNative側からWeb側にメッセージを送信するには、`window.dispatchEvent`を使用します。

## ReactNative側の実装

```javascript
  const sendMessageToWeb = (message: string) => {
    const escapedMessage = JSON.stringify(message);
    const script = `
      window.dispatchEvent(new MessageEvent('message', {
        data: JSON.stringify({ type: 'setTitle', value: ${escapedMessage} })
      }));
    `;
    webviewRef.current?.injectJavaScript(script);
  };
```

## Web側の実装

Web側では、`window.addEventListener`でメッセージを受信します。下記は例としてh1タグのテキストを変更しています。

```html
    <script>
        // 連携テスト用にh1タグのテキストコンテンツを更新
        window.addEventListener('message', function(event) {
            try {
                const data = JSON.parse(event.data);
                if(data.type === 'setTitle' && data.value) {
                  const h1 = document.getElementById('title');
                  h1.textContent = data.value;
                }
            } catch(e) {
                // エラー処理
            }
        });
        // ... その他の関数
    </script>
```

# 全体のサンプルコード

上記で説明したWeb側とReactNative側の実装を組み合わせたものが、以下の全体サンプルコードになります。

## Web側の実装

```html
<!DOCTYPE html>
<html lang="ja">
    <script>
        window.addEventListener('message', function(event) {
            try {
                const data = JSON.parse(event.data);
                if(data.type === 'setTitle' && data.value) {
                  const h1 = document.getElementById('title');
                  h1.textContent = data.value;
                }
            } catch(e) {
                // エラー処理
            }
        });
        function OnLoadClick() {
            window.ReactNativeWebView.postMessage(JSON.stringify({ type: 'load' }));
        }
        function OnPlayClick() {
            window.ReactNativeWebView.postMessage(JSON.stringify({ type: 'play' }));
        }
    </script>
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width">
        <link rel="stylesheet" type="text/css" href="css/style.css">
    </head>
    <body>
        <h1 id="title">タイトル</h1>
        <script type="text/javascript" src="javascript/js.js"></script>
        <input type="button" value="動画ロード" onclick="OnLoadClick();"/><br />
        <input type="button" value="動画再生" onclick="OnPlayClick();"/><br />
    </body>
</html>
```

## ReactNative側の実装

```javascript
import React, { useRef } from 'react';
import { View } from 'react-native';
import { 
  AdfurikunReward, 
  AdfurikunRewardCallbackResult, 
  AdfurikunRewardCallbackType } from 'react-native-adfurikunsdk';
import WebView, { WebViewMessageEvent } from 'react-native-webview';

export const RewardScreen: React.FC = () => {
  const rewardRef = React.useRef<AdfurikunReward | null>(null);
  const webviewRef = useRef<WebView>(null);

  React.useEffect(
    () => {
      rewardRef.current = new AdfurikunReward('アドフリくん広告枠ID');
      rewardRef.current.setCallback((item: AdfurikunRewardCallbackResult) => notifyCallback(item));
      return () => {
        destroy();
      }
    }, []);
  
  const sendMessageToWeb = (message: string) => {
    const escapedMessage = JSON.stringify(message);
    const script = `
      window.dispatchEvent(new MessageEvent('message', {
        data: JSON.stringify({ type: 'setTitle', value: ${escapedMessage} })
      }));
    `;
    webviewRef.current?.injectJavaScript(script);
  };

  const onMessage = (event: WebViewMessageEvent) => {
    try {
      const data = JSON.parse(event.nativeEvent.data);
      if (data.type === 'load') {
        rewardRef.current?.load();
      } else if (data.type === 'play') {
        rewardRef.current?.play();
      }
    } catch (e) {
      // エラー処理
    }
  };
  
  return (
  <View style={{ flex: 1 }}>
    <WebView 
      ref={webviewRef}
      onMessage={onMessage}
      source={{ uri: 'Web側のURL' }} 
      style={{ flex: 1 }}
      originWhitelist={['*']}
      javaScriptEnabled={true}
    />
  </View>
  );

  function notifyCallback(item: AdfurikunRewardCallbackResult): void {
    if (AdfurikunRewardCallbackType.onPrepareSuccess == item.type) {
      sendMessageToWeb('広告取得成功');
    } else if (AdfurikunRewardCallbackType.onPrepareFailure == item.type) {
      sendMessageToWeb('広告取得失敗');
    } else if (AdfurikunRewardCallbackType.onStartPlaying == item.type) {
      sendMessageToWeb('広告再生開始');
    } else if (AdfurikunRewardCallbackType.onFinishedPlaying == item.type) {
      sendMessageToWeb('広告再生終了');
    } else if (AdfurikunRewardCallbackType.onFailedPlaying == item.type) {
      sendMessageToWeb('広告再生失敗');
    } else if (AdfurikunRewardCallbackType.onAdClose == item.type) {
      sendMessageToWeb(item.isRewarded ? '広告を閉じた(報酬付与対象)' : '広告を閉じた(報酬付与対象外)');
    }
  }

  function destroy(): void {
    rewardRef.current?.destroy();
    rewardRef.current = null;
  }
}

export default RewardScreen;

```

