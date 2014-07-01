Architecture overview
======================

### General

RubyGems.org machines are separated into three separate environment, and are represented as such in Chef:

* common
* staging
* production

Staging and production are replicas of one another, with some minor differences in the certificates they utilize. Common contains two nodes, `monitoring01` and `repo01`, which are both shared infrastructure between staging and production.

### Machine types

* app - the RubyGems.org rails application nodes
* bastion - SSH jump-host host nodes
* cache - memcached nodes
* database - postgresql database nodes
* lb - nginx load balancer nodes
* monitoring - sensu nodes
* redis - redis statistics nodes

### DNS

All nodes have a DNS entry automatically configured by Chef during their initial provisioning. DNS entries are setup using the following scheme: `<hostname>.<environment>.rubygems.org`. For example, the production redis node's FQDN is `redis01.production.rubygems.org`.

### Security groups

The common, staging, and production environments each utilize their own per-type security groups. They're currently setup using this scheme: `rubygems-<environment>-type`. The production redis node(s) therefore are in a security group called `rubygems-production-redis`. Each stage also has a security group called `rubygems-<environment>-all`, which all nodes should be part of. That security group is used to allow access for things like SSH which are not specific to a role.

Staging and production each have their own bastion host, which has two-factor authentication enabled using [duo security](https://duosecurity.com). SSH is not exposed to `0.0.0.0/0` on any hosts exception the bastions. Machines in the `common` environment are accessible from either bastion host, while it's only possible to SSH access staging or production machines is limited to their respective bastions.
