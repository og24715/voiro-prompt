# 開発

## 生成

スキルの`SKILL.md`は、`input/`以下の入力から生成します。

```console
python3 tools/build.py          # 生成する
python3 tools/build.py --check  # 生成物が最新か確認するだけ
```

生成スクリプトはPython標準ライブラリだけを使います。
テンプレートのプレースホルダ（`{{caller}}`、`{{character}}`、`{{works}}`、`{{quotes}}`）が
不足していたり、未知のプレースホルダが残っていたりする場合は、
黙って欠落させずにエラーで止まります。

## キャラクターの追加手順

1. `input/role-play/skills/<slug>/`を作る。
   slugは原則として名前のみのローマ字。
   同名が衝突する場合は名字や製品名を前置する
2. `character.md`を書く。
   フロントマターに`name`、`description`、`caller`を持ち、
   本文に性格・関係性・口調・呼称を書く
3. `sources.md`を書く。
   本文に書いた事実の出典と確認状況を残す。
   公式に確認できない情報は本文へ入れず、こちらに未確認として残す
4. `meta.yaml`を書く。
   権利者、担当声優、製品、読み上げソフトでの話者名と感情パラメータなど、
   機械可読にしておきたい情報を置く
5. 代表的な発言があれば`quote/`以下に置く。
   公式のサンプル台詞から短い例だけを引き、出典を`sources.md`に残す
6. 特定作者の解釈を入れる場合は`works/<作者名>.md`を書く。
   公式設定ではないことを明記し、台詞を転載せず傾向の要約に留め、
   根拠にした作品を`sources.md`に残す
7. `python3 tools/build.py`で生成し、生成物も一緒にコミットする

## 読み上げ連携メモ

VOICEPEAKのCLIは、インストール先ディレクトリをカレントにして実行すること。
別のディレクトリから実行すると、辞書ファイル（`dic/`以下）が見つからずに失敗する
（2026-12-21、彩澄しゅおで確認）。

```console
cd ~/.local/opt/voicepeak
./voicepeak -s "こんにちは、しゅおです。" -n "Asumi Shuo" -e fun=60 -o /path/to/out.wav
```

話者名と感情パラメータは、各キャラクターの`meta.yaml`に記録してある。

### Macで読み上げる

2026-12-29に、しゅおとVOICEVOXの東北きりたんで合成を確認。

VOICEPEAKはアプリの中の実行ファイルを呼ぶ。
カレントディレクトリはどこでもよい。

```console
/Applications/voicepeak.app/Contents/MacOS/voicepeak -s "こんにちは、しゅおです。" -n "Asumi Shuo" -e fun=60 -o /tmp/shuo.wav
afplay /tmp/shuo.wav
```

1回に渡せるのは140字まで。超えると合成せずにエラーになるので、文を分けて呼ぶ。

VOICEVOXはアプリにエンジンが入っているので、別に用意しなくてよい。
使う時だけエンジンを起動し、終わったら`Ctrl+C`で止める。

```console
/Applications/VOICEVOX.app/Contents/Resources/vv-engine/run --host 127.0.0.1 --port 50021
```

別のターミナルから合成して再生する。

```console
curl -s -X POST -G http://127.0.0.1:50021/audio_query --data-urlencode "text=こんにちは、きりたんです。" -d speaker=108 -o /tmp/query.json
curl -s -X POST -H "Content-Type: application/json" -d @/tmp/query.json "http://127.0.0.1:50021/synthesis?speaker=108" -o /tmp/kiritan.wav
afplay /tmp/kiritan.wav
```

## 書き方の約束

- 公式設定・二次創作設定・未確認情報を混ぜない
- 口調の要約だけに頼らず、代表的な発言の実例を添える。
  要約は目立つ特徴だけを強めてしまうため
- 未成年の設定があるキャラクターは、年齢相応の日常会話の範囲で演じさせる。
  恋愛・性的な話題に乗る指示は書かない
- 生成物の`SKILL.md`を直接編集しない。入力側を直して再生成する

### VOICEVOXエンジン（東北きりたん用）

掛け合いの相手役にVOICEVOXの東北きりたんを使う場合のメモ。
エディタは入れず、エンジンだけを`~/.local/opt/voicevox-engine/linux-cpu-x64/`に置く
（0.26.2、展開後約2.2GB、2026-12-21にomoikaneへ導入・合成確認済み）。

起動はエンジンのディレクトリで`./run --host 127.0.0.1 --port 50021`。
APIは`http://127.0.0.1:50021`で、東北きりたん（ノーマル）のspeaker IDは108。
合成は`POST /audio_query?text=...&speaker=108`の結果を
`POST /synthesis?speaker=108`へ渡す。
常駐はさせず、使う時だけ起動して終わったら止める。

音声を使う時は「VOICEVOX:東北きりたん」のクレジット表記が必要。
