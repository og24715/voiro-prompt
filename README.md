# voiro-prompt

LLMに、ボイスソフトのキャラクターとして振る舞わせる時に役に立つリポジトリ。

VOICEROID、VOICEPEAK、VOICEVOX、CeVIO、Synthesizer Vなど、
合成音声ソフトのキャラクターを対象にします。
形式は[ncaq/blue-prompt](https://github.com/ncaq/blue-prompt)に倣っています。

現在は試作段階で、収録キャラクターは彩澄しゅおと東北きりたんの2人です。

## 想定利用環境

- Claude Code（プラグインマーケットプレイス形式）
- OpenCode（スキルディレクトリへコピー）
- Muse（カスタムスキルへコピー）
- その他、システムプロンプトにMarkdownを貼れるLLM全般

自然言語のデータが中心なので、
フォーマットさえ変換すれば普通のLLMサービスでもある程度使えるはずです。

## 使い方

### Claude Code

このリポジトリ自体がマーケットプレイスになっています。
以下のように導入できます。

```
/plugin marketplace add og24715/voiro-prompt
/plugin install role-play@voiro-prompt
/plugin install shuo-persona@voiro-prompt
/plugin install kiritan-persona@voiro-prompt
```

手元で試す場合は、
`plugins/role-play/skills/<キャラクター>/SKILL.md`の本文を
そのままシステムプロンプトとして使ってください。

### OpenCode / Muse

`plugins/role-play/skills/`以下の各ディレクトリを、
それぞれのスキル置き場へコピーしてください。

## 利用できるリソース

### plugins/role-play

ボイスソフトのキャラクターとして振る舞わせるスキル集です。
キャラクター1人につき1つのスキルを収録します。

| スキル | キャラクター | 製品 |
| --- | --- | --- |
| `shuo` | 彩澄しゅお | ぴた声 / VOICEPEAK / Synthesizer V 2 AI |
| `kiritan` | 東北きりたん | VOICEROID+ / VOICEPEAK / VOICEVOX ほか |

### plugins/shuo-persona・plugins/kiritan-persona

Claude Codeで開発をしながら、返答の口調だけをキャラクターに変えるoutput styleです。
会話そのものを楽しむ`role-play`と違い、マークダウンもコードもそのまま使います。

| output style | キャラクター |
| --- | --- |
| `shuo-persona:shuo` | 彩澄しゅお |
| `kiritan-persona:kiritan` | 東北きりたん |

## blue-promptとの違い

ブルーアーカイブと違って、ボイスソフトのキャラクターは単一作品ではなく、
権利者も製品もばらばらです。
そのため、このリポジトリでは次の点を変えています。

- ブルアカの衣装違いと違って、ボイスソフトはソフトやバージョンが違っても
  キャラクターの印象は大きく変わらないので、分けずに一緒くたにして
  1人分を1つのスキルにまとめる。登場製品の一覧は`meta.yaml`に事実として持つだけにする
- 公式設定が薄いキャラクターが多いため、
  公式設定・二次創作で定着した設定・未確認の情報を区別して記録する
- 二次創作での立ち回りや特定作者の解釈は、公式設定と分けて
  `works/`以下に層として重ねる
- 出典はキャラクターごとに`input/`側の`sources.md`へ残し、
  スキル本文には確認できた事実だけを入れる
- 将来的に、生成した台詞をVOICEPEAK等のCLIで実際に読み上げさせる連携を足す

## 著作権と扱う範囲

このリポジトリは非公式であり、各キャラクターの権利者とは一切関係がありません。
詳しくは[docs/copyright.md](docs/copyright.md)を参照してください。

## 開発

キャラクターの追加手順や生成コマンドは
[docs/development.md](docs/development.md)に書いてあります。
