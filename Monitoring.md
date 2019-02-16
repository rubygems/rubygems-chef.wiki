We use several internal and third-party services to monitor RubyGems.org:

## Datadog

Datadog aggregates all our server and application metrics. Each node runs the datadog agent (as a Kubernetes DaemonSet) which reports basic server metrics to the Datadog service. The agent is also a statsd server that collects custom application metrics and forwards them to Datadog. We also send all our logs to Datadog.

There are several dashboards we have created that are useful for monitoring and debugging:

* [Production Overview](https://app.datadoghq.com/screen/15982/production)
* [Rails](https://app.datadoghq.com/dash/39235/rails)
* [Fastly](https://app.datadoghq.com/dash/integration/fastly)
* [Gem Removals](https://app.datadoghq.com/dash/45330)
* [Traffic](https://app.datadoghq.com/dash/39116/traffic)

## Sensu

Sensu is our legacy on site monitoring solution for the old Chef managed instances. We have a sensu server (`monitoring01.common.rubygems.org`) which coordinates and aggregates the various checks. The sensu client is installed on each legacy server and reports back to the sensu server.

The server also hosts the uchiwa dashboard for admins to view the status of our infrastructure.

https://monitoring.rubygems.org

## Pingdom

We use pingdom to monitor several endpoints, but primarily `https://rubygems.org`. Any failures trigger a PagerDuty incident.

## New Relic

We use New Relic to monitor Rails application performance.

https://rpm.newrelic.com/accounts/12126/applications

## Runscope

We use Runscope to run automated, scheduled tests against our api. Runscope ensures that the response is a success and the data returned is what we expect.

https://www.runscope.com/radar/eoz88v09qfqx

## PagerDuty

We use PagerDuty to schedule our on-call rotation and deliver alerts to the proper person.

https://rubygems.pagerduty.com
