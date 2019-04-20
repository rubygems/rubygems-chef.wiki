> NOTE: You will need to have a [working kubectl](https://github.com/rubygems/rubygems-infrastructure/wiki/Kubectl-Setup) before you can run these.

### Staging Rails console:

`kubectl exec -n rubygems-staging --context rubygems $(kubectl get pods -l name=unicorn --field-selector=status.phase=Running -n rubygems-staging --context rubygems -o jsonpath={.items[0].metadata.name}) -it -- rails console`

### Production Rails console:

`kubectl exec -n rubygems-production --context rubygems $(kubectl get pods -l name=unicorn --field-selector=status.phase=Running -n rubygems-production --context rubygems -o jsonpath={.items[0].metadata.name}) -it -- rails console`

### Staging run script

`kubectl exec -n rubygems-staging --context rubygems $(kubectl get pods -l name=unicorn --field-selector=status.phase=Running -n rubygems-staging --context rubygems -o jsonpath={.items[0].metadata.name}) -it -- script/some-script arg1 arg2 etc`

### Production run script

`kubectl exec -n rubygems-production --context rubygems $(kubectl get pods -l name=unicorn --field-selector=status.phase=Running -n rubygems-production --context rubygems -o jsonpath={.items[0].metadata.name}) -it -- script/some-script arg1 arg2 etc`
