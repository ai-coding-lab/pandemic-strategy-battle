# Pandemic Strategy Battle Documentation

## ディレクトリ構成

```text
pandemic-strategy-battle/
├── PROMPT.md
├── README.md
├── CONVERSATION.md
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .gitignore
├── doc/
│   └── README.md
└── src/
    ├── index.html
    ├── summary.html
    └── narration-script.json
```

## 使用ライブラリ一覧

| 種別 | 名前 | 用途 |
|---|---|---|
| Runtime | nginx:alpine | 静的ファイル配信 |
| Browser API | Canvas API | 感染粒子マップと推移チャート描画 |
| Browser API | requestAnimationFrame | 描画ループ |
| Browser API | DOM API | HUD、スライダー、勝者表示の更新 |

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    User[Browser / Recording Tool] -->|HTTP :8887| Docker[Docker Compose]
    Docker --> Nginx[nginx:alpine]
    Nginx --> Static[src/index.html]
    Nginx --> Summary[src/summary.html]
    Nginx --> Narration[src/narration-script.json]
```

## モジュールレベルのデータフロー

```mermaid
flowchart TD
    Prompt[PROMPT Requirements] --> Config[Strategy Config]
    Config --> SIR[SIR Step]
    Slider[Beta Slider] --> SIR
    SIR --> Metrics[KPI / Score / Rank]
    SIR --> Particles[Particle State Sync]
    Metrics --> HUD[HUD Strip / Winner]
    Metrics --> Chart[Infection Chart Canvas]
    Particles --> Map[Particle Map Canvas]
    Event[Variant Event] --> SIR
```

## モデル注記

このアプリは SIR モデルを用いた理論可視化です。画面上は1000万人スケールとして表示し、1000粒子で人口区画を表現します。基本感染力はβ=0.18固定、DAY50に感染力が30%上がる変異株イベントを入れ、DAY185まで計算します。経済損失指数は政策運用コストと感染者増による影響を足した簡易指標で、ワクチン国家には接種体制の運用コストを含めています。現実の感染症対策、政策、医学的判断の優劣を評価するものではありません。
