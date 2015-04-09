## Chatops deploys (Hubot)

Our primary method of deploying the RubyGems.org application is via hubot, our chat bot. This is preferred because it requires no ssh access, no manual commands, and is visible to everyone in slack.

To deploy to production, simply say `hubot deploy production`. Hubot will deploy and let you know when it's done.

To deploy to staging, you have a few options.
* You can deploy the master branch with `hubot deploy staging`.
* You can deploy any other branch with `hubot deploy some_feature_branch to staging`

## Manual deploys

Previous iterations of the infrastructure allowed direct ssh access to the app servers, and therefore deploying directly from a development machine was possible. We now block ssh access from the outside world. This requires us to deploy from one of the bastion servers.

1. SSH in to the bastion server for your target environment. (staging/production)
2. Clone the latest app repository in your home directory: `git clone git@github.com:rubygems/rubygems.org.git`
3. Move into that directory: `cd rubygems.org`
4. Install gem dependencies: `bundle install --local --path vendor/bundle`
5. Run the capistrano deploy task: `bundle exec cap staging deploy` or `bundle exec cap production deploy`

On future deploys, you will only need to `git pull` the latest code, bundle install, and run the capistrano task.
