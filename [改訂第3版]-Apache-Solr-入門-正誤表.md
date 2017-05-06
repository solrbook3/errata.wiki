［改訂第3版］Apache Solr入門 (http://gihyo.jp/book/2017/978-4-7741-8930-7) の正誤表です。

※お気づきの点は [SIG SolrJP メーリングリスト](https://groups.google.com/forum/?hl=ja#!forum/sig-solr-jp) までお知らせください。

## 3章

|修正箇所|誤|正|
|-------|--|--|
|P43 (2箇所)|pub_date|pub_time|
|P48 複数ドキュメントの登録方法2|開始と終了が [] で括られている。また余分な {} がある|正しくは下記（※）を参照|
|P49 2行目 　　　　　　|登録方法 1 と 2 はともに，ドキュメント全体を角括弧([ と ])で囲む必要があります。これがない場合は，登録時にエラーとなります。|登録方法 1 のみ，JSON の開始と終了を角括弧([ と ])で囲む必要があります。|
|P53 (3箇所)|${EXAMPLE}|${EXAMPLES}|
|P58 (2箇所)|${EXAMPLE}|${EXAMPLES}|
|P59 (2箇所)|${EXAMPLE}|${EXAMPLES}|
|P61 (1箇所)|${EXAMPLE}|${EXAMPLES}|
|P61 20行目 |cd ${EXAMPLE}|cd ${EXAMPLES}/ch03|

※ P48 「複数ドキュメントの登録方法2」の JSON フォーマット

```
{
  "add":{ 
    "doc":{
      "フィールド名":"フィールド値", 
      "フィールド名":"フィールド値", ...
    },
    "オプション名" : "オプション値", 
    "オプション名" : "オプション値", ...
  },
  "add":{
    "doc":{ 
      "フィールド名":"フィールド値", 
      "フィールド名":"フィールド値", ...
    },
    "オプション名" : "オプション値", 
    "オプション名" : "オプション値", ...
  } 
}
```

## 5章

|修正箇所|誤|正|
|-------|--|--|
|P118 1行目 (curl コマンドに指定されている URL の fq パラメータ)|fq=name:realtime-get|fq=name:sample%20document|

## 7章

|修正箇所|誤|正|
|-------|--|--|
|P198 表7-13 3行3列目(※)|false|true|
|P198 表7-13 3行8列目(※)|-|true|
|P198 表7-13 4行4列目|true|false|

※ 「内容を取得するフィールド」は `stored` または `docValues` のいずれかが `true` であれば良い

## 9章

|修正箇所|誤|正|
|-------|--|--|
|P247 図9-1|rn|tn|
|P266 1行目|lang/sysnonyms_ja.txt|lang/synonyms_ja.txt|
|P274 「サブクエリによるブースト」項の 2行目|quequery(subquery,default)|query(subquery,default)|

P266 シノニム定義 4行目

(誤)
```
ビッグカメラ => ビックカメラ
```

(正)
```
ビッグカメラ => ビックカメラ, bic camera
```

※ 誤りではないですが，印刷した時にグレースケールになってしまった色つきグラフの元データを以下に掲載します。

**P272 図9-21**

![図9-21](https://github.com/solrbook3/errata/blob/master/ch09_image/fig9-21.png)

**P274 図9-22**

![図9-22](https://github.com/solrbook3/errata/blob/master/ch09_image/fig9-22.png)




