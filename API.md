[WebPagetest \- Website Performance and Optimization Test](https://www.webpagetest.org/) はAPIからも計測を実行することができる。

ドキュメントはこちら => [RESTful APIs \- WebPagetest Documentation](https://sites.google.com/a/webpagetest.org/docs/advanced-features/webpagetest-restful-apis#TOC-Check-test-status)

## テストの実行
詳しくはドキュメントを参照のこと。

下記の例は次の条件で計測をリクエストする。
- runs=3 ：3回計測
- mobile=1&mobileDevice=iPhone6 ：Chromeのモバイルエミュレーションを有効にして iPhone6でエミュレート
- lighthouse=1 ：Lighthouseでも計測する
- location=ec2-ap-northeast-1:Chrome.LTE ：東京リージョンでChrome、LTEの回線速度で計測
- f=json ：レスポンスはJSON形式
```
https://www.webpagetest.org/runtest.php?k=<APIキー>&url=<テスト対象URL>&runs=3&mobile=1&mobileDevice=iPhone6&lighthouse=1&location=ec2-ap-northeast-1:Chrome.LTE&f=json
```

