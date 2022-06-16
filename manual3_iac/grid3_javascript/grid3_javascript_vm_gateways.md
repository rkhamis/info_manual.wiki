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

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix"></a>
## Deploying a VM and exposing it over a Gateway Prefix

After the [deployment of a VM](grid3_javascript_vm), now it's time to expose it to the world 

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix-example-code"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix-example-code"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/name_gateway.ts


<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation"></a>
### Detailed explanation

```javascript
const gw = new GatewayNameModel();
gw.name = "ayoubtest";
gw.node_id = 1;
gw.tls_passthrough = false;
gw.backends = ["http://185.206.122.35:8000"];
```


- we created a gateway name model and gave it a `name` -that's why it's called GatewayName- `ayoubtest` to be deployed on gateway node `1` to end up with a domain `ayoubtest.ghent01.devnet.grid.tf`, 
- we create a proxy for the gateway to send the traffic coming to `example2.ghent01.devnet.grid.tf` to the backend  `http://185.206.122.35`, we say `tls_passthrough is false` to let the gateway terminate the traffic, if you replace it with `true` your backend service needs to be able to do the TLS termination

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-deploying"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-deploying"></a>
#### deploying

```typescript
// deploy
const res = await grid3.gateway.deploy_name(gw);
log(res);
```
this deploys `GatewayName` on the grid

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-getting-deployment-object"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-getting-deployment-object"></a>
#### getting deployment object

```typescript
const l = await grid3.gateway.getObj(gw.name);
log(l);
```
getting the deployment information can be done using `getObj`

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-deletion"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-prefix-detailed-explanation-deletion"></a>
#### deletion

```typescript
const d = await grid3.gateway.delete_name({ name: gw.name });
log(d);
```

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain"></a>
## Deploying a VM and exposing it over a Gateway using a Full domain

After the [deployment of a VM](grid3_javascript_vm), now it's time to expose it to the world 

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-example-code-1"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-example-code-1"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/fqdn_gateway.ts


<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1"></a>
### Detailed explanation

```typescript
const gw = new GatewayFQDNModel();
gw.name = "applyFQDN";
gw.node_id = 1;
gw.fqdn = "test.hamada.grid.tf";
gw.tls_passthrough = false;
gw.backends = ["my yggdrasil IP"];
```

- we created a `GatewayFQDNModel` and gave it a name `applyFQDNN` to be deployed on gateway node `1` and specified the fully qualified domain `fqdn` to a domain we own `test.hamada.grid.tf`
- we created a record on our name provider for `test.hamada.grid.tf` to point to the IP of gateway node `1`
- we specified the backened would be an yggdrassil ip so once this is deployed when we go to `test.hamada.grid.tf` we go to the gateway server and from their our traffic goes to the backend.

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-deploying-1"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-deploying-1"></a>
#### deploying

```typescript
// deploy
const res = await grid3.gateway.deploy_fqdn(gw);
log(res);
```
this deploys `GatewayName` on the grid

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-get-deployment-object"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-get-deployment-object"></a>
#### get deployment object

```typescript
const l = await grid3.gateway.getObj(gw.name);
log(l);
```
getting the deployment information can be done using `getObj`

<a name="user-content-deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-deletion-1"></a>
<a name="deploying-a-vm-and-exposing-it-over-a-gateway-using-a-full-domain-detailed-explanation-1-deletion-1"></a>
#### deletion

```typescript
const d = await grid3.gateway.delete_fqdn({ name: gw.name });
log(d);
```

