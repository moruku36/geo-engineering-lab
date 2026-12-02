# Geo Engineering Lab

[English](README.md) · **日本語**

地理空間エンジニアリングの実験用リポジトリです。まず Overture Maps の小さな範囲を DuckDB で取得し、地図に基づく回答を、参照した地物と元データの出典までたどれるか検証します。

## 最初の実験：根拠をたどれる地図回答

1. 鉄道駅の周辺など、狭い公共エリアを選びます。[Overture Maps Explorer](https://explore.overturemaps.org/) で建物・場所・道路を見比べます。
2. Overture のリリースを固定し、境界ボックス（西・南・東・北）で GeoParquet を絞り込みます。リリース、地物タイプ、`id`、`sources` を結果に残します。
3. 地物IDの一部を [GERSレジストリ](https://docs.overturemaps.org/gers/registry/) で照合します。UUIDの見た目だけでは安定IDと判断しません。レジストリは上書き更新されるため、照合日も記録します。
4. 「この範囲で、このリリースに名前が載っている場所は？」など、範囲を絞った質問に、取得した行を根拠として答えます。地物や形状を推測で補いません。

[最初のクエリを再現する（英語） →](experiments/01-overture-evidence.md)

## ロードマップ

- **Overture Maps + DuckDB**：小さなクエリと出典の確認。
- **GERS**：安定性が確認できるIDの見分け方と、リリースをまたぐ比較。
- **根拠付きの回答**：回答が取得データに裏づけられているか、根拠不足をどう伝えるかの検証。
- **NVIDIA GeoNeMo**：公式要件を満たした後に別途検証。Overtureとの連携は未実装・未検証です。

## データと帰属

取得した地図データや個人用のメモはコミットしません。データ・地図・スクリーンショットを共有する前に、[Overtureの帰属とライセンス](https://docs.overturemaps.org/attribution/) を確認してください。経路案内や緊急時の判断には使いません。
