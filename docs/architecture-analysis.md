# MAI-UI プロジェクト アーキテクチャ分析ドキュメント

## 目次

1. [プロジェクト概要](#1-プロジェクト概要)
2. [全体アーキテクチャ](#2-全体アーキテクチャ)
3. [ディレクトリ構造](#3-ディレクトリ構造)
4. [コアモジュール詳細](#4-コアモジュール詳細)
5. [データ構造とモデル](#5-データ構造とモデル)
6. [データ入出力フロー](#6-データ入出力フロー)
7. [処理フロー詳細](#7-処理フロー詳細)
8. [API仕様](#8-api仕様)
9. [デプロイメント構成](#9-デプロイメント構成)
10. [技術スタック](#10-技術スタック)

---

## 1. プロジェクト概要

### 1.1 基本情報

- **プロジェクト名**: MAI-UI
- **組織**: Alibaba Cloud (Tongyi Group)
- **ライセンス**: Apache License 2.0
- **説明**: Real-World Centric Foundation GUI Agents
- **リリース日**: 2025年12月29日

### 1.2 目的

MAI-UIは、視覚言語モデルを使用して自然言語指示に基づいてモバイルデバイスのGUIを自動操作するAIエージェントのフレームワークです。実世界での実用的な展開を目指し、以下の課題に対処しています：

1. **ネイティブなエージェント-ユーザーインタラクション**の欠如
2. **UI操作のみの限界**（MCP ツール統合で解決）
3. **実用的なデプロイメントアーキテクチャ**の不在
4. **動的環境での脆弱性**

### 1.3 主要な特徴

- **マルチスケールモデル**: 2B、8B、32B、235B-A22Bの4つのモデルサイズ
- **デバイス・クラウド協働**: タスクの状態に応じて実行場所を動的に選択
- **MCP (Model Context Protocol) 統合**: 外部ツールとの統合が可能
- **オンライン強化学習**: スケーラブルな並列環境トレーニング
- **SOTA性能**: AndroidWorldで76.7%（最高性能）

---

## 2. 全体アーキテクチャ

### 2.1 システムアーキテクチャ図

```
┌─────────────────────────────────────────────────────────────┐
│                    ユーザー層                                │
│         自然言語指示 + スクリーンショット                      │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
┌───────▼────────┐      ┌─────────▼──────────┐
│  Grounding     │      │  Navigation        │
│  Agent         │      │  Agent             │
│  (UI要素特定)   │      │  (タスク自動化)     │
└───────┬────────┘      └─────────┬──────────┘
        │                         │
        │                         │
        └──────────┬──────────────┘
                   │
        ┌──────────▼─────────────────────────────┐
        │     BaseAgent (抽象基底クラス)          │
        │    - 軌跡メモリ管理                     │
        │    - 予測インターフェース                │
        └──────────┬─────────────────────────────┘
                   │
        ┌──────────▼─────────────────────────────┐
        │   TrajMemory (軌跡メモリ構造)           │
        │    - TrajStep (各ステップ)             │
        │    - スクリーンショット                  │
        │    - アクション                         │
        │    - 思考過程                          │
        └──────────┬─────────────────────────────┘
                   │
        ┌──────────▼─────────────────────────────┐
        │   LLM API Layer (vLLM)                 │
        │    - OpenAI互換API                     │
        │    - MAI-UI-2B/8B/32B/235B             │
        └──────────┬─────────────────────────────┘
                   │
        ┌──────────▼─────────────────────────────┐
        │   Prompt Generation (Jinja2)           │
        │    - システムプロンプト                  │
        │    - MCP ツール定義                     │
        │    - アクション空間定義                  │
        └──────────┬─────────────────────────────┘
                   │
        ┌──────────▼─────────────────────────────┐
        │   画像処理層 (Pillow)                   │
        │    - PIL Image ⇄ Base64               │
        │    - 座標正規化                         │
        │    - 可視化                            │
        └────────────────────────────────────────┘
```

### 2.2 レイヤー構成

| レイヤー | コンポーネント | 責務 |
|---------|--------------|------|
| **インターフェース層** | User Input | 自然言語指示とスクリーンショットの受付 |
| **エージェント層** | Grounding Agent, Navigation Agent | タスク実行とUI操作 |
| **基盤層** | BaseAgent | 共通機能の提供 |
| **メモリ層** | TrajMemory, TrajStep | 実行履歴の管理 |
| **モデル層** | vLLM API | AI推論 |
| **プロンプト層** | Prompt Templates | LLM指示の生成 |
| **ユーティリティ層** | Utils | 画像処理、座標変換 |

---

## 3. ディレクトリ構造

```
/home/user/MAI-UI/
├── .git/                          # Gitバージョン管理
├── .github/
│   └── workflows/
│       └── deploy-pages.yml       # GitHub Pages自動デプロイ
├── src/                          # メインソースコード
│   ├── base.py                   # 基底エージェントクラス (137行)
│   ├── mai_grounding_agent.py    # UI要素特定エージェント (266行)
│   ├── mai_naivigation_agent.py  # ナビゲーションエージェント (506行)
│   ├── unified_memory.py         # 軌跡メモリ構造 (67行)
│   ├── prompt.py                 # プロンプトテンプレート (148行)
│   └── utils.py                  # ユーティリティ関数 (62行)
├── cookbook/                     # Jupyterノートブック
│   ├── grounding.ipynb          # UI要素特定デモ
│   └── run_agent.ipynb          # ナビゲーションエージェントデモ
├── resources/
│   └── example_img/             # サンプル画像
├── assets/
│   ├── img/                     # プロジェクト画像
│   └── gif/                     # デモGIF
├── site/                        # プロジェクトWebサイト
│   ├── index.html
│   ├── style.css
│   ├── leaderboard.json         # ベンチマーク結果
│   └── assets/
├── docs/                        # ドキュメント (このファイル)
├── requirements.txt             # Python依存関係
├── README.md                    # プロジェクトREADME
├── LICENSE                      # Apache 2.0ライセンス
├── NOTICE                       # 第三者コンポーネント情報
└── .gitignore
```

### コード統計

| ファイル | 行数 | 主要機能 |
|---------|------|---------|
| base.py | 137 | 抽象基底クラス、軌跡管理 |
| mai_grounding_agent.py | 266 | UI要素位置特定 |
| mai_naivigation_agent.py | 506 | タスク自動化、ナビゲーション |
| prompt.py | 148 | プロンプト管理 |
| unified_memory.py | 67 | データ構造定義 |
| utils.py | 62 | ヘルパー関数 |
| **合計** | **1,186** | - |

---

## 4. コアモジュール詳細

### 4.1 base.py - 基底エージェントクラス

**ファイルパス**: `/home/user/MAI-UI/src/base.py`

#### クラス構成

```python
class BaseAgent(ABC):
    """全GUIエージェントの抽象基底クラス"""
```

#### 主要機能

| メソッド/プロパティ | 型 | 説明 |
|------------------|-----|------|
| `__init__()` | - | TrajMemoryの初期化 |
| `thoughts` | List[str] | 思考過程のリスト（プロパティ） |
| `actions` | List[Dict] | アクションのリスト（プロパティ） |
| `conclusions` | List[str] | 結論のリスト（プロパティ） |
| `observations` | List[Dict] | 観測データのリスト（プロパティ） |
| `history_images` | List[bytes] | スクリーンショット履歴（プロパティ） |
| `history_responses` | List[str] | LLMレスポンス履歴（プロパティ） |
| `predict()` | 抽象メソッド | 次のアクションを予測（サブクラスで実装） |
| `reset()` | None | 軌跡メモリをリセット |
| `load_traj()` | None | 軌跡データを読み込み |
| `save_traj()` | Dict | 軌跡データを保存 |

#### 設計パターン

- **抽象基底クラス (ABC)**: Template Methodパターン
- **プロパティパターン**: 読み取り専用アクセス
- **軌跡管理**: Mementoパターン

---

### 4.2 unified_memory.py - 軌跡メモリ構造

**ファイルパス**: `/home/user/MAI-UI/src/unified_memory.py`

#### データクラス構成

##### TrajStep (単一ステップ)

```python
@dataclass
class TrajStep:
    screenshot: Image.Image           # PIL画像
    accessibility_tree: Optional[Dict]  # UI構造木（オプション）
    prediction: str                   # LLM生レスポンス
    action: Dict[str, Any]           # パース済みアクション
    conclusion: str                   # ステップの結論
    thought: str                      # 推論過程
    step_index: int                   # ステップ番号
    agent_type: str                   # エージェント種別
    model_name: str                   # 使用モデル名
    screenshot_bytes: Optional[bytes] # バイト形式画像
    structured_action: Optional[Dict] # 構造化アクション
```

##### TrajMemory (軌跡コンテナ)

```python
@dataclass
class TrajMemory:
    task_goal: str                    # タスク目標
    task_id: str                      # タスクID
    steps: List[TrajStep]             # ステップリスト
```

#### 用途

- **軌跡追跡**: 全ての実行ステップを記録
- **デバッグ**: 各ステップの詳細を確認
- **再現性**: 過去の実行を復元
- **学習データ**: 強化学習のトレーニングデータ

---

### 4.3 mai_grounding_agent.py - UI要素特定エージェント

**ファイルパス**: `/home/user/MAI-UI/src/mai_grounding_agent.py`

#### クラス構成

```python
class MAIGroundingAgent:
    """UI要素の座標を特定するエージェント"""
```

#### 初期化パラメータ

```python
def __init__(
    llm_base_url: str,              # vLLM APIのURL
    model_name: str,                # モデル名
    runtime_conf: Optional[Dict]    # ランタイム設定
)
```

#### ランタイム設定

```python
{
    "temperature": 0.0,      # サンプリング温度（決定論的）
    "top_k": -1,            # Top-Kサンプリング無効
    "top_p": 1.0,           # Top-Pサンプリング無効
    "max_tokens": 2048      # 最大出力トークン数
}
```

#### 主要メソッド

##### predict()

```python
def predict(
    instruction: str,           # グラウンディング指示
    image: Union[Image.Image, bytes],  # スクリーンショット
    **kwargs
) -> Tuple[str, Dict[str, Any]]
```

**戻り値**:
```python
{
    "thinking": str,           # 推論過程
    "coordinate": [x, y]       # 正規化座標 [0.0-1.0]
}
```

##### parse_grounding_response()

XMLタグをパースして座標を抽出：

```xml
<grounding_think>
推論過程...
</grounding_think>
<answer>
{"coordinate": [x, y]}
</answer>
```

#### 座標正規化

```python
SCALE_FACTOR = 999

# モデル出力 [0-999] → 正規化 [0.0-1.0]
normalized_x = model_x / SCALE_FACTOR
normalized_y = model_y / SCALE_FACTOR

# 正規化 [0.0-1.0] → ピクセル座標
pixel_x = normalized_x * image_width
pixel_y = normalized_y * image_height
```

#### エラーハンドリング

- **リトライロジック**: 最大3回まで再試行
- **例外処理**: JSON解析エラーのキャッチ
- **フォールバック**: エラー時は `None` を返却

---

### 4.4 mai_naivigation_agent.py - ナビゲーションエージェント

**ファイルパス**: `/home/user/MAI-UI/src/mai_naivigation_agent.py`

#### クラス構成

```python
class MAIUINaivigationAgent(BaseAgent):
    """モバイルGUI自動化エージェント"""
```

#### 初期化パラメータ

```python
def __init__(
    llm_base_url: str,              # vLLM APIのURL
    model_name: str,                # モデル名
    runtime_conf: Optional[Dict],   # ランタイム設定
    tools: Optional[List[Dict]]     # MCP ツール定義
)
```

#### ランタイム設定

```python
{
    "history_n": 3,          # 履歴画像数（コンテキストウィンドウ）
    "temperature": 0.0,      # サンプリング温度
    "top_k": -1,            # Top-Kサンプリング
    "top_p": 1.0,           # Top-Pサンプリング
    "max_tokens": 2048      # 最大出力トークン数
}
```

#### アクション空間

| アクション | パラメータ | 説明 |
|-----------|----------|------|
| `click` | `coordinate: [x, y]` | UI要素をクリック |
| `long_press` | `coordinate: [x, y]` | 長押し |
| `type` | `text: str` | テキスト入力 |
| `swipe` | `direction: str, coordinate: [x, y]` | スワイプ（up/down/left/right） |
| `open` | `text: str` | アプリを起動 |
| `drag` | `start_coordinate: [x1, y1], end_coordinate: [x2, y2]` | ドラッグ |
| `system_button` | `button: str` | システムボタン（back/home/menu/enter） |
| `wait` | - | 待機 |
| `terminate` | `status: str` | タスク終了（success/fail） |
| `answer` | `text: str` | 質問への回答 |
| `ask_user` | `text: str` | ユーザーに質問 |
| `double_click` | `coordinate: [x, y]` | ダブルクリック |

#### 主要メソッド

##### predict()

```python
def predict(
    instruction: str,           # タスク指示
    obs: Dict[str, Any],       # 観測データ
    **kwargs
) -> Tuple[str, Dict[str, Any]]
```

**観測データ (obs)**:
```python
{
    "screenshot": Union[Image.Image, bytes],
    "accessibility_tree": Optional[Dict]
}
```

**戻り値**:
```python
(
    prediction_text: str,       # LLM生レスポンス
    action_dict: Dict           # パース済みアクション
)
```

##### _prepare_images()

履歴画像と現在の画像を準備：

```python
# 最新 history_n-1 枚の履歴画像 + 現在の画像
images = recent_history[-history_n+1:] + [current_image]
```

##### _build_messages()

マルチターン会話メッセージを構築：

```python
[
    {"role": "system", "content": [{"type": "text", "text": system_prompt}]},
    {"role": "user", "content": [{"type": "text", "text": instruction}]},
    {"role": "user", "content": [{"type": "image_url", "image_url": {...}}]},
    {"role": "assistant", "content": [{"type": "text", "text": history_response}]},
    ...
]
```

##### history_responses (プロパティ)

履歴レスポンスをフォーマット：

```xml
<thinking>
推論過程...
</thinking>
<tool_call>
{"name": "mobile_use", "arguments": {...}}
</tool_call>
```

#### MCP ツール統合

```python
tools = [
    {
        "name": "get_location",
        "description": "現在地を取得",
        "parameters": {...}
    }
]

agent = MAIUINaivigationAgent(
    llm_base_url="http://localhost:8000/v1",
    model_name="MAI-UI-8B",
    tools=tools  # MCP ツールを渡す
)
```

プロンプトに動的に挿入：

```python
@property
def system_prompt(self) -> str:
    if self.tools:
        return MAI_MOBILE_SYS_PROMPT_ASK_USER_MCP.render(
            tools=json.dumps(self.tools)
        )
    return MAI_MOBILE_SYS_PROMPT
```

---

### 4.5 prompt.py - プロンプトテンプレート

**ファイルパス**: `/home/user/MAI-UI/src/prompt.py`

#### プロンプト種別

| プロンプト | 用途 | 特徴 |
|-----------|------|------|
| `MAI_MOBILE_SYS_PROMPT` | 基本ナビゲーション | `<thinking>` タグあり |
| `MAI_MOBILE_SYS_PROMPT_NO_THINKING` | 簡潔版 | `<thinking>` タグなし |
| `MAI_MOBILE_SYS_PROMPT_ASK_USER_MCP` | MCP統合版 | Jinja2テンプレート、ツール定義対応 |
| `MAI_MOBILE_SYS_PROMPT_GROUNDING` | グラウンディング | UI要素特定専用 |

#### 基本プロンプト構造

```
You are a GUI agent. You are given a task and your action history,
with screenshots. You need to perform the next action to complete the task.

## Output Format
<thinking>
...
</thinking>
<tool_call>
{"name": "mobile_use", "arguments": {...}}
</tool_call>

## Action Space
[アクション定義]

## Note
[注意事項]
```

#### MCP統合プロンプト（Jinja2）

```jinja2
{% if tools -%}
## MCP Tools
You are also provided with MCP tools, you can use them to complete the task.
{{ tools }}
{% endif -%}
```

---

### 4.6 utils.py - ユーティリティ関数

**ファイルパス**: `/home/user/MAI-UI/src/utils.py`

#### 関数一覧

##### 画像変換

```python
def safe_pil_to_bytes(image: Union[Image.Image, bytes]) -> bytes:
    """PIL Image または bytes を bytes に変換"""

def pil_to_base64(image: Image.Image) -> str:
    """PIL Image を Base64 文字列に変換"""
```

##### ファイル操作

```python
def save_screenshot(screenshot: Image.Image, path: str) -> None:
    """スクリーンショットを保存"""
```

##### 座標処理

```python
def extract_click_coordinates(action: Dict[str, Any]) -> Tuple[float, float]:
    """アクション辞書から座標を抽出"""
```

##### 可視化

```python
def draw_clicks_on_image(
    image_path: str,
    click_coords: Tuple[float, float],
    output_path: Optional[str] = None
) -> Image.Image:
    """画像にクリック座標を赤い円で描画"""
```

---

## 5. データ構造とモデル

### 5.1 モデルラインナップ

| モデル | パラメータ数 | HuggingFace パス | 用途 |
|--------|------------|-----------------|------|
| MAI-UI-2B | 2B | `Tongyi-MAI/MAI-UI-2B` | 軽量デバイス実行 |
| MAI-UI-8B | 8B | `Tongyi-MAI/MAI-UI-8B` | 汎用タスク |
| MAI-UI-32B | 32B | (未公開) | 複雑タスク |
| MAI-UI-235B-A22B | 235B-A22B | (未公開) | 最高性能タスク |

### 5.2 ベンチマーク性能

| ベンチマーク | スコア | 備考 |
|------------|--------|------|
| ScreenSpot-Pro | 73.5% | グラウンディング |
| MMBench GUI L2 | 91.3% | グラウンディング |
| OSWorld-G | 70.9% | グラウンディング |
| UI-Vision | 49.2% | グラウンディング |
| **AndroidWorld** | **76.7%** | **ナビゲーション (SOTA)** |
| MobileWorld | 41.7% | ナビゲーション |

### 5.3 TrajStep データモデル

```python
TrajStep(
    screenshot=<PIL.Image>,                    # 画面キャプチャ
    accessibility_tree={...},                  # UI階層構造
    prediction="<thinking>...</thinking>...",  # LLM生出力
    action={                                   # パース済みアクション
        "action": "click",
        "coordinate": [0.5, 0.3]
    },
    conclusion="クリック実行完了",              # ステップ結論
    thought="ログインボタンをクリックする",     # 推論過程
    step_index=0,                              # ステップ番号
    agent_type="MAIMobileAgent",               # エージェント種別
    model_name="MAI-UI-8B",                    # モデル名
    screenshot_bytes=b'\x89PNG...',            # バイナリ画像
    structured_action={                        # 構造化アクション
        "action_json": {...}
    }
)
```

### 5.4 TrajMemory データモデル

```python
TrajMemory(
    task_goal="タオバオでTimeless Earth 2026を検索してカートに追加",
    task_id="task_20250129_001",
    steps=[
        TrajStep(...),  # ステップ0
        TrajStep(...),  # ステップ1
        TrajStep(...),  # ステップ2
        ...
    ]
)
```

---

## 6. データ入出力フロー

### 6.1 入力処理パイプライン

```
┌─────────────────────────────────────────────┐
│  ユーザー入力                                │
│  - instruction: str                         │
│  - screenshot: PIL.Image / bytes            │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  画像前処理                                  │
│  - RGB変換: image.convert("RGB")           │
│  - bytes変換: safe_pil_to_bytes()          │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  Base64エンコード                            │
│  - pil_to_base64(image)                    │
│  - data:image/png;base64,{encoded}         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  メッセージ構築                              │
│  - システムプロンプト                        │
│  - ユーザー指示                             │
│  - 画像（Base64）                           │
│  - 履歴コンテキスト（history_n）            │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  LLM API呼び出し (vLLM)                     │
│  - POST /v1/chat/completions               │
│  - model: MAI-UI-8B                        │
│  - messages: [...]                         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  レスポンス受信                              │
│  - response.choices[0].message.content     │
└─────────────────────────────────────────────┘
```

### 6.2 出力処理パイプライン

```
┌─────────────────────────────────────────────┐
│  LLMレスポンス（テキスト）                   │
│  <thinking>...</thinking>                  │
│  <tool_call>{"name": "...", ...}</tool_call>│
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  XMLタグパース                               │
│  - 正規表現マッチング                        │
│  - <thinking> 抽出                         │
│  - <tool_call> 抽出                        │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  JSON解析                                   │
│  - json.loads(tool_call)                   │
│  - name: "mobile_use"                      │
│  - arguments: {...}                        │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  座標正規化                                  │
│  - coordinate: [x/999, y/999]              │
│  - 範囲: [0.0, 1.0]                        │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  TrajStep作成                               │
│  - screenshot, action, thought, etc.       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  TrajMemoryに追加                           │
│  - self.traj_memory.steps.append(step)     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  アクション実行 (外部システム)               │
│  - デバイス操作 (ADB, etc.)                 │
└─────────────────────────────────────────────┘
```

### 6.3 座標変換フロー

```
モデル出力座標 [0-999]
       │
       ▼
正規化 (/ SCALE_FACTOR)
       │
       ▼
正規化座標 [0.0-1.0]
       │
       ▼
絶対座標変換 (* image_width/height)
       │
       ▼
ピクセル座標 [0-width, 0-height]
       │
       ▼
デバイス操作
```

**計算式**:
```python
# モデル出力 → 正規化
normalized_x = model_x / 999
normalized_y = model_y / 999

# 正規化 → ピクセル
pixel_x = normalized_x * image_width
pixel_y = normalized_y * image_height
```

---

## 7. 処理フロー詳細

### 7.1 Grounding Agent 実行フロー

```
┌─────────────────────────────────────────────┐
│  1. エージェント初期化                       │
│     MAIGroundingAgent(                      │
│         llm_base_url,                       │
│         model_name,                         │
│         runtime_conf                        │
│     )                                       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  2. predict() 呼び出し                      │
│     instruction = "メールアイコンをクリック" │
│     image = PIL.Image                       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  3. 画像前処理                              │
│     - RGB変換                              │
│     - Base64エンコード                      │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  4. メッセージ構築                          │
│     - system: MAI_MOBILE_SYS_PROMPT_GROUNDING │
│     - user: instruction + image            │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  5. LLM API呼び出し (最大3回リトライ)       │
│     llm.chat.completions.create(...)       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  6. レスポンスパース                         │
│     parse_grounding_response(prediction)   │
│     → {"thinking": ..., "coordinate": ...} │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  7. 座標正規化                              │
│     [x/999, y/999]                         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  8. 戻り値返却                              │
│     return (prediction, result)            │
└─────────────────────────────────────────────┘
```

### 7.2 Navigation Agent 実行フロー

```
┌─────────────────────────────────────────────┐
│  1. エージェント初期化                       │
│     MAIUINaivigationAgent(                  │
│         llm_base_url,                       │
│         model_name,                         │
│         runtime_conf,                       │
│         tools=[...]  # MCP ツール           │
│     )                                       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  2. タスク実行ループ                        │
│     for step in range(max_steps):          │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  3. predict() 呼び出し                      │
│     instruction = "タスク指示"              │
│     obs = {                                │
│         "screenshot": image,               │
│         "accessibility_tree": tree         │
│     }                                      │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  4. task_goal 設定 (初回のみ)               │
│     self.traj_memory.task_goal = instruction│
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  5. 画像準備                                │
│     _prepare_images(screenshot_bytes)      │
│     → 履歴画像 (history_n-1) + 現在画像    │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  6. メッセージ構築                          │
│     _build_messages(instruction, images)   │
│     - システムプロンプト (MCP ツール含む)   │
│     - ユーザー指示                         │
│     - 履歴画像 + レスポンス                │
│     - 現在画像                             │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  7. LLM API呼び出し (最大3回リトライ)       │
│     llm.chat.completions.create(...)       │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  8. レスポンスパース                         │
│     parse_action_to_structure_output()     │
│     → {"thinking": ..., "action_json": ...}│
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  9. TrajStep 作成・保存                     │
│     step = TrajStep(...)                   │
│     self.traj_memory.steps.append(step)    │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  10. アクション実行 (外部)                  │
│      if action["action"] == "click":       │
│          device.click(coordinate)          │
│      elif action["action"] == "terminate": │
│          break                             │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│  11. 新しいスクリーンショット取得           │
│      screenshot = device.screenshot()      │
└──────────────────┬──────────────────────────┘
                   │
                   ▼ (ループ)
┌─────────────────────────────────────────────┐
│  12. タスク完了                             │
│      save_traj() でデータ保存              │
└─────────────────────────────────────────────┘
```

### 7.3 履歴管理フロー (history_n)

```
history_n = 3 の場合

ステップ0:
  画像: [img0]
  履歴: なし

ステップ1:
  画像: [img0, img1]
  履歴: response0

ステップ2:
  画像: [img0, img1, img2]
  履歴: response0, response1

ステップ3以降:
  画像: [img1, img2, img3]  # 最新3枚のみ
  履歴: response1, response2

メッセージ構成:
  - system: システムプロンプト
  - user: タスク指示
  - user: img1  ← 履歴画像1
  - assistant: response1  ← 履歴レスポンス1
  - user: img2  ← 履歴画像2
  - assistant: response2  ← 履歴レスポンス2
  - user: img3  ← 現在画像
```

### 7.4 エラーハンドリングフロー

```
┌─────────────────────────────────────────────┐
│  LLM API呼び出し                            │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
              ┌─────────┐
              │ 成功？   │
              └────┬────┘
                   │
        ┌──────────┴──────────┐
        │ YES                │ NO
        ▼                    ▼
┌──────────────┐     ┌──────────────────┐
│ レスポンス   │     │ リトライカウンタ │
│ パース       │     │ インクリメント   │
└──────┬───────┘     └─────────┬────────┘
       │                       │
       ▼                       ▼
┌──────────────┐     ┌──────────────────┐
│ 座標正規化   │     │ < 3回？          │
└──────┬───────┘     └─────────┬────────┘
       │                       │
       ▼                ┌──────┴──────┐
┌──────────────┐       │ YES    │ NO │
│ 結果返却     │       ▼        ▼    │
└──────────────┘   再試行   エラー返却│
                                      │
                   return "llm client error"
```

---

## 8. API仕様

### 8.1 vLLM API エンドポイント

#### 基本情報

- **ベースURL**: `http://localhost:8000/v1`
- **互換性**: OpenAI Chat Completions API
- **認証**: `api_key="empty"` (ローカル実行時)

#### エンドポイント

```
POST /v1/chat/completions
```

#### リクエスト仕様

```json
{
    "model": "MAI-UI-8B",
    "messages": [
        {
            "role": "system",
            "content": [
                {"type": "text", "text": "システムプロンプト"}
            ]
        },
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "ユーザー指示"},
                {
                    "type": "image_url",
                    "image_url": {
                        "url": "data:image/png;base64,iVBORw0KG..."
                    }
                }
            ]
        }
    ],
    "max_tokens": 2048,
    "temperature": 0.0,
    "top_p": 1.0,
    "frequency_penalty": 0.0,
    "presence_penalty": 0.0,
    "extra_body": {
        "repetition_penalty": 1.0,
        "top_k": -1
    },
    "seed": 42
}
```

#### レスポンス仕様

```json
{
    "id": "cmpl-xxx",
    "object": "chat.completion",
    "created": 1706745600,
    "model": "MAI-UI-8B",
    "choices": [
        {
            "index": 0,
            "message": {
                "role": "assistant",
                "content": "<thinking>...</thinking>\n<tool_call>...</tool_call>"
            },
            "finish_reason": "stop"
        }
    ],
    "usage": {
        "prompt_tokens": 1500,
        "completion_tokens": 200,
        "total_tokens": 1700
    }
}
```

### 8.2 MAIGroundingAgent API

#### 初期化

```python
from mai_grounding_agent import MAIGroundingAgent

agent = MAIGroundingAgent(
    llm_base_url="http://localhost:8000/v1",
    model_name="MAI-UI-8B",
    runtime_conf={
        "temperature": 0.0,
        "top_k": -1,
        "top_p": 1.0,
        "max_tokens": 2048
    }
)
```

#### 予測

```python
from PIL import Image

instruction = "ログインボタンをクリック"
image = Image.open("screenshot.png")

prediction, result = agent.predict(instruction, image)

# prediction: "<grounding_think>...</grounding_think>\n<answer>...</answer>"
# result: {"thinking": "...", "coordinate": [0.5, 0.3]}
```

### 8.3 MAIUINaivigationAgent API

#### 初期化

```python
from mai_naivigation_agent import MAIUINaivigationAgent

agent = MAIUINaivigationAgent(
    llm_base_url="http://localhost:8000/v1",
    model_name="MAI-UI-8B",
    runtime_conf={
        "history_n": 3,
        "temperature": 0.0,
        "top_k": -1,
        "top_p": 1.0,
        "max_tokens": 2048
    },
    tools=[  # MCP ツール (オプション)
        {
            "name": "get_location",
            "description": "現在地を取得",
            "parameters": {...}
        }
    ]
)
```

#### 予測

```python
instruction = "設定アプリを開いてWi-Fiをオンにする"
obs = {
    "screenshot": screenshot_image,  # PIL.Image or bytes
    "accessibility_tree": {...}      # オプション
}

prediction, action = agent.predict(instruction, obs)

# prediction: "<thinking>...</thinking>\n<tool_call>...</tool_call>"
# action: {"action": "click", "coordinate": [0.5, 0.3]}
```

#### 軌跡保存

```python
# 実行後
traj_data = agent.save_traj()

# traj_data:
# {
#     "task_goal": "...",
#     "task_id": "...",
#     "steps": [
#         {
#             "screenshot_bytes": b'...',
#             "action": {...},
#             "thought": "...",
#             ...
#         },
#         ...
#     ]
# }
```

---

## 9. デプロイメント構成

### 9.1 システム構成図

```
┌────────────────────────────────────────────────────┐
│                   クライアント層                    │
│  - Jupyter Notebook                                │
│  - Python スクリプト                               │
│  - モバイルデバイス (Android)                       │
└──────────────────────┬─────────────────────────────┘
                       │ HTTP/API
                       ▼
┌────────────────────────────────────────────────────┐
│                   API サーバー層                    │
│  - vLLM Server (localhost:8000)                    │
│  - OpenAI互換エンドポイント                         │
└──────────────────────┬─────────────────────────────┘
                       │ 推論
                       ▼
┌────────────────────────────────────────────────────┐
│                   モデル層                          │
│  - MAI-UI-2B/8B/32B/235B                          │
│  - GPU推論 (CUDA)                                  │
│  - Tensor Parallelism対応                          │
└──────────────────────┬─────────────────────────────┘
                       │ デバイス操作
                       ▼
┌────────────────────────────────────────────────────┐
│                デバイス制御層 (外部)                │
│  - ADB (Android Debug Bridge)                     │
│  - デバイスエミュレータ                             │
│  - 実機デバイス                                    │
└────────────────────────────────────────────────────┘
```

### 9.2 vLLM デプロイメント

#### インストール

```bash
pip install vllm>=0.11.0
pip install transformers>=4.57.0
```

#### サーバー起動

```bash
python -m vllm.entrypoints.openai.api_server \
    --model Tongyi-MAI/MAI-UI-8B \
    --served-model-name MAI-UI-8B \
    --host 0.0.0.0 \
    --port 8000 \
    --tensor-parallel-size 1 \
    --trust-remote-code
```

#### マルチGPU構成

```bash
# 4 GPU構成
python -m vllm.entrypoints.openai.api_server \
    --model Tongyi-MAI/MAI-UI-8B \
    --tensor-parallel-size 4 \
    --port 8000
```

### 9.3 デバイス・クラウド協働アーキテクチャ

```
┌─────────────────────────────────────────────┐
│           ユーザータスク                     │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│      タスク複雑度判定エンジン                │
│  - 簡単タスク → デバイス                    │
│  - 複雑タスク → クラウド                    │
│  - センシティブデータ → デバイス            │
└──────────────────┬──────────────────────────┘
                   │
        ┌──────────┴──────────┐
        │                     │
        ▼                     ▼
┌──────────────┐      ┌──────────────┐
│  デバイス実行 │      │  クラウド実行 │
│  (MAI-UI-2B) │      │  (MAI-UI-8B+)│
└──────┬───────┘      └──────┬───────┘
       │                     │
       │   複雑度超過時       │
       └─────────►───────────┘
                委譲
```

**性能改善**:
- オンデバイス性能: +33%
- クラウドAPI呼び出し削減: -40%

---

## 10. 技術スタック

### 10.1 依存関係

```
requirements.txt:
├── Jinja2==3.1.6          # テンプレートエンジン
├── numpy==2.3.5           # 数値演算
├── openai==2.13.0         # OpenAI APIクライアント
└── Pillow==12.0.0         # 画像処理
```

### 10.2 開発環境

| カテゴリ | 技術 | バージョン | 用途 |
|---------|------|-----------|------|
| **言語** | Python | 3.8+ | メイン開発言語 |
| **推論エンジン** | vLLM | ≥0.11.0 | モデル推論サーバー |
| **モデルフレームワーク** | Transformers | ≥4.57.0 | モデルローディング |
| **画像処理** | Pillow | 12.0.0 | 画像変換・処理 |
| **数値演算** | NumPy | 2.3.5 | 配列操作 |
| **LLM API** | OpenAI Python | 2.13.0 | API通信 |
| **テンプレート** | Jinja2 | 3.1.6 | プロンプト生成 |
| **ノートブック** | Jupyter | - | デモ・実験 |

### 10.3 ライセンス構成

| コンポーネント | ライセンス | 用途 |
|--------------|-----------|------|
| MAI-UI | Apache 2.0 | プロジェクト本体 |
| Jinja2 | BSD-3-Clause | テンプレートエンジン |
| NumPy | BSD-3-Clause | 数値計算 |
| OpenAI Client | Apache 2.0 | API統合 |
| Pillow | HPND | 画像処理 |

### 10.4 推奨ハードウェア

#### MAI-UI-2B

- **GPU**: 1x NVIDIA GPU (8GB VRAM)
- **RAM**: 16GB
- **ストレージ**: 10GB

#### MAI-UI-8B

- **GPU**: 1x NVIDIA GPU (24GB VRAM) または 2x GPU (16GB VRAM)
- **RAM**: 32GB
- **ストレージ**: 20GB

#### MAI-UI-32B

- **GPU**: 2x NVIDIA A100 (80GB) または 4x GPU (40GB VRAM)
- **RAM**: 64GB
- **ストレージ**: 80GB

---

## 付録

### A. アクション定義詳細

#### click

```json
{
    "action": "click",
    "coordinate": [0.5, 0.3]  // 正規化座標 [0.0-1.0]
}
```

**用途**: UI要素をタップ

#### long_press

```json
{
    "action": "long_press",
    "coordinate": [0.5, 0.3]
}
```

**用途**: 長押し操作

#### type

```json
{
    "action": "type",
    "text": "検索クエリ"
}
```

**用途**: テキスト入力

#### swipe

```json
{
    "action": "swipe",
    "direction": "up",  // up, down, left, right
    "coordinate": [0.5, 0.5]  // オプション: 特定要素をスワイプ
}
```

**用途**: スクロール操作

#### open

```json
{
    "action": "open",
    "text": "Chrome"
}
```

**用途**: アプリ起動

#### drag

```json
{
    "action": "drag",
    "start_coordinate": [0.3, 0.3],
    "end_coordinate": [0.7, 0.7]
}
```

**用途**: ドラッグ&ドロップ

#### system_button

```json
{
    "action": "system_button",
    "button": "back"  // back, home, menu, enter
}
```

**用途**: システムボタン操作

#### wait

```json
{
    "action": "wait"
}
```

**用途**: 処理待機

#### terminate

```json
{
    "action": "terminate",
    "status": "success"  // success, fail
}
```

**用途**: タスク終了

#### answer

```json
{
    "action": "answer",
    "text": "回答内容"
}
```

**用途**: ユーザーへの回答

#### ask_user

```json
{
    "action": "ask_user",
    "text": "質問内容"
}
```

**用途**: ユーザーへの質問

#### double_click

```json
{
    "action": "double_click",
    "coordinate": [0.5, 0.3]
}
```

**用途**: ダブルタップ

---

### B. エラーコード一覧

| エラー | 説明 | 対処法 |
|--------|------|--------|
| `"llm client error"` | LLM API呼び出し失敗 | APIサーバーの状態確認 |
| `ValueError: Invalid coordinate format` | 座標形式エラー | アクション定義の確認 |
| `ValueError: Invalid JSON in tool_call` | JSON解析エラー | モデル出力の確認 |
| `TypeError: Expected PIL Image or bytes` | 画像型エラー | 入力データ型の確認 |
| Connection Error | API接続エラー | ネットワーク・URL確認 |

---

### C. プロンプトエンジニアリング

#### システムプロンプトのカスタマイズ

```python
CUSTOM_PROMPT = """
あなたはモバイルGUIエージェントです。
[カスタム指示...]

## 出力形式
<thinking>
推論過程
</thinking>
<tool_call>
{"name": "mobile_use", "arguments": {...}}
</tool_call>
"""

# プロンプトを上書き
agent.system_prompt = CUSTOM_PROMPT
```

#### MCP ツールの追加

```python
custom_tools = [
    {
        "name": "weather",
        "description": "天気情報を取得",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string"}
            },
            "required": ["location"]
        }
    }
]

agent = MAIUINaivigationAgent(
    llm_base_url="http://localhost:8000/v1",
    model_name="MAI-UI-8B",
    tools=custom_tools
)
```

---

### D. デバッグ手法

#### メッセージログ出力

```python
messages_print = mask_image_urls_for_logging(messages)
print(f"Messages:\n{messages_print}")
```

#### 軌跡データの可視化

```python
from utils import draw_clicks_on_image

for step in agent.traj_memory.steps:
    if "coordinate" in step.action:
        coord = step.action["coordinate"]
        # 正規化座標 → ピクセル座標
        x = coord[0] * image_width
        y = coord[1] * image_height

        draw_clicks_on_image(
            "screenshot.png",
            (x, y),
            f"output_step_{step.step_index}.png"
        )
```

#### 軌跡データの保存

```python
import json

traj_data = agent.save_traj()

with open("trajectory.json", "w") as f:
    json.dump(traj_data, f, indent=2, default=str)
```

---

### E. 参考文献

1. **MAI-UI Technical Report**: https://arxiv.org/abs/2512.22047
2. **UI-Ins Paper**: https://arxiv.org/abs/2510.20286
3. **MobileWorld Benchmark**: https://arxiv.org/abs/2512.19432
4. **HuggingFace MAI-UI-8B**: https://huggingface.co/Tongyi-MAI/MAI-UI-8B
5. **HuggingFace MAI-UI-2B**: https://huggingface.co/Tongyi-MAI/MAI-UI-2B
6. **プロジェクトWebサイト**: https://tongyi-mai.github.io/MAI-UI/

---

## まとめ

MAI-UIは、以下の特徴を持つ包括的なGUIエージェントフレームワークです：

### 主要な強み

1. **モジュール設計**: 拡張可能な抽象基底クラスベースのアーキテクチャ
2. **マルチスケール対応**: 2B〜235Bの幅広いモデルサイズ
3. **実用性**: デバイス・クラウド協働フレームワーク
4. **拡張性**: MCP ツール統合、カスタムプロンプト対応
5. **SOTA性能**: AndroidWorldで76.7%達成
6. **オープンソース**: Apache 2.0ライセンス

### ユースケース

- **日常生活**: ショッピング、予約、情報検索
- **ナビゲーション**: 経路検索、地図操作
- **クロスアプリ協働**: 複数アプリにまたがるタスク
- **ビジネス**: 会議調整、情報共有

### 今後の展開

- より大規模なモデル（32B, 235B）の公開
- オンライン強化学習の更なる改善
- 新しいベンチマークでの評価
- コミュニティからのフィードバック反映

---

**ドキュメント作成日**: 2025年1月
**バージョン**: 1.0
**作成者**: Claude Code (自動生成)
