## Browsing cores

The Cores tab lists all cores and their attributes in a table:

![Fields tab](https://raw.github.com/fengtan/sophie/wiki/master/imgs/cores.png)

Each column may be sorted by clicking on the header.

## Operations

| Image                                                                                         | Description                        |
|-----------------------------------------------------------------------------------------------|------------------------------------|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/refresh.png)|Refresh the list of cores from Solr |
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/add.png)    |Add a new core - you will need to provide the name, instance directory, data directory, config filename and schema filename of the new core|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/delete.png) |Delete an existing core - you will need to confirm before the deletion actually takes place|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/rename.png) |Rename a core|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/swap.png)   |Swap two cores - useful if you need to swap new content into production|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/reload.png) |Reload a core - this applies changes you may have made to solrconfig.xml or schema.xml on disk and saves you from restarting Solr|
|![Refresh](https://raw.github.com/fengtan/sophie/master/src/main/resources/toolbar/reload.png) |Reload all listed cores - useful if all cores share the same instance directory|

Note that some operations need a core to be selected and thus will be disabled until you click on one row.
