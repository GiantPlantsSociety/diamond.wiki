# Classic graphite implementation in python

## Original graphite stack
* [carbon](https://github.com/graphite-project/carbon) - a Twisted daemon that listens for time-series data
* [whisper](https://github.com/graphite-project/whisper) - a simple database library for storing time-series data (similar in design to RRD)
* [graphite webapp](https://github.com/graphite-project/graphite-web) - A Django webapp that renders graphs on-demand using Cairo
![Classic graphite implementation overview](https://raw.githubusercontent.com/graphite-project/graphite-web/master/webapp/content/img/overview.png)

## Extra
* [graphite-api](https://github.com/brutasse/graphite-api) - graphite-web, without the interface, just the rendering HTTP API
* [ceres](https://github.com/graphite-project/ceres) - a time-series database format library (not actively maintained).

# Perfomance implementations
## Graphite-ng stack in Golang
* [carbon-relay-ng](https://github.com/graphite-ng/carbon-relay-ng) - fast carbon relay+aggregator, supports many aggregation functions and very flexible routing support.
* [go-carbon](https://github.com/lomik/go-carbon) - Golang implementation of Graphite/Carbon server with classic architecture: Agent -> Cache -> Persister
* [carbonapi](https://github.com/go-graphite/carbonapi) - a replacement graphite API server, supports a significant subset of graphite functions

## Extra in Golang
* [go-whisper](https://github.com/robyoung/go-whisper) - a go port of Graphite's Whisper timeseries database
* [carbonsearch](https://github.com/kanatohodets/carbonsearch) - a search service for graphite that allows for querying metrics by attributes other than the metric name.
* [carbonmem](https://github.com/go-graphite/carbonmem) - memory-backed carbon store
* [carbonzipper](https://github.com/go-graphite/carbonzipper) - carbon proxy to transparently merge graphite carbon backends(replaced by carbonapi)

## Extra in python
* [Kenshin](https://github.com/douban/Kenshin) - a time-series database alternative to Graphite Whisper with 40x improvement in IOPS
* [graphite-kenshin](https://github.com/douban/graphite-kenshin) - a plugin for using graphite-web with the kenshin-based storage backend.

## Native
* [carbon-c-relay](https://github.com/grobian/carbon-c-relay) - enhanced C implementation of Carbon relay, aggregator and rewriter

# Other replacements and side-projects
* [influxgraph](https://github.com/InfluxGraph/influxgraph) - Graphite InfluxDB backend. InfluxDB storage finder/plugin for Graphite API
* [Newts](https://github.com/OpenNMS/newts) - a time-series data store based on Apache Cassandra.
* [grafana metrictank](https://github.com/grafana/metrictank) - Cassandra-backed, metrics2.0 based, multi-tenant timeseries database for Graphite and friends
* [yandex graphouse](https://github.com/yandex/graphouse) - allows you to use ClickHouse as a Graphite storage.
* [carbon-clickhouse](https://github.com/lomik/carbon-clickhouse) - graphite metrics receiver with ClickHouse as storage
* [graphite-clickhouse](https://github.com/lomik/graphite-clickhouse) - Graphite cluster backend with ClickHouse support
* [graphite-clickhouse-tldr](https://github.com/lomik/graphite-clickhouse-tldr) - Preconfigured graphite-web with ClickHouse backend
* [gorelka](https://github.com/go-graphite/gorelka) - relay that can accept metrics in various formats (initially Graphite Line protocol) and send them through various ways.
* [Cyanite](https://github.com/pyr/cyanite) - a daemon which provides services to store and retrieve timeseries data. It aims to serve as a drop-in replacement for Graphite/Graphite-web.
* [therry](https://github.com/obfuscurity/therry) - simple service for searching Graphite metrics
* [buckytools](https://github.com/jjneely/buckytools) - go implementation of useful tools for dealing with Graphite's Whisper DBs and Carbon hashing
* [graphite-tools](https://github.com/linkslice/graphite-tools) - miscellaneous graphite tools
* [polymur](https://github.com/jamiealquiza/polymur) - a fast carbon-relay with live routing controls + https Graphite forwarder
* [cassabon](https://github.com/jeffpierce/cassabon) - carbon daemon using cassandra as the backend, implemented in Go

# Protocols and formats

## Formats
* [metrics]
* [metrics with carbon tags support](http://graphite.readthedocs.io/en/latest/tags.html) - metric;tag=value;...
* [metrics with openmetrics tags support](https://github.com/RichiH/OpenMetrics) - metric{tag="value",...}
* [events](http://graphite.readthedocs.io/en/latest/events.html)

## Protocols
* [Line](http://graphite.readthedocs.io/en/latest/feeding-carbon.html#the-plaintext-protocol) - [TCP](https://github.com/graphite-project/carbon/blob/master/lib/carbon/protocols.py#L161-L179) and [UDP](https://github.com/graphite-project/carbon/blob/master/lib/carbon/protocols.py#L182-L208)
* [Pickle](http://graphite.readthedocs.io/en/latest/feeding-carbon.html#the-pickle-protocol) - [TCP](https://github.com/graphite-project/carbon/blob/master/lib/carbon/protocols.py#L210-L242)
* [Cache protocol aka CarbonLink](https://github.com/graphite-project/carbon/blob/master/lib/carbon/protocols.py#L245-L300)
* [Carbon protobuf](https://github.com/graphite-project/carbon/commit/3bd8c75a80e37bbab4565c3f32d1a36ad449ddd6#diff-2d943f130bcf02f631e96878c6c69e63)
* [Carbon AMQP](https://github.com/graphite-project/carbon/blob/master/lib/carbon/amqp_listener.py)

## Web API
* [Metrics API](http://graphite-api.readthedocs.io/en/latest/api.html#the-metrics-api)
* [Render API](http://graphite.readthedocs.io/en/latest/render_api.html) and [graphite-api alternative documentation](http://graphite-api.readthedocs.io/en/latest/api.html#the-render-api-render)

## Extra protocols
* [carbonapi internal protocols](https://github.com/go-graphite/protocol) - can be used for integration with carbonapi

# Links
* [Graphite/Scaling](https://wikitech.wikimedia.org/wiki/Graphite/Scaling#performance:_revisit_aggregation_periods) - outdated, but there are some ideas for HA setup
* [Clustering Graphite with arthitecture](http://bitprophet.org/blog/2013/03/07/graphite/)
* [The architecture of clustering Graphite](https://grey-boundary.io/the-architecture-of-clustering-graphite/)
* [Building Polymur: a tool for global Graphite-compatible metrics ingestion](https://grey-boundary.io/building-polymur/)