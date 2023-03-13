Grimoireユーザガイドです。
現時点ではGrimoireが提供している機能は多くありません。機能追加の希望（バグ報告も）ありましたらページ下部のSNSアカウントへの連絡もしくはGithub Issuesへの追加をお願いします。

## ダウンロード・起動

[releaseページ](https://github.com/i-shinya/grimoire/releases/tag/0.3.0)よりwindows向けのexeファイルをダウンロードしてください。
ただし、現状ソフトウェアに署名を入れていないため（ライセンスが高い・・・）、ダウンロード時に以下のような警告がでます。

![image](https://user-images.githubusercontent.com/31563549/220916414-1c4b0ad9-8a9a-4e7f-b4b1-2cf3ee5b8b64.png)

Grimoireは悪意のあるプログラムを含めていないので気にせず継続をしてください。
（不安な場合は公開しているコードを確認してください）

exeファイルはインストールせずそのまま実行可能ですが、実行時にダウンロード時同様で警告が表示されます。（ライセンスが(ry）

![image](https://user-images.githubusercontent.com/31563549/220917647-e64a40ac-e5d1-4d84-9a88-f17a9b712e8c.png)

「詳細情報」=>「実行」で起動してください。

## 使い方

### イラスト一覧表示

Open Directoryボタンを押しダイアログからAIイラストが格納されているディレクトリを選択してください。

選択するとディレクトリツリーが表示されます。

ディレクトリーツリーのディレクトリを選択するとディレクトリ直下の画像ファイルを一覧に表示します。

※ 直下のみでそのさらに配下のディレクトリ内のものは表示しません。

![version5 0 1_動作確認](https://user-images.githubusercontent.com/31563549/224543792-d50e874e-bafc-4bd7-b416-1ecf6bf3174d.gif)

#### サムネイルサイズ変更

イラスト一覧上部のアイコンをクリックするとサムネイルのサイズを変更できます。

![image](https://user-images.githubusercontent.com/31563549/224543391-f77bba55-db9b-4908-9607-34b079482373.png)

#### 拡大ビュー表示

画像をクリックするとクリップボードに貼り付けます。

![version5 0 1_動作確認_2](https://user-images.githubusercontent.com/31563549/224697194-43d485e0-001a-4965-93a0-21c5ad204284.gif)

### イラスト生成時のプロパティ表示

ディレクトリツリーの画像ファイル名もしくは画像一覧のファイルを選択することで生成時のパラメータを表示できます。

※ 現在はNovelAIとStableDiffusionのみ生成パラメータ表示が可能です。

![version3 0 0_イラスト選択](https://user-images.githubusercontent.com/31563549/220925278-dc1b0977-cad7-474e-8a8d-7e9a17969a89.gif)

### イラスト生成時のプロンプトを元に新しいプロンプト作成

生成パラメータ表示エリアの「Copy to Editor」ボタンをクリックするとエディターエリアに表示されているプロンプトをコピーします。

![version3 0 0_エディターへコピー](https://user-images.githubusercontent.com/31563549/220926617-2be18049-28ea-40f1-8fab-1a8d281ef561.gif)

## エディター

### プロンプト編集

エディターでは以下ショートカットを使用してプロンプトを編集できます。

強調記号はトグルボタンで切り替えできます。

※ 単純な記号の置き換えのみで(xxxx:1.2)のようなStableDiffusion記法にはまだ対応できていません

### エディターショートカット

以下行にカーソルがある状態で機能するショートカット一覧です。

|  ショートカット  |  効果  |
| ---- | ---- |
|  矢印↑  |  一つ上の行にフォーカスを移動する  |
|  矢印↓  |  一つ下の行にフォーカスを移動する  |
|  Ctrl + 矢印↑  |  一つ上行と入れ替える  |
|  Ctrl + 矢印↓  |  一つ下行と入れ替える  |
|  Enter  |  下に行を追加する  |
|  Shift + Enter  |  上に行を追加する  |
|  Ctrl + Delete |  行を削除する  |

### プロンプトをコピーする

以下ショートカットでプロンプトをクリップボードにコピーできます。

|  ショートカット  |  効果  |
| ---- | ---- |
|  Alt + C  |  ポジティブプロンプトをクリップボードにコピーする  |
|  Alt + Shift + C  |  ネガティブプロンプトをクリップボードにコピーする  |

## 右サイドバー

### 子ウィンドウ生成

DeepLとChatGPTを子ウィンドウで開くだけです。適当につかってください。（ログインは自身でお願いします）

![version5 0 1_動作確認_3](https://user-images.githubusercontent.com/31563549/224698299-380fcf16-7feb-4496-8f5d-236d174edb99.gif)

## SNS

Twitter（エンジニア垢）
i-shinya (@ishinya4) https://twitter.com/ishinya4

Twitter（AI垢）
sora (@IT41879213) https://twitter.com/IT41879213

Misskey
sora (@[sora_it@misskey.io](mailto:sora_it@misskey.io)) https://misskey.io/@sora_it


