```js
casper.getLink(uuid)
```
Creates a temporary url that can be used to access file's contents.

#### Parameters
1. `String` — uuid returned by `casper.save`. 

#### Returns
`CasperPromise` that resolves with temporary url for the file as a `String`. 
This link can be used via http in any way you like. For example `<img src={returnedUrl} />` or fetching it as a stream in nodejs.

#### Example
```js
casper.getLink(uuid)
      .then(data => { /* do something with file's temporary  url */ })
```

See [CasperPromise & Events](/Casper-dev/casperjs/wiki/CasperPromise-&-Events) for more detailed explanation on `.on` and `CasperPromise`.

[More examples](https://github.com/Casper-dev/casperjs/tree/master/examples/node-simple)