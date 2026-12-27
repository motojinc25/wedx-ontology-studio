<p align="center"><img src="docs/images/logo.png" width="112" alt="WeDX Ontology Studio のロゴ"></p>

<h1 align="center">WeDX Ontology Studio</h1>

<p align="center">DEXPI仕様のデータモデルを参照して設計した、プロセスプラントエンジニアリング向けオントロジー</p>

<p align="center">
  <a href="https://github.com/motojinc25/wedx-ontology-studio/releases/latest"><b>Windows 版のダウンロード</b></a> &middot;
  <a href="README.md">English</a> &middot;
  <a href="#ライセンス">ライセンス</a> &middot;
  <a href="https://wedx.cc/solutions/ontology-studio/">製品ページ</a>
</p>

WeDX Ontology Studio は、プラント図面（P&ID と PFD。PDF はベクター、スキャン、混在のいずれも可。標準の XML 交換形式は
1.3、1.4、2.0、2.0.1）を **WeDX Process Plant Ontology** に変換します。出力は次のとおりです。

- OWL と SHACL のスキーマ、図面ごとの TriG インスタンス
- 描き直した SVG / PDF の図面
- 2.5D のプラントビュー
- HAZOP ノード

一連の作業を一つの Windows アプリケーションで行い、すべてお使いの PC の中で動きます。ネットワーク接続もアカウントも
要りません。

> **このリポジトリには、Windows アプリケーションのライセンス、利用規約、リリースを置いています。ソースコードは
> ありません。** 現在のバージョン: **0.30.0**（プレビュー）

![図面ペイン: 入力 PDF と描き直した図面を並べて表示し、HAZOP ノードを重ねたところ](docs/images/drawing.png)

## できること

- **図面**: 入力 PDF と描き直した図面を、並べて、重ねて、または差分で表示します。オブジェクトをクリックすると、
  すべての表示で同じものが選ばれます。
- **プラントビュー**: プラントを 2.5D で表示します。機器の形、配管と信号の線、流れの上流と下流のトレース、タグでの
  検索ができます。
- **オントロジー**: 実行結果の RDF を、ナレッジグラフとコードで表示します（インスタンス、コアスキーマ、SHACL
  シェイプ）。SHACL の結果も示します。
- **HAZOP ノード**: スタディのノードを図面の上で決め、実行ごとにメンバーの状態と網羅性を確かめ、HAZOP ワークシート
  向けに書き出します。
- **改善**: スキーマの提案と読み取りの候補を受け入れて、もう一度実行します。
- 画面は日本語と英語です。サンプル図面が四つ入っているので、手元に図面がなくても最初の実行ができます。

![プラントビュー: タンク T4750 から下流へのトレース](docs/images/plant-view.png)

![オントロジーペイン: T4750 のまわりのナレッジグラフ](docs/images/ontology.png)

## ダウンロードとインストール

1. [最新のリリース](https://github.com/motojinc25/wedx-ontology-studio/releases/latest)を開き、
   `WeDXOntologyStudio-0.30.0-win-amd64-setup.exe` と `.sha256` ファイルをダウンロードします。
2. 必要ならファイルを確かめます。
   - PowerShell で `(Get-FileHash .\WeDXOntologyStudio-0.30.0-win-amd64-setup.exe).Hash` を実行し、結果が
     `.sha256` ファイルの最初の語と同じであること。
   - ファイルのデジタル署名が有効であること。
3. インストーラーを実行します。最初のページにプレビュー利用規約とライセンスが出ます。インストールすると、それらに
   同意したことになります。
4. WeDX Ontology Studio を起動して、次の順に操作します。
   1. **ファイル > 新しいワークスペース** で空のフォルダーを選ぶ。
   2. ワークスペースペインの **サンプル** を開き、一つ選ぶ。
   3. **実行** を押す。

動作環境: Windows 10（バージョン 1809 以降）または Windows 11 の 64 ビット（x64）。インストーラーにツールキットが入って
いるので、Python は要りません。

## ライセンス

WeDX Ontology Studio は**ソースコードを公開するオープンソースではありません**。
[PolyForm Noncommercial License 1.0.0](LICENSE) と、別の商用ライセンスで提供しています。

| 利用する人 | 必要なもの |
|---|---|
| 商用の見込みがない個人の学習、研究、実験、趣味で使う個人 | なし（PolyForm Noncommercial 1.0.0 のもとで無料） |
| 慈善団体、教育機関、公的研究機関、環境保護団体、公権力を行使する政府機関 | なし（PolyForm Noncommercial 1.0.0 のもとで無料） |
| 規模を問わず企業（試用や評価を含む） | 商用ライセンス |
| 雇用主、顧客、自分の事業のために使う個人 | 商用ライセンス |
| 公営企業（国や自治体が所有する企業や事業体） | 商用ライセンス |
| このソフトウェアやその出力を製品やサービスに組み込む場合 | 商用ライセンス |

この表は要約です。判断の基準は [LICENSE](LICENSE)、[LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md)、
[NOTICE.md](NOTICE.md) です（いずれも英語）。NOTICE.md には「government institution」をライセンサーがどう読むかを書いて
います。商用ライセンスのお問い合わせは https://motojin.com（日本）または https://wedx.cc のフォームからどうぞ。

プレビューは [TERMS.txt](TERMS.txt) の利用規約で提供しています。アプリケーションとインストーラーは、最初に使う前に
これを表示します。

## 通知

- サードパーティのコンポーネントとそのライセンス: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。インストールした
  プログラムには、全体の表 `third-party-notices.txt` と、ライセンスファイルの `licenses\` も入っています。
- サンプル図面: [ATTRIBUTION.md](ATTRIBUTION.md)
- ロゴは PolyForm の対象外で、すべての権利を留保しています（[docs/images/LICENSE-LOGO.txt](docs/images/LICENSE-LOGO.txt)）。
- DEXPI は DEXPI e.V. の名称です。WeDX は DEXPI e.V. と提携しておらず、その推奨も受けていません。

## 質問と報告

- 不具合やインストーラーの問題: [Issue](https://github.com/motojinc25/wedx-ontology-studio/issues/new/choose) を作成してください。共有して
  よいか分からない図面は添付しないでください。
- セキュリティの問題: [SECURITY.md](SECURITY.md) をご覧ください。
- 商用ライセンス、評価、そのほかのご相談: https://motojin.com（日本）または https://wedx.cc のフォーム。

Copyright (c) 2026 Motojin Investment, Inc. dba WeDX Digital Twins Solutions (https://wedx.cc).
