```js
casper.getLink(uuid)
```
Created temporary link to file's content.

#### Parameters
1. `String` — uuid returned by `casper.save`. 

#### Returns
`CasperPromise` that resolves with temporary url for the file as a `String`. 
This link can be used via http in any way you like `<img src="url" />` or fetching it as a stream in nodejs.

#### Example
```js
casper.getLink(uuid)
      .then(data => { /* do something with file's temporary  url */ })
```

See [CasperPromise & Events](/Casper-dev/casperjs/wiki/CasperPromise-&-Events) for more detailed explanation on `.on` and `CasperPromise`.