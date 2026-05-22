# biken-simulator

## 概要
美Ken整体院のダイエットプログラム向け「3ヶ月ダイエットシミュレーター」。
初診時に先生と患者が一緒に使い、目標体重にコミットする問診補助ツール。

## 公開URL
https://heroofchickens.github.io/biken-simulator/

## ファイル構成
```
biken-simulator/
  index.html    # 全コード（1ファイル完結）
```

## 技術スタック
- 静的HTML/CSS/JS（サーバー不要・オフライン動作可）
- Chart.js CDN（週次体重推移グラフ）
- GitHub Pages でホスティング

## 機能
- STEP1: 性別・年齢・身長・体重・活動量 → BMR/TDEE・BMI・標準体重を計算
- STEP2: スライダーで目標体重を調整 → 安全チェック（BMI18.5未満/カロリー不足/8kg超で警告）
- 印刷シート: 患者名・週次マイルストーン（13週分・実測記録欄つき）をA4で出力

## 計算式
- BMR: Harris-Benedict改訂版（男性/女性で別式）
- TDEE: BMR × 活動量係数（1.2〜1.9）
- 減量ペース: 1kg = 7,700kcal で逆算（91日÷減量幅）
- 安全基準: 最低摂取カロリー女性1,200/男性1,500 kcal/日

## 修正時の運用
```
# 修正 → コミット → 自動デプロイ
cd ~/biken-simulator
# index.html を編集
git add index.html && git commit -m "修正内容"
git push
# 1〜2分でPages反映
```
