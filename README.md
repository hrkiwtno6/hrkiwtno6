# hrkiwtno6

アプリケーション開発、クラウド基盤の運用、セキュリティコンサルティングに携わってきました。個人開発では、日々の作業で感じた不便を出発点に、業務の流れとデータの扱い方から設計しています。

## [Household Finance Platform](https://github.com/hrkiwtno6/household-finance-platform)

カードの利用通知と確定明細を突き合わせ、家計で負担する支出と個人の支出を分ける家計簿です。

[操作デモ](https://hrkiwtno6.github.io/household-finance-platform/) · [構成と設計判断](https://github.com/hrkiwtno6/household-finance-platform#readme) · [突合のテスト](https://github.com/hrkiwtno6/household-finance-platform/blob/main/test_demo.py)

[![架空データを使った家計簿の操作デモ](https://raw.githubusercontent.com/hrkiwtno6/household-finance-platform/main/preview.png)](https://hrkiwtno6.github.io/household-finance-platform/)

同じ日に同額の決済が複数あった場合や、通知と明細の日付がずれた場合も、なぜその組み合わせを選んだのか確認できるようにしました。公開デモは架空データを使った操作例です。

**本体の技術構成**　Angular / TypeScript / Python / FastAPI / PostgreSQL / Supabase / Google Cloud
