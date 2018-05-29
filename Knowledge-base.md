# Classic graphite implementation in python

## Original graphite stack
* [carbon](https://github.com/graphite-project/carbon) - a Twisted daemon that listens for time-series data
* [whisper](https://github.com/graphite-project/whisper) - a simple database library for storing time-series data (similar in design to RRD)
* [graphite webapp](https://github.com/graphite-project/graphite-web) - A Django webapp that renders graphs on-demand using Cairo

## Extra:
* [graphite-api](https://github.com/brutasse/graphite-api) - graphite-web, without the interface, just the rendering HTTP API
* [ceres](https://github.com/graphite-project/ceres) - a time-series database format library (not actively maintained).

![Classic graphite implementation overview](https://raw.githubusercontent.com/graphite-project/graphite-web/master/webapp/content/img/overview.png)

# Perfomance implementations

# Other replacements and side-projects