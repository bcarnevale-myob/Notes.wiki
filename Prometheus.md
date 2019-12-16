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

- Lets you define and expose metrics via a HTTP server 

### Push gateway

- When the nodes are not exposing an endpoint from which the Prom server can collect metrics
- Useful for one-off jobs

### Alert manager

- Stores alert levels
- Delivers alerts via multiple channels (SMS, email, Slack etc)

### Visualisation

- UI to check configuration, nodes and graphs
- Compatible with Grafana
- 