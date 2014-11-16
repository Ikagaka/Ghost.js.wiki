# Ghost.js

Ghost.jsはghost/master/ディレクトリの中から栞を特定し、JS化されている栞ならば起動します。

## new Ghost(directory: { [filePath: string]: JSZipObject; }):Ghost

### ghost.descript: { [key: string]: string; }

### ghost.directory: { [filePath: string]: JSZipObject; }

## Ghost#load(callback: (error: Error|null) => void): void

## Ghost#request(request: string, callback: (error: Error|null, response: string) => void): void

## Ghost#unload(callback: (error: Error|null) => void): void

