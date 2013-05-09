To keep things simple yet powerful, we've put the database, the data indexer and the file storage behind a single entity called the **Data System**. It's a daemonized NodeJS application you can request to manage persistance.

# How to query the datasystem ? 

* You can use our ODM: a good example can be found in the "[[Tutorial : the bookmark application]]" when we tackle the backend part using the jugglindb-adapter. The adapter API is described in [here] (https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/README.md#usage). and you can find another example in the tests [here](https://github.com/mycozycloud/jugglingdb-cozy-adapter/blob/master/tests.coffee#L39).

* You can also directly use the [Rest API](https://github.com/mycozycloud/cozy-data-system/wiki/Api) via an HTTP client.

All the informations about the Data System are on [[its wiki|https://github.com/mycozycloud/cozy-data-system/wiki]].

