When launching Sophie you will be prompted to select a connection type and enter a connection string:

![Connection dialog](https://raw.github.com/fengtan/sophie/wiki/master/imgs/connection.png)

Select "Direct HTTP" to talk directly to a Solr server via HTTP. The connection string will need to be the URL of that Solr server, for instance:
- http://localhost:8983/solr
- http://localhost:8983/solr/collection1

Select "SolrCloud" to connect to a ZooKeeper quorum. The connection string will need to be a comma separated list of host:port values followed by an optional chroot value that starts with a forward slash, for instance:
- localhost:9983
- host1:9983,host2:9983,host3:9983/mychroot

Upon successful connection, Sophie will open tabs depending on what endpoints can be reached.
