The default configuration file is located at `src/assets/files/default.config.json`. The reason for inserting this file into `assets` directory is to make it accessible after switching to the angular production mode.

***

The config file is a JSON file of keys and values. Allowed keys and values are:

### Elastic config
**elastic_url**: _text_ server address of the elastic search.\
e.g.: `"http://elastic.example.com:9200"`

**elastic_indices** :  _array of texts_ to make certain indices available include index names, an empty [] means no restriction.\
e.g.: `["earning-calls", "tweets"]`

### Elastic query
**page_size**: _number_ page size to include in elastic search query.\
e.g.: `10`

**default_index**: _text_ the default index name for automatic selection when creating a new concept.\
e.g.: `"tweets"`

**default_fields**: _array of texts_  default selected data columns.\
e.g.: `["text"]`

**default_types**: _array of texts_ default types.\
e.g.: []
**default_query**: _text_ default query to search.\
e.g.: `"compensation"`

**default_breadth** : _number_ default breadth.\
e.g.: 15
**default_certainty**: _number_ default certainty.\
e.g.: 1
**default_depth**: _number_ default depth.\
**min_breadth** : _number_ min breadth.\
e.g.: 1

**max_breadth** : _number_ max breadth.\
e.g.:50
**min_certainty**: _number_ min certainty.\
e.g.: 1

**max_certainty**: _number_ max certainty.\
e.g.: 10

**min_depth**: _number_ min depth.\
e.g.: 0

**max_depth**: _number_  max depth.\
e.g.: 15

### Visual components
  "//hide*": "controls visual components",
**hideSources**: _boolean_ false,
**hideTypes**: _boolean_ false,
**hideOptions**: _boolean_ false,

### Analytics
**analytics_enabled**: _boolean_ true,
**track_mouse_movement_enabled**: _boolean_ true,
**track_mouse_customdimension_id**: _number_ 1,
**track_mouse_movement_trigger**: _pre-defined text_ "minitems","//accepted values":"interval/minitems",
**track_mouse_movement_interval**: _number_ 5,"//in seconds":"should be > 0",
**track_mouse_movement_minitems**: _number_ 200,"//minimum positions to send":"should be > 0"

