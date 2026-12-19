---
title: Release mermaid@13.0.0 · mermaid-js/mermaid
author: azu
layout: post
itemUrl: 'https://github.com/mermaid-js/mermaid/releases/tag/mermaid%4013.0.0'
editJSONPath: 'https://github.com/jser/jser.info/edit/gh-pages/data/2026/12/index.json'
date: '2026-12-19T14:08:27Z'
tags:
  - JavaScript
  - library
  - diagram
  - ReleaseNote
---
Mermaid v13.0.0リリース。
DOMに依存しない`@mermaid-js/core`と、図の種類ごとの`@mermaid-js/diagram-*`に分割する形で全面的に書き直された。
Node.jsやWeb Workerでの描画、ASCII/テキスト出力、必要な図だけをバンドルする構成に対応。
最小構成の`@mermaid-js/mermaid-base`と、プラグインやレイアウトエンジンを含む`@mermaid-js/mermaid-max`を提供する。
