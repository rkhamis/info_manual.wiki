![](img/terraform_.png)


<a name="user-content-using-terraform"></a>
<a name="using-terraform"></a>
## Using Terraform

- make a directory for your project `mkdir myfirstproject`
- `cd myfirstproject`
- create `main.tf`  <- creates the terraform main file 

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



<a name="user-content-create"></a>
<a name="create"></a>
## Create

to start the deployment `terraform init && terraform apply -parallelism=1`

<a name="user-content-destroying"></a>
<a name="destroying"></a>
## Destroying
can be done using `terraform destroy -parallelism=1`

And that's it!! you managed to deploy 2 VMs on the threefold grid v3

<a name="user-content-how-to-use-a-terraform-file"></a>
<a name="how-to-use-a-terraform-file"></a>
## How to use a Terraform File

<a name="user-content-how-to-use-a-terraform-file-initializing-the-provider"></a>
<a name="how-to-use-a-terraform-file-initializing-the-provider"></a>
### Initializing the provider

In terraform's global section 

```terraform
terraform {
  required_providers {
    grid = {
      source = "threefoldtech/grid"
    }
  }
}

```

Providers can have different arguments e.g using which identity when deploying, which substrate network to create contracts on, .. etc. This can be done in the provider section


```terraform
provider "grid" {
    mnemonics = "FROM THE CREATE TWIN STEP" 
    network = "dev" # or test to use testnet

}
```

Please note you can leave its content empty and export everything as environment variables

```
export MNEMONICS="....."
export NETWORK="....."

```

For more info see [Provider Manual](terraform_provider)

<a name="user-content-how-to-use-a-terraform-file-output-section"></a>
<a name="how-to-use-a-terraform-file-output-section"></a>
### output section

```terraform
output "wg_config" {
    value = grid_network.net1.access_wg_config
}
output "node1_vm1_ip" {
    value = grid_deployment.d1.vms[0].ip
}
output "node1_vm2_ip" {
    value = grid_deployment.d1.vms[1].ip
}
output "public_ip" {
    value = grid_deployment.d1.vms[0].computedip
}

```

Output parameters show what has been done:

- the overlay wireguard network configurations
- the private IPs of the VMs
- the public IP of the VM `exposed under computedip` 

<a name="user-content-how-to-use-a-terraform-file-which-flists-to-use-in-vm"></a>
<a name="how-to-use-a-terraform-file-which-flists-to-use-in-vm"></a>
### Which flists to use in VM

see [list of flists](grid3_supported_flists)



