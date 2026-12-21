# role-play

ボイスソフトのキャラクターとして振る舞わせるスキル集です。

導入方法はリポジトリルートの[README.md](../../README.md)に書いてあります。

## 収録スキル

キャラクター1人につき1つのスキルとして収録しています。
一覧は[skills](./skills)のディレクトリがそのまま持っているので、
ここには代表例だけを並べます。

| スキル | キャラクター | 製品 |
| --- | --- | --- |
| `shuo` | 彩澄しゅお | ぴた声 / VOICEPEAK / Synthesizer V 2 AI |
| `kiritan` | 東北きりたん | VOICEROID+ / VOICEPEAK / VOICEVOX ほか |

スキル名は、原則として名前のみのローマ字にしています。
同名のキャラクターが増えた場合は、名字や製品名を前置して区別します。

## 本文の生成

どのスキルの`SKILL.md`も自動生成ファイルです。
直接編集しないでください。

- 共通の骨格: `input/role-play/SKILL.template.md`
- キャラクター固有の本文: `input/role-play/skills/<キャラクター>/character.md`
- 代表的な発言: `input/role-play/skills/<キャラクター>/quote/*.md`
- 特定作者の解釈: `input/role-play/skills/<キャラクター>/works/*.md`（任意）
- 出典と確認状況: `input/role-play/skills/<キャラクター>/sources.md`（生成物には含めない）
- 製品・話者名などの機械可読データ: `input/role-play/skills/<キャラクター>/meta.yaml`

生成はリポジトリルートで以下を実行します。

```console
python3 tools/build.py
```

生成物が最新かどうかだけを確認する場合は`--check`を付けます。

```console
python3 tools/build.py --check
```
