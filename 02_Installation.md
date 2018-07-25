

# Full installation

## 1 Elasticsearch

ODIN connects to an instance of the [Elasticsearch](https://www.elastic.co/downloads/elasticsearch) (version 6.0.0 or newer). Note that because Elasticsearch 6 introduced several major breaking changes, ODIN does not support any earlier version. If you wish to run ODIN on Elasticsearch 2 or 5 please contanct the developers. We can provide a prior release of ODIN, however, we do not maintain and cannot support that old version.

Installing and configuring Elasticsearch can be an involved process. Take a look at the [official guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html). If you wish to explore ODIN for a quick demo, take a look at the demo installation using Docker below. You can also take a look at our [online demo](http://odin.law.uga.edu).

ODIN by default will allow for exploring any data set (i.e. index) in Elasticsearch. To restrict what data users can explore, you will need to edit [the configuration file](04_Configuration.md). To load your own data sets from CSV for JSON files take a look at [loading data](10_Indexing-your-own-data.md)

Here are few configurations tips that we use for our own production server:

###  Enable Cross-Origin Resource Sharing (CORS)

Enable CORS by adding the following three lines to config/config/elasticsearch.yml

```
http.cors.enabled: true
http.cors.allow-origin: /.*/
http.cors.allow-credentials: true
```

### Enable public access (optional)

To allow for public access over the Internet, in `config/elasticsearch.yml` set the bind address to global for public use

```
network.host: [_local_, _global_]
```

### Install a security plugin (optional)

Elasticsearch does not provide a security layer. Running Elasticsearch on a public server is strongly discouraged. Several commercial and open-source plugins are available to add a security layer to Elasticsearch. We like and use [ReadonlyREST](https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin).

To install the plugin:

bin/elasticsearch-plugin install file://<download_path>/readonlyrest-*.zip

create file conf/readonlyrest.yml and add the following snippet

```
readonlyrest:
    access_control_rules:

    - name: "Block 1 - Allowing anything from localhost and your own server"
      hosts: [127.0.0.1,your.own.server.domain]

    - name: "Block 2 - Other hosts can only read data"
      actions: ["indices:data/read/*","indices:admin/get","indices:admin/mappings/get","cluster:monitor/main"]
      indices: ["*"]
```

If you have another security plugin, make sure you disable it as well. For example, if xpack is installed, disabled it in ```elasticsearch.yml```

```
xpack.security.enabled: false
```


## 2 Web server 

The second step is to extract ODIN web application into a running web server. ODIN is tested in both Apache and Nginx and should work in other web servers.
 
Extract [`dist.zip`](../src/dist/dist.zip) to the root of your web server (e.g. nginx). If you are using a subdirecotry (not installing on the root root) you need to change base href in the `index.html` file. For example:
```html
<base href="/app/">
````
You will need to configure ODIN, most importantly you will need to specify the address of the Elasticsearch host. Follow the instructions on the [configuration page](04_Configuration.md) for full details.

You should now be able to run ODIN by entering the URL in a browser.

## 3 Matomo (optional, needed for analytics service)

ODIN can report usage and other statistics to [Matomo](https://matomo.org/) open-source analytics (previously known as Piwik). 

After you install Matomo, [enable it and configure it](08_Analytics) to record user statistics and different events.



# Compiling from source

ODIN is an Angular application.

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