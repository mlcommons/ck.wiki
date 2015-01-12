''[[|Home]]''

== Minimal requirements ==
* Java RT or JAVA SDK (see [http://www.elasticsearch.org ElasticSearch] requirements)
* [http://www.elasticsearch.org ElasticSearch] running as web-service in background

== Usage ==

* Test indexing server: ''ck test index''
* Start using indexing: ''ck on index''
* Stop using indexing: ''ck off index''
* See status of indexing: ''ck show index''
* Delete all indexes: ''ck clean index''
* (Re)index all entries: ''ck add_index''

== Configuration ==
* It is possible to change indexing parameters by editing local kernel configuration as following:
** ''ck edit local:kernel:default''
*** Change/add the following dictionary variables:
 "index_host":"http://localhost", # Change hostname if ElasticSearch is installed on remote host
 "index_port":"9200",             # Change port
 "index_use_curl":"no"            # if 'yes', use curl instead of internal python Internet routines
