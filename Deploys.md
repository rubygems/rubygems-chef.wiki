## Shipit deploys

Our primary method of deploying the RubyGems.org application is via shipit, our deploy service. This is preferred because it requires no ssh access, no manual commands, and is visible to everyone on the team.

To deploy to production, simply go to https://shipit.rubygems.org/rubygems/rubygems.org/production and choose which commit to deploy. You can watch the deploy log and shipit will announce the deploy in slack as well.

To deploy to staging, you have a few options.
* You can deploy the master branch with shipit.
* You can deploy any other branch manually, following the instructions below.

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