The default configuration file is located at `src/assets/files/default.config.json`. The reason for inserting this file into `assets` directory is to make it accessible after switching to the angular production mode.

***

The config file is a JSON file of keys and values. Allowed keys and values are:

**elastic_url**: _text_ server address of the elastic search.\
e.g.: `"http://elastic.example.com:9200"`

**elastic_indices** :  _array_ to make certain indices available include index names, an empty [] means no restriction.\
e.g.: `["earning-calls", "tweets"]`

**page_size**: _number_ page size to include in elastic search query.\
e.g.: `10`

**default_index** : _text_ the default index name for automatic selection when creating a new concept.\
e.g.: `"tweets"`
