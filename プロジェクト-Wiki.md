# はじめに
本プロジェクトは Nuxt.js をベースにしたアプリケーションであり、Todo リストの管理機能を中心としたフロントエンド実装、サーバサイドレンダリング（SSR）、および静的サイト生成（SSG）に対応しています。また、CI/CD やテスト、型安全性を高めるための TypeScript 導入、最新のビルドツール（Vite）などを用いて開発を進めています。

## プロジェクト概要
目的: シンプルかつ拡張性のある Todo リスト機能を提供し、Nuxt.js の最新技術を活用した快適なユーザー体験を実現する。
主な機能:
Todo の作成、編集、削除、一覧表示
対応する API のテストおよび品質管理
CI/CD パイプラインによる自動デプロイ（現行では Pull Request 時のみテスト実行）
使用技術:
フロントエンド: Nuxt.js, Vue.js, Tailwind CSS
型定義: TypeScript
テスト: Vitest を利用したユニット・統合テスト
CI/CD: GitHub Actions を使用
将来的な拡張: Turso SQL および ORM (Prisma/Drizzle) の導入検討


## CI/CD パイプライン
GitHub Actions を利用して下記の工程を自動化しています：

Pull Request 時:
コードチェックアウト、Node.js 環境セットアップ、依存関係インストール
ユニットテスト、アプリケーションビルド、Docker イメージのビルドテスト
（現状）デプロイ:
現状は Pull Request のみでテスト実行を行っており、main ブランチへの push による Cloud Run へのデプロイ処理は無効化されています。

### 今後の拡張予定
Turso SQL の連携と ORM 実装
Todo リストのデータ取得方法を Turso SQL に変更し、ORM（PrismaまたはDrizzle）を利用する実装を検討中です。詳細は GitHub Issue にて管理します。

API 統合
他の API（/boards/orders, /schools/orders）の統一やテスト・品質向上のための改善も計画されています。

### 関連ドキュメント
AGENTS.md
README.md
CI/CD パイプラインの設定 (.github/workflows/deploy.yml)
テスト仕様書（内部ドキュメント・会議資料等）