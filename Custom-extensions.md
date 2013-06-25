Due to the [changes](refactoring) in the couchdb source codes available in rcouch, extending your couchdb release is easy.

Built-in extensions are the following:

- [couch random doc](couch_randomdoc) handler
- [couch db updates](couch_dbupdates) handler
- [refuge spatial](https://github.com/refuge/refuge_spatial) - spatial indexer forked from geocouch
- [erica](http://github.com/benoitc/erica): a console tools to help you to manage and build your couchapps

Some External extensions are also available freely:

- [couch_es](https://github.com/refuge/couch_es) - An elasticsearch helper for couchdb based products (apache couchdb, bigcouch & refuge)
- [couch_dnssd](https://github.com/refuge/couch_dnssd) to make your node discoverable using Bonjour/DNS-SD.


To add a custom extension to your rcouch release, edit the [rebar.config](https://github.com/refuge/rcouch/blob/master/rebar.config) file and add it as a dependancy, then modify the [reltool.config](https://github.com/refuge/rcouch/blob/master/rel/reltool.config) to include it. If you need specific configuration you can also edit the [ini files templates](https://github.com/refuge/rcouch/tree/master/rel/files) and the [rcouch.config](https://github.com/refuge/rcouch/blob/master/rel/rcouch.config) to set the variables value in the templates.

> Not http config goes in [couch_httpd.ini](https://github.com/refuge/rcouch/blob/master/rel/files/couch_httpd.ini)
