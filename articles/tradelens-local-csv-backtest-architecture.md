---
title: "外部送信ゼロ：SBI/楽天証券の取引履歴CSVをブラウザローカルだけで統計分析する設計"
emoji: "📈"
type: "tech"
topics: ["javascript", "python", "csv", "データ分析", "個人開発"]
published: true
---

## はじめに
証券会社（SBI証券・楽天証券など）からエクスポートした約定履歴・実現損益 CSV を振り返り分析したいとき、「外部クラウドサービスに自分の取引履歴をアップロードしたくない」「Shift-JIS の文字化けや列フォーマットの違いで毎回 Excel 加工が面倒」という課題がよく起きます。

本記事では、**サーバー通信ゼロ（ブラウザの `FileReader`＋`TextDecoder` のみ）**で取引履歴 CSV を解析し、勝率・資産曲線・最大ドローダウン・曜日別/銘柄別損益を可視化するローカル完結アーキテクチャを紹介します。

## ローカル完結設計の3つのポイント
1. **Shift-JIS / UTF-8 の自動判別**: 日本の証券会社 CSV は Shift-JIS が多いため、バイト列を `TextDecoder('utf-8', { fatal: true })` で試し、例外時に `TextDecoder('shift-jis')` へフォールバックさせます。
2. **フォーマット吸収レイヤー**: SBI証券・楽天証券・汎用CSVの列名マッピングを正規化層に閉じ込め、集計エンジン側には統一スキーマ（約定日・銘柄・損益）だけを渡します。
3. **完全オフライン動作**: 外部 API 呼び出しやトラッキングを一切入れず、単一 HTML ファイル（または標準ライブラリのみの Python CLI）で完結させます。

## ブラウザ上で今すぐ試せる無料デモ（Lite版）
実際の動作を確認できるブラウザローカル版デモを公開しています（サンプルデータ読込または手元のCSVで動作、外部送信は一切行いません）。

- **TradeLens 無料ブラウザデモ**: https://dev-automation-portfolio.pages.dev/demo_tradelens.html
- **技術実証ポートフォリオ**: https://dev-automation-portfolio.pages.dev

## フル機能版（Pro / FullPack）
件数上限解除に加え、追加ライブラリ不要の Python CLI 版と単体テスト7件（全通過検証済み）を同梱した配布版も公開しています。

- **BOOTH（ZIP一式・2,980円）**: https://pepesoft.booth.pm/items/9356809
- **note（解説記事＋ZIP配布）**: https://note.com/real_alpaca3176/n/n01cb041edbe5

> ※免責事項: TradeLens は利用者自身の過去の取引履歴 CSV を端末ローカルで統計集計する分析ツールであり、投資助言・銘柄推奨・売買タイミングの指示・将来の利益保証を行うものではありません。
