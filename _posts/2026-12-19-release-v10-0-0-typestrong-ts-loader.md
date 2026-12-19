---
title: Release v10.0.0 · TypeStrong/ts-loader
author: azu
layout: post
itemUrl: 'https://github.com/TypeStrong/ts-loader/releases/tag/v10.0.0'
editJSONPath: 'https://github.com/jser/jser.info/edit/gh-pages/data/2026/12/index.json'
date: '2026-12-19T14:15:09Z'
tags:
  - TypeScript
  - webpack
  - ReleaseNote
---
ts-loader v10.0.0リリース。
TypeScript 7.1.2以上/Node.js 22.12以上を必須とし、コンパイルと型チェックを`typescript/sync` APIへ移行。
`getCustomTransformers`/`happyPackMode`など7つのオプションを削除し、`thread-loader`のワーカー内での実行のサポート終了。
型チェックを伴うビルドのパフォーマンスを改善。
`declaration`有効時の再ビルドで変更のない宣言ファイルを再出力する問題、webpackの永続キャッシュと型エラーの不整合を修正。
