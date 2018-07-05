```js
casper.delete(uuid)
```
Deletes the file from the casper network.

#### Parameters
1. `String` — uuid returned by `casper.save`. 

#### Returns
`CasperPromise` that resolves when file is deleted.

#### Example
```js
casper.delete(uuid)
      .then(() => console.log(uuid, 'was deleted'))
```

See [CasperPromise & Events](/Casper-dev/casperjs/wiki/CasperPromise-&-Events) for more detailed explanation on `.on` and `CasperPromise`.

[More examples](https://github.com/Casper-dev/casperjs/tree/master/examples/node-simple)