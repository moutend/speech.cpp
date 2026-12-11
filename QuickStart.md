# QuickStart: Irodori-TTS v5 Small で音声合成する

このリポジトリをビルドし、`irodori-tts-v5`（Aratako/Irodori-TTS-v5-Small）で日本語の音声を合成する手順です。
macOS（Apple silicon、Metal）で確認しています。オプションの詳細は
[docs/models/irodori-tts.md](docs/models/irodori-tts.md) と [docs/cli.md](docs/cli.md) にあります。

## 1. ビルドする

CMake 3.20 以降と C++17 コンパイラが必要です。ggml はサブモジュールです。

```sh
git submodule update --init --recursive
cmake -B build
cmake --build build --config Release -j 8 --target speech-cli
```

`cmake` が入っていない場合は、`brew install cmake` で入れるか、uv があれば `cmake` を `uvx cmake` に置き換えます。

```sh
uvx cmake -B build
uvx cmake --build build --config Release -j 8 --target speech-cli
```

実行ファイルは `build/speech` です。

```sh
./build/speech --version
```

## 2. モデルを取得する

モデルは名前で指定すると、初回の利用時に Hugging Face から取得され、SHA-256 が確認されます。
`irodori-tts-v5` は Q8_0 の 1.66 GB で、`~/Library/Caches/speech.cpp/models` に置かれます。
先に取得しておく場合は次のとおりです。

```sh
./build/speech pull irodori-tts-v5
```

```sh
./build/speech models
```

## 3. 合成する

基本形は `speech tts MODEL --voice VOICE -o 出力.wav "テキスト"` です。`--voice` は必須で、
参照音声を使わないときは `none` を指定します。出力は 48 kHz、16 bit、モノラルの WAVE です。

```sh
mkdir -p wav
./build/speech tts irodori-tts-v5 --voice none -o wav/hello.wav "[calm, measured narration]こんにちは。今日はいい天気ですね。"
```

```sh
afplay wav/hello.wav
```

GPU での初回実行は、シェーダーのコンパイルのぶん時間がかかることがあります。

### タグ

v5 はテキスト中のタグで話し方を指示します。タグのないテキストは平板に読まれやすいので、
先頭に 1 つ付けるだけでも変わります。

- 自由タグ: 角括弧の中に短い英語で書きます。`[cheerful, animated]`、`[soft breathy giggle]`、`[pause]` など。
- 範囲タグ: 対象の語句を囲みます。`<whisper>`、`<emphasis>`、`<soft>`、`<fast>`、`<slow>`、`<stress>`、
  `<forceful>`。それぞれ `</whisper>` のように閉じます。

```sh
./build/speech tts irodori-tts-v5 --voice none -o wav/whisper.wav "[soft, intimate]ねえ、聞いて。<whisper>ここだけの話なんだけど、</whisper>明日、サプライズパーティーをするんだ。"
```

タグの効き方はシードによって変わります。弱いときは `--cfg-scale-tag 8` のように大きくします（既定は 5）。

### 声と話し方を言葉で指定する

- `--voice-caption`: 声そのものの説明です。`--voice none` のときだけ使えます。
- `--instructions`: 話し方の説明です。どの声でも使えます。

```sh
./build/speech tts irodori-tts-v5 --voice none --voice-caption "落ち着いた低い声の中年男性" --instructions "穏やかに、ゆっくりと" -o wav/calm.wav "[calm, measured narration]明日の東京は晴れです。"
```

### 参照音声の声で話す

参照の WAVE ファイル（合計 120 秒まで）から声ファイルを一度作り、`--add-voice` で名前を付けて使います。
参照を使うリクエストでは `--voice-caption` は使えません。

```sh
./build/speech voice irodori-tts-v5 me.wav me.voice.gguf
```

```sh
./build/speech tts irodori-tts-v5 --add-voice me=me.voice.gguf --voice me -o wav/me.wav "[calm, measured narration]明日の東京は晴れです。"
```

### 続きを話す

既存の録音とその文面を渡すと、同じ声と話し方で続きを話します。音声と文面は必ず対で渡します。

