Launching instances
====================

### Launch order

There are interdependencies between instances when using Chef's `search()`
function. Therefore, instances must be launched in a specific order for each
stage:

1. `bastion01.<stage>`
2. `cache01.<stage>`
3. `redis01.<stage>`
4. `app01.<stage>` and `db01.<stage>` require one another so they must be
   launched at the same time
5. `lb01.<stage>`