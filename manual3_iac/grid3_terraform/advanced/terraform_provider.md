![](img/terraform_.png)

<a name="user-content-terraform-provider"></a>
<a name="terraform-provider"></a>
# Terraform Provider


```
terraform {
  required_providers {
    grid = {
      source = "threefoldtech/grid"
    }
  }
}
provider "grid" {
    mnemonics = "FROM THE CREATE TWIN STEP"
    network = "dev" # or test to use testnet
}
```

<a name="user-content-terraform-provider-environment-variables"></a>
<a name="terraform-provider-environment-variables"></a>
### environment variables

should be recognizable as Env variables too

- `MNEMONICS`
- `NETWORK`
- `SUBSTRATE_URL` 
- `RMB_PROXY_URL`
- `GRAPHQL_URL`

The *_URL variables can be used to override the dafault urls associated with the specified network

<a name="user-content-terraform-provider-credential-file"></a>
<a name="terraform-provider-credential-file"></a>
### credential file

```
provider "threefold" {
    creds_file = "..."
}

```

<a name="user-content-terraform-provider-deployment-example"></a>
<a name="terraform-provider-deployment-example"></a>
### Deployment example

```terraform
resource "grid_network" "net" {
    nodes = [2]
    ip_range = "10.1.0.0/16"
    name = "network"
    description = "newer network"
}

resource "grid_deployment" "d1" {
  node = 2
  network_name = grid_network.net.name
  ip_range = lookup(grid_network.net.nodes_ip_range, 2, "")
  disks {
    name = "mydisk1"
    size = 2
    description = "this is my disk description1"
    
  }
  disks {
    name = "mydisk2"
    size=2
    description = "this is my disk2"
  }
  vms {
    name = "vm1"
    flist = "https://hub.grid.tf/tf-official-apps/base:latest.flist"
    cpu = 1
    memory = 1024
    entrypoint = "/sbin/zinit init"
    mounts {
      disk_name = "mydisk1"
      mount_point = "/opt"
    }
    mounts {
      disk_name = "mydisk2"
      mount_point = "/test"
    }
    env_vars = {
      SSH_KEY = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDTwULSsUubOq3VPWL6cdrDvexDmjfznGydFPyaNcn7gAL9lRxwFbCDPMj7MbhNSpxxHV2+/iJPQOTVJu4oc1N7bPP3gBCnF51rPrhTpGCt5pBbTzeyNweanhedkKDsCO2mIEh/92Od5Hg512dX4j7Zw6ipRWYSaepapfyoRnNSriW/s3DH/uewezVtL5EuypMdfNngV/u2KZYWoeiwhrY/yEUykQVUwDysW/xUJNP5o+KSTAvNSJatr3FbuCFuCjBSvageOLHePTeUwu6qjqe+Xs4piF1ByO/6cOJ8bt5Vcx0bAtI8/MPApplUU/JWevsPNApvnA/ntffI+u8DCwgP"
    }

  }
}
```


<a name="user-content-terraform-provider-remarks"></a>
<a name="terraform-provider-remarks"></a>
### Remarks

- Grid terraform provider is hosted on terraform registry [here](https://registry.terraform.io/providers/threefoldtech/grid/latest/docs?pollNotifications=true) 
- all provider input variables and their description can be found [here](https://github.com/threefoldtech/terraform-provider-grid/blob/development/docs/index.md)
- capitalized environment variables can be used instead of writing them in the provider (e.g. MNEMONICS)


