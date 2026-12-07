<table>
  <tr>
    <td>
      <p align="center"><b>⚠️ PLEASE READ ⚠️</b></p>
      <p align="center">
        This package has been migrated to the
        <a href="https://github.com/MetaMask/providers"><code>providers</code></a>
        repository (specifically the `StreamProvider` export), and this repository has been archived. Please note that all
        future development and feature releases will take place in the
        <a href="https://github.com/MetaMask/providers"><code>providers</code></a>
        repository.
      </p>
    </td>
  </tr>
</table>

### web3-stream-provider

Utility for creating an Ethereum web3 provider that forwards payloads through a stream.
Only works for **async** payloads.


For connecting to a remote eth rpc handler
```js
const StreamProvider = require('web3-stream-provider')

var streamProvider = new StreamProvider()
var web3 = new Web3(streamProvider)

streamProvider.pipe(remoteRpcHandler).pipe(streamProvider)
```


For handling incoming rpc payloads
```js
const handleRequestsFromStream = require('web3-stream-provider/handler')

handleRequestsFromStream(remoteStream, provider, /* optional */ onRequest, onResponse)

function onRequest(request){
  // can modify the request if needed
  console.log(arguments)
}

function onResponse(err, request, response){
  console.log(arguments)
}
```
