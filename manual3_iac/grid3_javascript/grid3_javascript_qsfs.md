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

<a name="user-content-deploying-a-vm-with-qsfs"></a>
<a name="deploying-a-vm-with-qsfs"></a>
## Deploying a VM with QSFS

<a name="user-content-deploying-a-vm-with-qsfs-example-code"></a>
<a name="deploying-a-vm-with-qsfs-example-code"></a>
### Example code

!!!code url:https://github.com/threefoldtech/grid3_client_ts/blob/development/scripts/vm_with_qsfs.ts

<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation"></a>
### Detailed explanation

<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation-getting-the-client"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation-getting-the-client"></a>
#### Getting the client

```typescript
const grid3 = getClient();
```

<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation-preparing-qsfs"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation-preparing-qsfs"></a>
#### preparing QSFS

```javascript
const qsfs_name = "wed2710q1";
const machines_name = "wed2710t1";
```
We prepare here some names to use across the client for the QSFS and the machines project


```typescript
// deploy qsfs backend zdbs first
const qsfs = {
    name: qsfs_name,
    count: 8,
    node_ids: [16, 17],
    password: "mypassword",
    disk_size: 10,
    description: "my qsfs test",
    metadata: "",
}
const res = await grid3.qsfs_zdbs.deploy(qsfs);
log(">>>>>>>>>>>>>>>QSFS backend has been created<<<<<<<<<<<<<<<");
log(res);
```

Here we deploy `8` ZDBs on nodes `2,3` with password `mypassword`, all of them having disk size of `10GB` 

<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation-deploying-a-vm-with-qsfs-1"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation-deploying-a-vm-with-qsfs-1"></a>
#### Deploying a VM with QSFS

```typescript
 // deploy vms
const vms = {
    name: machines_name,
    network: {
        name: "wed2710n1",
        ip_range: "10.201.0.0/16",
    },
    machines: [
        {
            name: "wed2710v1",
            node_id: 17,
            disks: [
                {
                    name: "wed2710d1",
                    size: 10,
                    mountpoint: "/mydisk",
                },
            ],
            qsfs_disks: [
                {
                    qsfs_zdbs_name: qsfs_name,
                    name: "wed2710d2",
                    minimal_shards: 2,
                    expected_shards: 4,
                    encryption_key: "hamada",
                    prefix: "hamada",
                    cache: 1,
                    mountpoint: "/myqsfsdisk",
                },
            ],
            public_ip: false,
            planetary: true,
            cpu: 1,
            memory: 1024 * 2,
            rootfs_size: 1,
            flist: "https://hub.grid.tf/tf-official-apps/base:latest.flist",
            entrypoint: "/sbin/zinit init",
            env: {
                SSH_KEY:
                    "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCt1LYcIga3sgbip5ejiC6R7CCa34omOwUilR66ZEvUh/u4RpbZ9VjRryVHVDyYcd/qbUzpWMzqzFlfFmtVhPQ0yoGhxiv/owFwStqddKO2iNI7T3U2ytYLJqtPm0JFLB5n07XLyFRplq0W2/TjNrYl51DedDQqBJDq34lz6vTkECNmMKg9Ld0HpxnpHBLH0PsXMY+JMZ8keH9hLBK61Mx9cnNxcLV9N6oA6xRCtwqOdLAH08MMaItYcJ0UF/PDs1PusJvWkvsH5/olgayeAReI6JFGv/x4Eqq5vRJRQjkj9m+Q275gzf9Y/7M/VX7KOH7P9HmDbxwRtOq1F0bRutKF",
            },
        },
    ],
    metadata: "{'testVMs': true}",
    description: "test deploying VMs via ts grid3 client",
}
const vm_res = await grid3.machines.deploy(vms);
log(">>>>>>>>>>>>>>>vm has been created<<<<<<<<<<<<<<<");
log(vm_res);
```
So this deployment is almost similiar to what we have in the [vm deployment section](grid3_javascript_vm). We only have a new section `qsfs_disks`

```typescript
    qsfs_disks: [{
        qsfs_zdbs_name: qsfs_name,
        name: "wed2710d2",
        minimal_shards: 2,
        expected_shards: 4,
        encryption_key: "hamada",
        prefix: "hamada",
        cache: 1,
        mountpoint: "/myqsfsdisk"
    }],
```
`qsfs_disks` is a list, representing all of the QSFS disks used within that VM.
- `qsfs_zdbs_name`: that's the backend ZDBs we defined in the beginning
- `expected_shards`: how many ZDBs that QSFS should be working with
- `minimal_shards`: the minimal possible amount of ZDBs to recover the data with when losing disks e.g due to failure
- `mountpoint`: where it will be mounted on the VM `/myqsfsdisk`

<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation-getting-deployment-information"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation-getting-deployment-information"></a>
#### Getting deployment information


```typescript
const l = await grid3.machines.getObj(vms.name);
log(l);
```


<a name="user-content-deploying-a-vm-with-qsfs-detailed-explanation-deleting-a-deployment"></a>
<a name="deploying-a-vm-with-qsfs-detailed-explanation-deleting-a-deployment"></a>
#### Deleting a deployment

```typescript
// delete
const d = await grid3.machines.delete({ name: machines_name });
log(d);
const r = await grid3.qsfs_zdbs.delete({ name: qsfs_name });
log(r);
```

