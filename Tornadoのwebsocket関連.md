### 参考ページ

英語

http://tornado.readthedocs.org/en/latest/websocket.html

日本語

https://sites.google.com/site/tornadowebja/documentation/integration-with-other-services/tornado-websocket

###　参考ソース

Tornadoのリポジトリ([[https://github.com/tornadoweb/tornado]])　内のdemos/websocketを参考

## tornadoでwebsocketを使うには
tornado.websocket.WebSocketHandler　を継承することでwebsocketのハンドラを作成する

websocketではメッセージベースのプロトコルを使用する。(JSONとか使用可能)

###　使用するメソッド

* websocketに接続するには**open**メソッド，切断するには**on_close**メソッドをオーバライド
* websocketでメッセージを受信し処理するには**on_message**メソッドをオーバライド
* websocketでメッセージを送信するには**write_message**メソッドをオーバライド

####　参考：javascriptでは

* websocketでメッセージを受信し処理するには**onmessage**
* websocketでメッセージを送信するには**send**

### websocketのセキュリティ
* 想定される攻撃：

http://www.ipa.go.jp/security/awareness/vendor/programmingv2/web09.html

