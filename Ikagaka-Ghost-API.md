# Ikagaka Ghost API について

Ikagaka Ghost API は WebBrowser ([HTML5](http://www.w3.org/TR/html5/), [DOM level 4](http://www.w3.org/TR/dom/), [ES6](http://wiki.ecmascript.org/doku.php?id=harmony:specification_drafts) 相当) 環境で伺かのGhostを動かすための API です。

Ikagaka Ghost API は UI スレッドで動作します。[emscripten](https://github.com/kripken/emscripten)を使った栞を利用する場合、 UI スレッドをノンブロッキングに動作させるため、またGCを円滑に行うために[WebWorkers](http://www.w3.org/TR/workers/)の中でemscripten栞を動かし、Ghostクラスは Worker の UI スレッド側のインタフェースとして使うことをお勧めします。。

## Ikagaka Ghost API の使用例
```typescript
var ghost = new Ghost(ghostDir);

ghost.load()
.then((ghost)=>{
  ghost.request(
    "GET SHIORI/3.0\r\n" +
    "ID: OnBoot\r\n" +
    "Sender: embryo\r\n" +
    "Charset: Shift_JIS\r\n" +
    "Reference0: 0\r\n" +
    "\r\n"
  );
});


```

# Ikagaka Ghost API 1.0 (Working Draft)

2015-01-28 時点の仕様草案です。

## Ghost

```typescript
declare class Ghost {
  constructor( directory: { [filePath: string]: ArrayBuffer; } );
  // コンストラクタです。
  // ghost/masterフォルダ直下のdescript.txtのあるディレクトリのファイルを渡してください。

  load(): Promise<Ghost>;
  // Ghost はこのタイミングで栞を load してください。
  // worker で栞を使う場合、このタイミングで directory を transferable として worker に渡してください。

  request( request: requestObject ): Promise<responseObject>;
  // request は SHIORI/3.0 プロトコルの request 文字列です。
  // Promiseの返り値タプルの第一要素は SHIORI/3.0 プロトコルの response 文字列です。

  unload(): Promise<Ghost>;
  // Ghost はこのタイミングで栞を unload してください。
  // worker で栞を使う場合、このタイミングで directory を transferable として UI スレッド側に返却してください。
  // この後、ベースウェアによるディレクトリの保存処理が始まります。
}
```

```typescript
interface requestObject {
}
interface responseObject {
}
```