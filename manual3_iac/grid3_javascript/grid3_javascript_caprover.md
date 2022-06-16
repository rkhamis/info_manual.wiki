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

<a name="user-content-deploying-caprover-leader-node"></a>
<a name="deploying-caprover-leader-node"></a>
## Deploying Caprover Leader Node

<a name="user-content-deploying-caprover-leader-node-example-code"></a>
<a name="deploying-caprover-leader-node-example-code"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/caprover_leader.ts



<a name="user-content-deploying-caprover-leader-node-detailed-explanation"></a>
<a name="deploying-caprover-leader-node-detailed-explanation"></a>
### Detailed explanation

So this deployment is almost similiar to what we have in the [vm deployment section](grid3_javascript_vm). We only have different environment variables


<a name="user-content-deploying-caprover-leader-node-detailed-explanation-env-variables-in-leader-node"></a>
<a name="deploying-caprover-leader-node-detailed-explanation-env-variables-in-leader-node"></a>
###### Env. variables in Leader Node
- PUBLIC_KEY: Your public IP to be able to access the VM.
- SWM_NODE_MODE: Caprover Node type which must be `leader` as we are deploying a leader node.
- CAPROVER_ROOT_DOMAIN: The domain which you we will use to bind the deployed VM.
- DEFAULT_PASSWORD: Caprover default password you want to deploy with.


For further details about Leader node deployment please [check](https://github.com/freeflowuniverse/freeflow_caprover#a-leader-node-deploymentsetup)


<a name="user-content-deploying-caprover-worker-node"></a>
<a name="deploying-caprover-worker-node"></a>
## Deploying Caprover Worker Node

<a name="user-content-deploying-caprover-worker-node-example-code-1"></a>
<a name="deploying-caprover-worker-node-example-code-1"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/caprover_worker.ts


Before worker node deployment:
 - Get token from the leader node
 - Get leader node public IP

  For futher inforamtion please [check](https://github.com/freeflowuniverse/freeflow_caprover#step-4-access-the-captain-dashboard)


to deploy a worker Node it has the same details as a leader node regarding the deployment details except environment variables.

<a name="user-content-deploying-caprover-worker-node-example-code-1-env-variables-in-worker-node"></a>
<a name="deploying-caprover-worker-node-example-code-1-env-variables-in-worker-node"></a>
###### Env. variables in worker Node
- PUBLIC_KEY: Your public IP to be able to access the VM.
- SWM_NODE_MODE: Caprover Node type which must be `worker` as we are deploying a worker node.
- SWMTKN: Token generated on the leader node to allow the worker node to join the docker swarm network 
- LEADER_PUBLIC_IP: Leader node public IP.
