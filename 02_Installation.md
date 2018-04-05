

# Full installation

## Prerequisites (to run or compile)

1. Elasticsearch

ODIN connects to an instance of the [Elasticsearch](https://www.elastic.co/downloads/elasticsearch) (version 6.0.0 or newer). Note that because Elasticsearch 6 introduced several major breaking changes, ODIN does not support any earlier version. If you wish to run ODIN on Elasticsearch 2 or 5 please contanct the developers. We can provide a prior release of ODIN, however, we do not maintain and cannot support that old version.

Installing and configuring Elasticsearch can be an involved process. Take a look at the [official guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html). If you wish to explore ODIN for a quick demo, take a look at the demo installation below. You can also take a look at our [online demo](http://odin.law.uga.edu).
 
2. Matomo (optional, needed for analytics service)

If you install Matomo, [configure](08_Analytics) it, and enable it in ODIN, it records user statistics and different events.

## Running (without compiling)
Extract [`dist.zip`](../src/dist/dist.zip) to your static web server (e.g. nginx), then follow the instructions on the [Configuration](04_Configuration.md) page

Note: if you are using a subdirecotry (not installing a root) you need to change base href in the `index.html` file. For example:
```html
<base href="/app/">
````

# Compiling from source

Prerequisites

 - Node (at least 6.9.x)
 - npm (at least 3.x.x)
 - Angular 5
 
Dependencies

- Install dependencies by executing `npm install`
- Run the build script `./build.sh`
- The distribution will be in the zip file in `src/zip/dist.zip`

# Demo installation

If you wish to demo ODIN and try it on a sample dataset, we provide a simple way to configure it via Docker. We provide a Docker compose file

- Two containers (ES 6, Nginx)
- Extract demo/data.zip and mount it ES data
- Extract the dist.zip and mount it in Nginx containers
- 