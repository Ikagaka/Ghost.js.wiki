# Ghost.js

Ghost.jsはghost/master/ディレクトリの中から栞を特定し、JS化されている栞ならば起動します。

```html
<script src="./node_modules/ikagaka.nar.js/node_modules/encoding-japanese/encoding.js"></script>
<script src="./node_modules/ikagaka.nar.js/vender/jszip.min.js"></script>
<script src="./node_modules/ikagaka.nar.js/vender/XHRProxy.min.js"></script>
<script src="./node_modules/ikagaka.nar.js/vender/WMDescript.js"></script>
<script src="./node_modules/ikagaka.nar.js/Nar.js"></script>
<script src="./Ghost.js"></script>
```

## new Ghost(directory: { [filePath: string]: JSZipObject; }): GhostObject

### GhostObject.descript: { [key: string]: string; }

### GhostObject.directory: { [filePath: string]: JSZipObject; }

## Ghost#load(callback: (error: Error|null) => void): void
栞をロードします。

## Ghost#request(request: string, callback: (error: Error|null, response: string) => void): void
栞にSHIORIリクエストを投げます。

## Ghost#unload(callback: (error: Error|null) => void): void
栞をアンロードします。
