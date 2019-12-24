- Monitoring tool
- Support of multiple exporters
- **Problem**: needing to monitor multiple microservices that are running in your system

## Features

- Multi-dimensional data modal
- _PromQl_ query language
- No reliance on distributed storage, single server notes are autonomous

## Architecture

### Prometheus server

- Collects metrics from multiple nodes and stores them locally
- Works on the principle of scraping > collects metrics at regular intervals and stores them locally 
- Nodes run specific exporters (modules that extract information and translate into Prom format)

### Client Libraries

- Allows you to define and expose internal metrics via a HTTP server 
- Instrumentation added to your code to implement Pro metric types

### Push gateway

- When the nodes are not exposing an endpoint from which the Prom server can collect metrics
- Useful for one-off jobs (ephemeral and batch jobs)
- Allows you to push metrics from jobs which cannot be scraped

### Exporters and integrations

- Export existing metrics from a third-party system as Prom metrics

### Alert manager

- Stores alert levels
- Delivers alerts via multiple channels (SMS, email, Slack etc)
- Handles alerts sent by Prom server
- **Grouping**: categorises alerts of similar nature into a single notification
- **Inhibition**: suppressing notifications for certain alerts if certain other alerts are already firing
  - set in the alert manager config file
- **Silences**: muting alerts for a given time
  - based on matchers (matching regex of an active silence)
  - set in the web UI of the alert manager
- **Client behaviour**: ??
- **High Availability**: supports config to create a cluster for high availability
  - set using the `--cluster-*` flags

### Visualisation

- UI to check configuration, nodes and graphs
- Compatible with Grafana

## Security

- 