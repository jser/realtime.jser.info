---
title: Typed Linting with TypeScript 7 | typescript-eslint
author: azu
layout: post
itemUrl: 'https://typescript-eslint.io/blog/native-typescript-backends/'
editJSONPath: 'https://github.com/jser/jser.info/edit/gh-pages/data/2027/01/index.json'
date: '2027-01-02T12:31:23Z'
tags:
  - TypeScript
  - ESLint
  - performance
  - article
---
typescript-eslint 8.78.0,でTypeScript 7.1の型情報を使ったLintを実験的にサポート。
`projectService`の`EXPERIMENTAL_backend`でtsgo/tsrsを選択する設定と、TypeScript 6の併用が必要などの制限を解説している。
プロセス間通信による処理時間への影響、`--concurrency`を使った性能比較、今後の改善についても紹介している。
