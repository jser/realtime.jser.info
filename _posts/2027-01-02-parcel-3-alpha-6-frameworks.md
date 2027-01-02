---
title: 'Parcel 3 alpha 6: Frameworks'
author: azu
layout: post
itemUrl: 'https://v3.parceljs.org/blog/v3-alpha6/'
editJSONPath: 'https://github.com/jser/jser.info/edit/gh-pages/data/2027/01/index.json'
date: '2027-01-02T12:26:43Z'
tags:
  - parcel
  - ReleaseNote
  - vite
---
Parcel 3 alpha 6リリース。
Parcelを使ってフレームワークを作るためのプラグインAPIを追加。
Parcelではサーバとクライアントを1つのモジュールグラフで扱い、import文で依存関係を追跡できる。
クライアント&lt;-&gt;サーバ間のimportの処理を書けるLinkerプラグインや、エントリを決めるEntry Resolverプラグインを追加。
React Server ComponentsもLinkerとして実装するように変更。
また、exportごとにモジュールを分割するコード分割、Bun/Deno/Cloudflare Workers向けのビルドにも対応など
