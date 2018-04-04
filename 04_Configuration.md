# Configuration

## Default Configuration

The default configuration file is located at `src/assets/files/default.config.json`. The reason for inserting this file into `assets` directory is to make it accessible after switching to the angular production mode.

## Custom Configuration

It is possible to have different config file and use each based on the application or scenario. You can load a cusom config file by placing it into `src/assets/files`. For example:\
`src/assets/files/demo.config.json`

Then, pass the file name (without extension) as a query string. For example:\
`http://yourserver/?config=demo`

***

The config file is a JSON file of keys and values. Allowed keys and values are:

## Elastic config

**elastic_url**: _text_ server address of the elastic search.\
e.g.: `"http://elastic.example.com:9200"`

**elastic_indices** :  _array of texts_ to make certain indices available include index names, an empty [] means no restriction.\
e.g.: `["earning-calls", "tweets"]`

## Elastic query

**page_size**: _number_ quantity of items of each page for paganiation in the Data pane.\
e.g.: `10`

**default_index**: _text_ the default index name for automatic selection when creating a new concept.\
e.g.: `"tweets"`

**default_fields**: _array of texts_  default selected data columns.\
e.g.: `["text"]`

**default_types**: _array of texts_ default types.\
e.g.: `[]`
**default_query**: _text_ default query to search.\
e.g.: `"compensation"`

**default_breadth** : _number_ default breadth.\
e.g.: `15`
**default_certainty**: _number_ default certainty.\
e.g.: `1`
**default_depth**: _number_ default depth.\
**min_breadth** : _number_ min breadth.\
e.g.: `1`

**max_breadth** : _number_ max breadth.\
e.g.: `50`
**min_certainty**: _number_ min certainty.\
e.g.: `1`

**max_certainty**: _number_ max certainty.\
e.g.: `10`

**min_depth**: _number_ min depth.\
e.g.: `0`

**max_depth**: _number_  max depth.\
e.g.: `15`

## Visual components

**hideSources**: _boolean_ hide or show source from the concept control panel.\
**hideTypes**: _boolean_ hide or show types from the concept control panel.\
**hideOptions**: _boolean_ hide or show options from the concept control panel.\

## Analytics

**analytics_enabled**: _boolean_ enable or disable event tracking analytics.\
**track_mouse_movement_enabled**: _boolean_ enable or disable tracking mouse movements.\1
**track_mouse_customdimension_id**: _number_. the id of custom dimension for mouse event data in Matomo. More info \
e.g.: `1`
**track_mouse_movement_trigger**: _pre-defined text_ determines the event type to send mouse movement data to Matomo. Currently only "minitems" is accepted. It means when collected mouse data reaches a certain number, send data to the Matomo.\
**track_mouse_movement_minitems**: _number_ minimum mouse cursor positions to send to the Matomo.\
e.g.: `200`
