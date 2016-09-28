ブログ書くときに見るやつ

## ブログのメタ情報を設定しましょう

front matterと呼ばれる箇所です。

```
+++
author = "のびすけ"
categories = ["", ""]
date = "2016-09-09T20:50:01+09:00"
description = ""
draft = true
members = "n0bisuke"
project_id = "019"
series = ["", ""]
slug = "setup-new-mac-app"
tags = ["", ""]
title = "setup-new-mac-app"

+++
```

### titleの変更

titileの部分に記事のタイトルを書いてください。

### seriesの設定

シリーズに属する場合はここにシリーズ名を書いてください。

```
series = ["nodejs", ""]
```

### description

概要を30~80文字程度で書いてください。これが無いとTwitterでシェアした際のOGPがうまく表示されません。

### slugは要注意

**これは厳重注意です。あとから修正がほぼきかないので**

記事作成のタイミングで、slugはデフォルトでいれこまれてますが

`https://dotstud.io/blog/(ここにslug)` といった形で公開やシェアされるURLになります。

ここに誤字などが無いか確認しましょう。

### dateの日時も要注意

dateはデフォルトで作成したタイミングの日時が入りますが、記事を公開する予定の日付に修正してください。

##  画像レギュレーション 

update 2016/9/28

### 画像サイズ

* アイキャッチ：715 x 400 px  
* サムネイル　： 525 x 323 px   (表示上は350 x 215px ですが荒さが目立つので1.5倍サイズです。)
* 記事内画像　： w645px 以上 (715px以上だと715pxになります)

### 画像ファイルサイズ

* アイキャッチ: 1ファイル`1MB以内`を目標
* サムネイル: 1ファイル`500KB以内`を目標
* 記事内画像: 1ファイル`500KB以内`を目標


### 画像の命名規則
00_eyecatch.png（PC用）  
00_sp-eyecatch.png（スマホ用）  
00_thumbnail.png（サムネイル）  
01_hogehoge.png（好きに命名）  
02_hogehoge.png  
…  
…  