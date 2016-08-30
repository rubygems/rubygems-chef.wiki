## Shipit deploys

Our primary method of deploying the RubyGems.org application is via shipit, our deploy service. This is preferred because it requires no ssh access, no manual commands, and is visible to everyone on the team.

### Staging deploys

Shipit automatically deploys the `master` branch to staging as soon as CI passes. To manually deploy a specific branch or commit to staging, see the manual installation instructions below.

### Production deploys

Before deploying to production, make sure that all gem dependencies have been checked in to the [rubygems.org-vendor](https://github.com/rubygems/rubygems.org-vendor) repository. If the vendored gems are out of date, deploys to production will fail. To update vendored gems, run these commands:

```bash
# cd into a git checkout of rubygems/rubygems.org
$ git submodule update --init
$ bin/update_vendor_cache
$ git add vendor/cache
$ git commit -m "Update vendored gems submodule"
$ git push origin master
```

Once the vendored gems are up to date, deploy to production by going to https://shipit.rubygems.org/rubygems/rubygems.org/production. You'll be shown a list of commits that are not yet deployed, and you can choose to deploy any commit. After pushing the deploy button, Shipit will show a live deploy log, and announce the deploy in Slack as well.

## Manual deploys

Previous iterations of the infrastructure allowed direct ssh access to the app servers, and therefore deploying directly from a development machine was possible. We now block ssh access from the outside world. This requires us to deploy from one of the bastion servers.

1. SSH in to the bastion server for your target environment. (staging/production)
2. Clone the latest app repository in your home directory: `git clone git@github.com:rubygems/rubygems.org.git`
3. Move into that directory: `cd rubygems.org`
4. Install gem dependencies: `bundle install --local --path vendor/bundle`
5. Run the capistrano deploy task: `bundle exec cap staging deploy` or `bundle exec cap production deploy`

On future deploys, you will only need to `git pull` the latest code, bundle install, and run the capistrano task.

## Pushing a gem to staging

```
gem build some.gemspec
gem push some-1.0.0.gem --host https://staging.rubygems.org
gem list some --clear-sources -raVs https://staging.rubygems.org
```