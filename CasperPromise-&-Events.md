Casper extends native JS [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises) with an event system, to keep things simple for simple use cases and support new language features like async\await.
Events are mostly useful for tracking progress.

#### Table of contentes
- [progress](#progress)
  * [Description](#description)
  * [Callback args](#callback-args)
  * [Example](#example)
- [sc-connected](#sc-connected)
  * [Description](#description-1)
  * [Callback args](#callback-args-1)
  * [Example](#example-1)
- [node-found](#node-found)
  * [Description](#description-2)
  * [Callback args](#callback-args-2)
  * [Example](#example-2)
- [Usage & Caveats](#usage---caveats)

#### progress
##### Description
Fires each time chunk of data was uploaded \ downloaded. <br />
This event is only available for `casper.save` and `casper.getFile`. 

##### Callback args
1. `Nubmer` Indication of how much data was transferred on a scale from 0 (nothing) to 1 (whole file, which means that operation was completed)

##### Example
```js
casper.getFile(uuid)
      .on('progress', done => console.log('download progress', done))
```

#### sc-connected
##### Description
Fires when web3 has received the response from the smart contract. Only fires once. <br />
This event is available for all methods. 

##### Callback args
none

##### Example
```js
casper.save(new Buffer.from('something'))
      .on('sc-connected', () => console.log('got necessary data from smart contract'))
```

#### node-found
##### Description
Fires when some node has responded to the request, can fire multiple times. Last result has node on which operation has completed successfully. <br />
This event is available for all methods.

##### Callback args
1. `String` Node's ip address.

##### Example
```js
casper.save(new Buffer.from('something'))
      .on('node-found', ip => console.log('uploading to', ip))
```

#### Usage & Caveats
Events can be chained, but `.on` should be called on initial promise.
```js
// this works
casper.getFile(uuid)
      .on('node-found', ip => console.log('uploading to', ip))
      .on('progress', done => console.log('download progress', done))
      .then(() => console.log('done'))


// this works
const getPromise = casper.getFile(uuid)
getPromise.then(() => console.log('done'))
getPromise
      .on('node-found', ip => console.log('uploading to', ip))
      .on('progress', done => console.log('download progress', done))


// this works
const get = async () => {
   const file = await casper.getFile(uuid)
                            .on('progress', done => console.log('download progress', done))
   return file
}

// this doesn't
casper.getFile(uuid).then(() => console.log('done'))
                    .on('progress', done => console.log('download progress', done))
```
Currently upload progress is unsupported for Buffers in Nodejs 