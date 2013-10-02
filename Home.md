# Rcouch ?

Rcouch is an alternative distribution of [Apache CouchDB](http://couchdb.apache.org) based for now on the  1.3 release. The goal of Rcouch is to provides a simple way to customize CouchDB to your needs and easily include it in your own architecture. Today you can embed couchdb in your Erlang Application or add your own extensions to it and deploy a static release on multiple platforms.

## supported platforms

Rcouch supports the following platorms:

- Linux x86 & x86_64, armv5, armv7a, armv8
- Freebsd i386/amd64, OpenBSD i386/amd64 (netbsd not tested)
- Solaris
- MacOSX 10.7 and sup

Coming support:

- Windows
- Android (ndk8 and sup), iOS 7

Rcouch works with the R15x and R16x versions of [Erlang](http://www.erlang.org).

# Installation 

Installation is pretty simple. Just run the command line:

    $ make
    $ make rel

and it will generate an rcouch folder in rel/rcouch. This release is fully relocatable, so you can put it where you want on your system.

To create package for your system run make package . For now we build packages for OSX, Debian, Redhat & Solaris.

More info on the [Installation](wiki/Installation) page.

# Changes from Apache CouchDB

Main changes from Apache CouchDB are:

- [Refactoring of the codebase](wiki/refactoring) with a new release system based on [Erlang reltools](
http://www.erlang.org/doc/apps/reltool/) and [rebar](https://github.com/rebar/rebar), a separations of the applications allowing more custumisations and an improved statibiliy of CouchDB (better supervision). With this refactoring A release can be fully relocatable and is statically linked.

- [View changes](wiki/View-Changes) - Rcouch offers you the possibility to get incremental view changes (ie using the `changes` API over a view index. View changes can be filtered using a javascript function or using the view parameters (you can get view changes for a key or a range).

- [View-based replication](wiki/Replication-with-view-changes) - You can incrementally replicate your documents using a view to filter them. This replication is based on the view changes

- [Include deleted documents in view results](wiki/View-Deleted-Documents)

- [Validate documents on read](wiki/Validate-documents-on-read) -  Validate if the document can be read by the current user.

- [Write-only databases](wiki/Write-only-databases) - Only admins and some readers are able to read a database.

- [Filter returned fields in changes results](wiki/Couch-changes#filter-fields-in-included-doc-when-returned-from-a-_changes) 

- [Improved logging](wiki/logging) - new logging system using Lager with more granularity in logs

- [More stats](wiki/rcouch-metrics) - more statistics in rcouch

- Some [Optimisations and internal changes](wiki/Source-Code-Changes) in the source code. This changes has been added upon the time to fix issues or optimize some processing based on the user and customers feedback.

- [Custom extensions](wiki/Custom-Extensions) - It is easy to add custom extensions to your build using the rcouch system. Extensions built-in for rcouch are [_random_docs](wiki/couch_randomdoc) and [_db_updates](wiki/couch_dbupdates). Some others extensions are available in the [refuge projects](http://github.com/refuge).

# Hacking docs

- [Replication Algorithm](wiki/Replication-Algorithm)