<a name="user-content-client-configurations"></a>
<a name="client-configurations"></a>
## client configurations

grid 3 client supports communication over RMB `MessageBusClient` or HTTP `HTTPMessageBusClient` using one of the deployed grid3 proxies.


```typescript
import fs from "fs";
import path from "path";
import { GridClient } from "../src/client";

import { MessageBusClientInterface } from "ts-rmb-client-base";
import { HTTPMessageBusClient } from "ts-rmb-http-client";
import { MessageBusClient } from "ts-rmb-redis-client";

```

So according to your scenario you choose the communication method

<a name="user-content-example-configuration-object"></a>
<a name="example-configuration-object"></a>
## example configuration object

```json
{
    "network": "dev",
    "mnemonic": "",
    "rmb_proxy": true,
    "storeSecret": "secret"
}
```

So all configurations that is needed are
- network: `dev` for devnet, `test` for testnet
- mnemonics
- rmb_proxy: to use the https RMB proxy to reduce the dependencies on having `redis` and `yggrassil` on the same host, and also to be usable too from the browser if needed.

<a name="user-content-creating-a-client"></a>
<a name="creating-a-client"></a>
## creating a client

```typescript
async function getClient(): Promise<GridClient> {
    let rmb: MessageBusClientInterface;
    if (config.rmb_proxy) {
        rmb = new HTTPMessageBusClient(0, "");
    } else {
        rmb = new MessageBusClient();
    }
    const gridClient = new GridClient(config.network, config.mnemonic, config.storeSecret, rmb, "", BackendStorageType.auto, KeypairType.sr25519);
    await gridClient.connect();
    return gridClient;
}
```
The grid client requires a communication transport, the availlable options are `MessageBusClient` that works over the RMB, and `HTTPMessageBusClient` using relay proxies 

> HTTPMessageBusClient is very highlevel, and allows easier integration with many languages because it's http based, also it enables the whole space of web applications. It's safe to assume that we will be using it from now on.

- communication transport: RMB or over RMB proxy via HTTP
- network: `dev` for devnet, `test` for testnet
- mnemonics: used for signing the requests.
- storeSecret: used to encrypt data while storing in backeds
- BackendStorage : can be `auto` which willl automatically adapt if running in node environment to use `filesystem backend` or the browser enviornment to use `localstorage backend`. Also you can set it to `kvstore` to use the tfchain keyvalue store module.
- keypairType: is defaulted to `sr25519`, most likely you will never need to change it. `ed25519` is supported too.



> Note: The choice of the node is completely up to the user at this point. They need to do the capacity planning. Check [Exploring Capacity](explorer_home) to know which nodes fits your deployment criteria.

Check the document for [capacity planning using code](grid3_javascript_capacity_planning) if you want to automate it
> Note: this feature is still experimental

<a name="user-content-deploying-zdb"></a>
<a name="deploying-zdb"></a>
## Deploying ZDB

<a name="user-content-deploying-zdb-example-code"></a>
<a name="deploying-zdb-example-code"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/zdb.ts


<a name="user-content-deploying-zdb-detailed-explanation"></a>
<a name="deploying-zdb-detailed-explanation"></a>
### Detailed explanation

<a name="user-content-deploying-zdb-detailed-explanation-getting-the-client"></a>
<a name="deploying-zdb-detailed-explanation-getting-the-client"></a>
#### Getting the client

```typescript
const grid3 = getClient();
```

<a name="user-content-deploying-zdb-detailed-explanation-building-the-model"></a>
<a name="deploying-zdb-detailed-explanation-building-the-model"></a>
#### Building the model

```typescript
// create zdb object
const zdb = new ZDBModel();
zdb.name = "hamada";
zdb.node_id = 16;
zdb.mode = ZdbModes.user;
zdb.disk_size = 9;
zdb.publicNamespace = false;
zdb.password = "testzdb";
```

Here we define a `ZDB model` and setting the relevant properties e.g 
- name
- node_id : where to deploy on
- mode: `user` or `seq`
- disk_size: disk size in GB
- publicNamespace: a public namespace can be read-only if a password is set
- password: namespace password


<a name="user-content-deploying-zdb-detailed-explanation-preparing-zdbs-collection"></a>
<a name="deploying-zdb-detailed-explanation-preparing-zdbs-collection"></a>
#### preparing ZDBs collection
```typescript
// create zdbs object
const zdbs = new ZDBSModel();
zdbs.name = "tttzdbs";
zdbs.zdbs = [zdb];
zdbs.metadata = '{"test": "test"}';

```
you can attach multiple ZDBs into the collection nand send it for deployment



<a name="user-content-deploying-zdb-detailed-explanation-deployment"></a>
<a name="deploying-zdb-detailed-explanation-deployment"></a>
#### Deployment


```typescript
const res = await grid3.zdbs.deploy(zdbs);
log(res);
```


<a name="user-content-deploying-zdb-detailed-explanation-getting-deployment-information"></a>
<a name="deploying-zdb-detailed-explanation-getting-deployment-information"></a>
#### Getting Deployment information

`getObj` gives detailed information about the workload.

```typescript
// get the deployment
const l = await grid3.zdbs.getObj(zdbs.name);
log(l);
```


<a name="user-content-deploying-zdb-detailed-explanation-deleting-a-deployment"></a>
<a name="deploying-zdb-detailed-explanation-deleting-a-deployment"></a>
#### Deleting a deployment

`.delete` method helps cancelling the relevant contracts related to that ZDBs deployment

```typescript
// delete
const d = await grid3.zdbs.delete({ name: zdbs.name });
log(d);
```

