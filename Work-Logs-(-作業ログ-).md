開発中のメモや学んだこと、気づいたことを書いていきます。

#### 2019.06.09.Sun
##### index.tsで、`DrumSet`クラスに`Audio`クラスをセットしてるけど、`DrumSet`クラス内に隠蔽すべきでは？
- `DrumSet`クラス内に移した

#### 2019.06.08.Sat
##### 各ドラムの音源をどうするか？
- フリー音源を使うのが楽だけど、Githubにアップロードしていいのか、とかが不安。
- Logic Pro X で、ドラム音１つのトラックを作ってWavファイルで書き出して用意していく。
- 将来的には、ドラムキットを複数パターンを用意していきたい。

##### `AudioContext`は、ユーザー操作時にしか生成できない
- [自動再生ポリシーの変更](https://developers.google.com/web/updates/2017/09/autoplay-policy-changes#best-practices)

##### Web Audio API で使う音源は、再生するたびに音源をダウンロードしてこないといけないのか？
- 音源データ(`AudioBuffer`)はメモリ上に保持される。
- `AudioBufferSourceNode`は、１回しか再生(`start()`)できない。
    - 再生するたびにインスタンスを作る必要がある。
    - 参考情報
        - [MDN Audio​Buffer​Source​Node](https://developer.mozilla.org/ja/docs/Web/API/AudioBufferSourceNode)

##### 最初からTypeScriptで書くべき
- とりあえずドラム音を再生できるまでは、JSでいいかと思って進めてた。
- 関数が３つ以上になった時点で、型が欲しくなった。
- 導入方法も慣れてきたし、これからは最初からTypeScriptを使う
    - `yarn add -D webpack webpack-cli typescript ts-loader`
    - tsconfig.json
    - webpack.config.js