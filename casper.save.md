```js
casper.save(file [, uuid])
```

Creates new file if no uuid was passed. <br />
Overwrites the file if uuid was passed.

#### Parameters
##### Node
1. `stream.Readable | Buffer` — file to save. <br />
2. `String` — uuid returned by previous save. 
##### Browser
1. `File | Blob` — file to save. <br />
2. `String` — uuid returned by previous save. 

#### Returns
`CasperPromise` that resolves with file's uuid as a `String`. <br />
See [CasperPromise & Events](/Casper-dev/casperjs/wiki/CasperPromise-&-Events) for more detailed explanation on `.on` and `CasperPromise`.

#### Example
```js
casper.save(file)
      .on('progress', event => console.log('save progress', event))
      .then(uuid => console.log('uploaded as', uuid)
```

[More examples](https://github.com/Casper-dev/casperjs/tree/master/examples/node-simple)