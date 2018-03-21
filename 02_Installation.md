## Installation

### Elastic Search
We only support version 6 because of the breaking changes


### Compiling 
Prerequisites
 - Node (?)
 - NPM (?)
 - Angular (5)
 
- Install dependencies
- Run the build script
- The distribution will be in the zip file

### Not compiling
use the dist.zip file 

### Angular app, web server 
You need to have web server, unzip the distribution,
if you are using a subdirecotry (not installing a root) you need to change base href
for example
<base href="/app/">

### Analytics
ODIN uses [Matomo](https://matomo.org/) as its open source analytic service.

#### Basic Analytics
After installing Matomo on your server, you need to replace `sid` value to the site id you have created in Matomo, and `u` to the url of your Matomo server. The default configuration is set to the site id of 1, and server url of http://thyme.open-data.stream/.
If you don't need analytics, you can safely remove this script block.
```javascript
<!-- Matomo -->
<script type="text/javascript">
  var _paq = _paq || [];
  /* tracker methods like "setCustomDimension" should be called before "trackPageView" */
  _paq.push(['trackPageView']);
  _paq.push(['enableLinkTracking']);
  (function() {
    var sid = '1';
    var u="//thyme.open-data.stream/";
    _paq.push(['setTrackerUrl', u+'piwik.php']);
    _paq.push(['setSiteId', sid]);
    var d=document, g=d.createElement('script'), s=d.getElementsByTagName('script')[0];
    g.type='text/javascript'; g.async=true; g.defer=true; g.src=u+'piwik.js'; s.parentNode.insertBefore(g,s);
  })();
</script>
<!-- End Matomo Code -->
```

#### Detailed Analytics
To enable more analysis (i.e. Matomo Events), make sure `analytics_enabled` is set to `true` in the `/src/assets/files/deafult.config.json` file.
This feature tracks various user actions on the ODIN and places those in "Actions/Events" section of Matomo.
The actions are:
* Query texts
* Menu clicks
* Adding or Removing Concepts
#### Mouse Tracking
ODIN records user mouse movents over the web application by capturing cursor position and timestamps. In order to enable this feature, you need to:

1. Install [custom dimension](https://matomo.org/docs/custom-dimensions/) plugin for Matomo
2. Make sure `track_mouse_movement_enabled` is set to `true` in `/src/assets/files/deafult.config.json` file
2. [Create a custom dimension](https://matomo.org/docs/custom-dimensions/#creating-custom-dimensions)
3. Set `track_mouse_customdimension_id` in the `/src/assets/files/deafult.config.json` file (default value is set to `1`) to the id of the custom dimension you have created in the previous step
