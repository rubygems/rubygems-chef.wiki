Launching instances
====================

### Define and launch instances

We use terraform to define and launch all our instances. Terraform does not bootstrap chef, due to our vault process. Once you have launched an instance with `terraform apply` you can bootstrap with the following steps.

### Get Chef running on a freshly launched machine

`knife bootstrap -x ubuntu --sudo -E <environment> -r 'role[<role>]' -N <hostname>.<stage>.rubygems.org <IP address>`

### Launch order

There are interdependencies between instances when using Chef's `search()`
function. Therefore, instances must be launched in a specific order for each
stage:

1. `app01.<stage>` and `db01.<stage>` require one another so they must be
   launched at the same time
2. `lb01.<stage>`