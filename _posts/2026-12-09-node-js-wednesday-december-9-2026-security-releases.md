---
title: 'Node.js — Wednesday, December 9, 2026 Security Releases'
author: azu
layout: post
itemUrl: 'https://nodejs.org/en/blog/vulnerability/december-2026-security-releases'
editJSONPath: 'https://github.com/jser/jser.info/edit/gh-pages/data/2026/12/index.json'
date: '2026-12-09T14:23:06Z'
tags:
  - nodejs
  - security
  - ReleaseNote
---
Node.js v26.15.0/v24.24.0/v22.24.0のセキュリティリリース。
HTTP/2の`respondWithFD()`によるクラッシュ、TLSの証明書検証の不備、`crypto.createPublicKey()`などでイベントループが停止する脆弱性を修正。
`maxSessionMemory`の制限回避、プロキシ認証情報の漏洩、Permission Modelの権限回避などを修正。
llhttp/OpenSSL/undici/zstdの依存関係を更新。
