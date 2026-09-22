# adaptive_control_lab Wiki

ようこそ。初学者から開発者まで、このプロジェクトを効率よく理解・活用するためのガイドです。

## ナビゲーション
- [Terminology](Terminology) — 用語集（極配置制御則、定常状態、RLS、STR、PID、離散時間制御 ほか）
- [PID-Tuning-Guide](PID-Tuning-Guide) — PIDゲイン（Kp/Ki/Kd）の意味とプリセット解説（アプリ画面のヘルプリンク先）
- [STR-Control](STR-Control) — STR制御の仕組みと極配置制御則の解説（Issue #40 関連）
- [Plant-Settings-Guide](Plant-Settings-Guide) — プラント設定（a/b）と目標値の意味（Issue #77 関連）
- [Control-Theory-Basics](Control-Theory-Basics) — 制御理論の基礎（単位円内の極、安定性、応答特性）
- [Project Docs (GitHub)](https://github.com/kazweda/adaptive_control_lab/tree/main/docs) — 開発プロセスや品質基準

## 学習パス
- **初心者向け**
  1. Terminology（用語をざっと把握）
  2. Control-Theory-Basics（安定性と極の直感を掴む）
  3. Plant-Settings-Guide（プラントと目標値の意味を理解）
  4. PID-Tuning-Guide（PIDゲインの動かし方を理解）
  5. STR-Control（本プロジェクト特有の流れを理解）

- **開発者向け**
  1. Terminology（プロジェクト固有用語を揃える）
  2. Plant-Settings-Guide / PID-Tuning-Guide / STR-Control（実装と設計意図を確認）
  3. Project Docs（開発手順・品質ポリシー・テスト要件）

## よく見るトピック
- STR制御とRLSの関係
- 極配置制御則と定常状態の安定性
- 1次系/2次系プラント切り替えの挙動
- 外乱モデル（step/impulse/sinusoid/noise）と再現性（seed固定）

## 貢献のしかた
- 用語追加・修正や解説追記は、各ページを編集して保存してください。
- 大きな変更や議論が必要な場合は、Issueに起票してから進めてください。