Apart changes documented in the [refactoring](refactoring) page, the couch_core in rcouch  has the following changes from Apache CouchDB:

## couch_collate nif

Instead of using a driver, couchdb is using a [NIF](http://www.erlang.org/doc/tutorial/nif.html) to handle the collation. [couch_collate](https://github.com/refuge/couch_core/blob/master/apps/couch/c_src/couch_collate/couch_collate.c) (and it's [erlang part](https://github.com/refuge/couch_core/blob/master/apps/couch/src/couch_collate.erl)) is replacing the couchdb driver and couch_ejson_compare

## Changes in core

- Remove the ref counting coded that used process links and a gen_server 
  to manage when databases are idle. This is important ground work for the refactoring of couch_server which relies on having a sane interface to managing database. 
- Backport from BigCouch that changes the behaviour of couch_server to 
  be more performant as well as be more robust under heavyload. 
- Simplify the authentication cache. 
- [Jiffy](http://github.com/davisp/jiffy) from @davisp is replacing ejson to parse JSON,

## changes in couch_httpd

replace the mochiweb acceptor loop by its [own](https://github.com/refuge/couch_core/blob/master/apps/couch_httpd/src/couch_httpd_protocol.erl) and is using [ranch](http://github.com/refuge/ranch) for that. This changes has been done to improve the reliability of the HTTP layer under the load resulting in less FDs leaks and a better supervision of the processes.

## changes in logging

[lager](http://github.com/basho/lager) is replacing couch_log to add more granularity and significant performance improvements in logging.