```sh
./build/speech tts irodori-tts-v5 --voice none --original-audio wav/calm.wav --original-text "明日の東京は晴れです。" -o wav/next.wav "[calm, measured narration]夜には雨が降るでしょう。"
```

### 長い文章

v5 は段落を 1 回のリクエストで話します（1 パスで 59 秒まで、それを超えると 30 秒以内の部分に分かれます）。
テキストを引数に書かなければ、標準入力の 1 行を 1 つのテキストとして読み、1 つの WAVE にまとめます。

```sh
./build/speech tts irodori-tts-v5 --voice none --voice-caption "落ち着いた声の女性ナレーター" -o wav/story.wav < story.txt
```

## 4. よく使うオプション

| オプション | 既定値 | 意味 |
|---|---|---|
| `--seed N` | 毎回抽選 | 同じシードは同じ音声になります。`-v` を付けると使われたシードが表示されます |
| `--steps N` | 40 | サンプリングのステップ数。減らすと速くなります |
| `--speed X` | 1 | 0.25 から 4。大きいほど速く話します |
| `--seconds X` | なし | 0.5 から 60。長さを予測せずに固定します |
| `--cfg-scale-tag X` | 5 | タグの効きの強さ |
| `--device NAME` | `auto` | `gpu`、`cpu`、または `speech devices` が示す名前 |
| `-v` | | モデル、シード、RTFx、最初の音声までの時間を表示します |

モデルが受け付けるオプションと範囲の一覧は次で確認できます。

```sh
./build/speech info irodori-tts-v5
```

## 5. ほかのモデル

- `irodori-tts-v5-mf`: v5 を 4 ステップで合成する高速版です。`--voice-caption` は使えないので、参照音声か声ファイルを
  指定します。
- `irodori-tts-v5:q4_k` のように `名前:タイプ` で別の量子化を取得できます（`f16`、`q8_0`、`q6_k`、`q5_k`、`q4_k`）。

## 6. このリポジトリの `wav/` にあるサンプル

すべて `irodori-tts-v5`（Q8_0）、`--voice none` で生成しました。

| ファイル | シード | 追加オプション | テキスト |
|---|---|---|---|
| `01-greeting.wav` | 1 | なし | `[calm, measured narration]こんにちは。今日はいい天気ですね。` |
| `02-cheerful-female.wav` | 2 | `--voice-caption "明るく元気な若い女性の声" --instructions "明るく元気な話し方"` | `[cheerful, animated]おはようございます！今日も一日、よろしくお願いします。` |
| `03-calm-male.wav` | 3 | `--voice-caption "落ち着いた低い声の中年男性" --instructions "穏やかに、ゆっくりと"` | `[calm, measured narration]明日の東京は晴れです。午後は少し暑くなりそうですので、水分補給を忘れないでください。` |
| `04-whisper.wav` | 4 | `--voice-caption "やわらかい声の若い女性"` | `[soft, intimate]ねえ、聞いて。<whisper>ここだけの話なんだけど、</whisper>明日、サプライズパーティーをするんだ。` |
| `05-emphasis.wav` | 5 | `--voice-caption "はきはきした声の若い男性"` | `[energetic announcement]本日のおすすめは、<emphasis>焼きたてのクロワッサン</emphasis>です。[pause]<slow>数に限りがありますので、お早めにどうぞ。</slow>` |
| `06-paragraph.wav` | 6 | `--voice-caption "落ち着いた声の女性ナレーター" --instructions "物語を読み聞かせるように"` | `[gentle storytelling]むかしむかし、山のふもとの小さな村に、一匹の猫が住んでいました。猫は毎朝、日の出とともに目を覚まし、村じゅうを散歩するのが日課でした。ある日、猫は川のほとりで、きらきら光る不思議な石を見つけました。` |
| `07-continue-03.wav` | 7 | `--original-audio wav/03-calm-male.wav --original-text "（03 のテキスト）"` | `[calm, measured narration]夜には雲が広がり、ところによって雨が降るでしょう。` |

## 片づけ

```sh
./build/speech rm irodori-tts-v5
```
