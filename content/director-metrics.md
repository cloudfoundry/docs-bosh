# Metrics Server

!!! note
    This feature is available with BOSH release v270.10.0+. It is an ongoing feature and new functionality will continue to be exposed in later releases.

As of `v270.10.0` the director can now be deployed with a co-located metrics server which will report Prometheus style metrics about the director and it's deployed VMs.

The metrics server can be enabled by setting the `properties.director.metrics_server.enabled` property to true. If you are using [bosh-deployment](https://github.com/cloudfoundry/bosh-deployment), the [`experimental/enable-metrics.yml`](https://github.com/cloudfoundry/bosh-deployment/blob/main/experimental/enable-metrics.yml) operations file will enable the metrics server.

Currently the metrics server is secured using mutual auth TLS. In order to successfully enable the metrics server, you will need to specify the following variables:

* `properties.director.metrics_server.tls.ca`
* `properties.director.metrics_server.tls.certificate`
* `properties.director.metrics_server.tls.private_key`

Similarly when connecting to the metrics server from a client, such as a Prometheus metrics collector, you will need to specify valid client certificate credentials.

By default the metrics server will listen on port 9091, but this can be configured through the `properties.director.metrics_server.port` settings.

## Metrics File Cleanup

!!! note
    This feature is available with BOSH release v282.1.3+.

The metrics server stores metric data in binary files in `/var/vcap/store/director/metrics`. To prevent unbounded disk usage and problems with stale metrics causing large scrape responses, the director automatically cleans up metric files older than a configurable retention period via a scheduled job that runs periodically.

By default, metric files older than 7 days are deleted by a scheduled job that runs daily at midnight UTC.

This can be configured via:

* `properties.director.metrics_server.file_retention_days` - Number of days to retain (default: 7, set to 0 to disable)
* `properties.director.metrics_server.cleanup_schedule` - Cron schedule for cleanup (default: `'0 0 0 * * * UTC'`)

## Available Metrics

The metrics server serves two endpoints, `/metrics` and `/api_metrics`.

The `/metrics` endpoint exposes metrics about the director and its deployments. They are refreshed every 30 seconds. Currently it exposes the following metrics:

* `bosh_deploy_config_enabled`: Whether a config of type `deploy` is uploaded. 0 for no, 1 for yes.
* `bosh_resurrection_enabled`: Status of resurrection. 0 for disabled, 1 for enabled.
* `bosh_tasks_total`: Number of BOSH active tasks, labeled with their current state (either 'processing' or 'queued') and type.
* `bosh_networks_dynamic_ips_total`: Size of network pool for all dynamically allocated IP addresses.
* `bosh_networks_dynamic_free_ips_total`: Number of free dynamic IP addresses left per network.
* `bosh_unresponsive_agents`: Number of unresponsive agents per deployment.
* `bosh_unhealthy_agents`: Number of unhealthy agents per deployment. An agent is considered unhealthy when it is running but has no active processes.
* `bosh_total_available_agents`: Total number of agents per deployment regardless of state, including agents reported under the `unmanaged` label for rogue agents.
* `bosh_failing_instances`: Number of failing instances per deployment.
* `bosh_stopped_instances`: Number of stopped instances per deployment.
* `bosh_unknown_instances`: Number of instances with an unknown state per deployment.
* `bosh_meltdown`: Whether a deployment is in [meltdown](resurrector.md), in which case the Resurrector pauses resurrection for it. 0 for no, 1 for yes. Available with BOSH release v283.1.24+.

The `/api_metrics` endpoint exposes generic API metrics for the director's endpoints:

* `http_server_requests_total`: Number of requests handled by the director, labeled with the response code, method and path.
* `http_server_request_duration_seconds`: Response time of the director, labeled with method and path.
* `http_server_exceptions_total`: Number of exceptions raised by the director, labeled with the exception class.

## BOSH Director VM Metrics

At the moment the built in director monitoring only provides information about the director's API and resources that it manages. In order to expose metrics about the director's VM, we recommend that you co-locate an agent that performs this functionality.
