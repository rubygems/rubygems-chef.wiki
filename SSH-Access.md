In order to get ssh access to our servers, you will first need to get your user data bag item added to chef.

## Data Bag Item PR

First you will need to create a PR to the [chef repository](https://github.com/rubygems/rubygems-infrastructure) adding your user as a data bag item. You can follow the examples of the other users listed [here](https://github.com/rubygems/rubygems-infrastructure/tree/master/data_bags/users). The basic format is:

```json
{
    "id":"john",
    "username": "john",
    "comment":  "John Smith",
    "admin" : true,
    "deployer": true,
    "environments": [
      "common",
      "staging",
      "production"
    ],
    "ssh_keys": [
        "ssh-rsa AAAABBBBBBCCCCCCC john.smith@example.com"
    ]
}
```

## Merge PR and upload to Chef
One of the admins will need to approve and merge the PR. Please get at least one other :+1: from another admin before merging.

After merging, you will need to upload the new item to Chef. This can be done with: `knife data bag from file users data_bags/users/john.json`.

Once the data bag has been updated on the Chef server, the new user will be added to each server on the next chef run.

## SSH

To ssh to any of our servers, you will need to first connect to one of the bastion hosts (`bastion01.staging.rubygems.org` or `bastion02.production.rubygems.org`). This will prompt you to complete 2-factor authentication via Duo. You will need to have your mobile device any time you SSH into our servers.
