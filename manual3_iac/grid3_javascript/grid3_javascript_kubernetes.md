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

<a name="user-content-deploying-a-kubernetes-cluster"></a>
<a name="deploying-a-kubernetes-cluster"></a>
## Deploying a kubernetes cluster

<a name="user-content-deploying-a-kubernetes-cluster-example-code"></a>
<a name="deploying-a-kubernetes-cluster-example-code"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/kubernetes.ts


<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation"></a>
### Detailed explanation

<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-building-network"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-building-network"></a>
#### Building network

```typescript
// create network Object
const n = new NetworkModel();
n.name = "monNetwork";
n.ip_range = "10.238.0.0/16";

```

<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-building-nodes"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-building-nodes"></a>
#### Building nodes

```typescript
// create k8s node Object
const master = new KubernetesNodeModel();
master.name = "master";
master.node_id = 4;
master.cpu = 1;
master.memory = 1024 * 2;
master.rootfs_size = 1;
master.disk_size = 8;
master.public_ip = false;
master.planetary = true;

// create k8s node Object
const worker = new KubernetesNodeModel();
worker.name = "worker";
worker.node_id = 4;
worker.cpu = 2;
worker.memory = 1024 * 4;
worker.rootfs_size = 1;
worker.disk_size = 8;
worker.public_ip = false;
worker.planetary = true;

```

<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-building-cluster"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-building-cluster"></a>
#### Building cluster

Here we specify the cluster project name, cluster secret, network model to be used, master and workers nodes and sshkey to access them

```typescript
// create k8s Object
const k = new K8SModel();
k.name = "testk8s";
k.secret = "secret";
k.network = n;
k.masters = [master];
k.workers = [worker];
k.metadata = "{'testk8s': true}";
k.description = "test deploying k8s via ts grid3 client";
k.ssh_key =
    "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQDWlguBuvfQikkRJZXkLPei7Scvo/OULUEvjWVR4tCZ5V85P2F4SsSghxpRGixCNc7pNtgvdwJegK06Tn7SkV2jYJ9kBJh8PA06CPSz1mnpco4cgktiWx/R8xBvLGlyO0BwUuD3/WFjrc6fzH9E7Bpkel/xTnacx14w1bZAC1R35hz7BaHu1WrXsfxEd0VH7gpMPoQ4+l+H38ULPTiC+JcOKJOqVafgcc0sU7otXbgCa1Frr4QE5bwiMYhOlsRfRv/hf08jYsVo+RUO3wD12ylLWR7a7sJDkBBwgir8SwAvtRlT6k9ew9cDMQ7H8iWNCOg2xqoTLpVag6RN9kGzA5LGL+qHEcBr6gd2taFEy9+mt+TWuKp6reUeJfTu9RD1UgB0HpcdgTHtoUTISW7Mz4KNkouci2DJFngDWrLRxRoz81ZwfI2hjFY0PYDzF471K7Nwwt3qKYF1Js9a6VO38tMxSU4mTO83bt+dUFozgpw2Y0KKJGHDwU66i2MvTPg3EGs= ayoub@ayoub-Inspiron-3576";

```

<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-deploying"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-deploying"></a>
#### Deploying

use `deploy` function to deploy the kubernetes project

```typescript
const res = await grid3.k8s.deploy(k);
log(res);
```

<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-getting-deployment-information"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-getting-deployment-information"></a>
#### Getting deployment information

```typescript
const l = await grid3.k8s.getObj(k.name);
log(l);
```


<a name="user-content-deploying-a-kubernetes-cluster-detailed-explanation-deleting-deployment"></a>
<a name="deploying-a-kubernetes-cluster-detailed-explanation-deleting-deployment"></a>
#### Deleting deployment

```typescript
const d = await grid3.k8s.delete({ name: k.name });
log(d);
```

