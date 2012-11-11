## Language
The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY, and OPTIONAL in this document are to be interpreted as described in RFC 2119.

## Goals
While it is possible to selectively get updates from a database through the _change API combined with a filter function, sometimes it would be more efficient to get them only on a limited set. This set could be easily obtained today using a view. The filter function needs to be reevaluated against each document every time _change is called, and therefore is prone to timeouts on the initial _change call if only very few documents are returned by the filter function out of a large database.

This change is especially important for the replication, since filtered replication isn't reliable (see timeout issue above). While it's totally possible to maintain a database per type of data or priority, using a view is a lot more efficient:

- less file descriptors use
- less memory
- maintenance of data easier.
- To do that we added to modified the view filter in CouchBD to allow anyone to get changes on a view using the view index.

## Usage

Getting view changes will be done on the URL `/<db>/_changes?filter=_view&view=<dname>/<viewname>`.

This handler is replacing the current one in CouchDB and is using real view results.

In extension to the [view query](http://rcouch.org/docs/api/design.html#querying-views-and-indexes), and [changes](http://rcouch.org/docs/changes.html) parameters the following may be used:


- `view_filter`: a filter function getting the doc. This function can be written in any languages defined in the language property of the design document and supported by the view server. The filter is just like any _changes filter functions and is placed in the filters property of the design document.

  function change(doc) {
  }
So, a typical changes call would look like this:

    /<db>/_changes?filter=_view&view=ddoc/viewname&key=somekey

> Note: Some builtins filters may be added.
> Example

    {
      "_id": "_design/ddoc",
      "language": "javascript",

       ...

      "views": {
           "by_owner": {
                "map": "function(doc) { if (doc.owner) emit(doc.owner, null); };
            }
       },

      "filter": {
         "filtername": "function(doc) { return true;}"
      }
    }
