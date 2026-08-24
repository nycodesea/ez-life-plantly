# Plantly 🌱

天気情報を利用して、植物の管理をサポートするダッシュボードです。

天気予報や過去の降雨データを分析し、水やり・気温・降雨・UVなど、植物の管理に役立つ情報を分かりやすく表示します。

## 🖼️ スクリーンショット

![Plantly スクリーンショット](C:/Users/nyank/Documents/Programming/Plantly/Japanese/assets/screenshot.png)

## 🌿 機能

- 🌦 Open-Meteoからリアルタイムの天気情報を取得
- 📊 1時間ごと・1日ごとのインタラクティブなグラフ
- 💧 最近の降雨量をもとにした水やりの提案
- 🌡 今後12時間の気温を表示
- ☔ 降雨予報と降水確率を表示
- ⚡ UVリスクを表示
- 🔄 1時間ごとに自動更新

天気データは、今後の分析に利用するため、1日ごとのスナップショットとしてローカルに保存されます。

画面に表示される天気情報は、リアルタイムデータを使用します。

## 🚀 始め方

### 必要なもの

- Python 3.11以上
- インターネット接続

### インストール

```bash
git clone https://github.com/nycodesea/Plantly.git
cd Plantly
uv sync
```

### 設定

`settings.json`を編集して、使用する場所を設定します。

```json
{
    "timezone": "Asia/Tokyo",
    "latitude": 35.6,
    "longitude": 139.6
}
```

### 起動

⚠️ デフォルトでは、PlantlyはローカルWebサーバーとして起動します。

Dashのデバッグモードを使用する場合は、`coreapp.py`の末尾にある設定を変更してください。

```bash
uv run python coreapp.py
```

起動後、ブラウザで以下のURLを開いてください。

```text
http://localhost:8050
```

## 🛠️ 使用技術

- [Open-Meteo](https://open-meteo.com/) - 天気予報API
  
- [Dash](https://dash.plotly.com/) - Webダッシュボードフレームワーク
  
- [Plotly](https://plotly.com/) - インタラクティブグラフ
  
- [Pandas](https://pandas.pydata.org/) - データ処理
  
- [NumPy](https://numpy.org/) - 数値計算
  

## 📈 データソース

天気データはOpen-Meteoから提供されています（CC BY 4.0）。

[https://open-meteo.com/](https://open-meteo.com/)

---

## 📄 ライセンス

MIT License
