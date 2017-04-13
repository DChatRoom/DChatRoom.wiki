**とりあえず内容が読めればいいので、セキュリティ情報をどんどん挙げていきます。<br>
ページの整理とかは必要を感じた時に...**

## 全般
Linuxサーバー構築標準教科書でLPIC202試験全範囲の基礎部分をカバーできます。<br>
[Linuxサーバー構築標準教科書.pdf](https://github.com/DChatRoom/DChatRoom/files/918398/Linux.pdf)

下記サイトに載っていることはすべて、今までの研修で一度は触れた内容ばかりです。<br>
最低限このページに書いてあることを実施しておけば、基本的なセキュリティ対策はできていると思います。<br>
[基本的な設定](http://blue-goheimochi.hatenablog.com/entry/2013/07/17/%E3%82%B5%E3%83%BC%E3%83%90%E3%82%92%E5%A4%96%E9%83%A8%E3%81%AB%E3%81%95%E3%82%89%E3%81%99%E3%81%BE%E3%81%88%E3%81%AB%E2%80%A6%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%EF%BC%81)

上記のページよりもかなり詳しいし、対策してる数も多い。<br>
上記のページで講じていない対策で必要と感じたものをこのページから抜粋してもいいかもしれない。<br>
[その他いろいろ](http://qiita.com/cocuh/items/e7c305ccffb6841d109c#4-%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%92%E8%A6%8B%E3%81%88%E3%81%AA%E3%81%8F%E3%81%99%E3%82%8B)

### Tripwire
[Tripwire](https://www.server-world.info/query?os=CentOS_6&p=tripwire)

「前の状態のファイル」と「現時点のファイル」の内容や属性を突き合わせ、現時点のファイルに何らかの変更点があったかどうかを調査するホスト型IDS<br>
サーバー構築時、最初に入れておけば、システム内で変更された箇所を特定できる。<br>
ただし、自分が変更したところも通知されるので、通知された＝攻撃されたわけではない。

## Webサーバー(Apache)
[ユーザー認証によるアクセス制限（データベース認証）](http://www.atmarkit.co.jp/ait/articles/0112/07/news002.html)

試験範囲には含まれない内容です。<br>
[Apache インストール後に必要な８つの変更点](http://www.rem-system.com/apache-security01/#Apache)

## DNS
[第4章 BIND DNSサーバとWindows DNSサーバの適切な設定に関して](http://www.ipa.go.jp/security/vuln/DNS_security.html)

## メールサーバー
教科書にはPostfixでの設定方法が記載されていないため、一応載せてます。<br>
[Postfix設定方法](https://blog.apar.jp/linux/678/)