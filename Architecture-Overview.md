Architecture overview
======================

### General

RubyGems.org machines are separated into three environments, and are represented as such in Chef:

* common
* staging
* production

Staging and production are replicas of one another, with some minor differences in the certificates and secrets they utilize. Common contains any nodes which share infrastructure between staging and production.

### Machine types

* app - rails application nodes
* database - postgresql database nodes
* lb - nginx load balancer nodes
* monitoring - sensu
* deploy - shipit
* chef

### DNS

All nodes have a DNS entry automatically configured by Chef during provisioning. DNS entries are setup using the following scheme: `<hostname>.<environment>.rubygems.org`. For example, the production redis node's FQDN is `redis01.production.rubygems.org`.

### Security groups

The common, staging, and production environments each utilize their own per-type security groups. They're currently setup using this scheme: `rubygems-<environment>-type`. The production redis node(s) therefore are in a security group called `rubygems-production-redis`. Each environment also has a security group called `rubygems-<environment>-all`, which all nodes should be part of. That security group is used to allow access for things like SSH which are not specific to a role.
