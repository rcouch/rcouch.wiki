Welcome to the rcouch wiki!

# Rcouch ?

Rcouch is an alternative distribution of [Apache CouchDB](http://couchdb.apache.org) based for now on the  1.3 release. The goal of Rcouch is to provides a simple way to customize CouchDB to your needs and easily include it in your own architecture. Today you can embed couchdb in your Erlang Application or add your own extensions to it and deploy a static release on multiple platforms.

Rcouch supports the following platorms:

- Linux x86 & x86_64, armv5, armv7a, armv8
- Freebsd i386/amd64, OpenBSD i386/amd64 (netbsd not tested)
- Solaris
- MacOSX 10.7 and sup

Coming support:

- Windows
- Android (ndk8 and sup), iOS 7

Rcouch works with the R15x and R16x versions of [Erlang](http://www.erlang.org).

# Changes from Apache CouchDB

Main changes from Apache CouchDB are:

- [Refactoring of the codebase](refactoring) with a new release system based on [Erlang reltools](
http://www.erlang.org/doc/apps/reltool/) and [rebar](https://github.com/rebar/rebar), a separations of the applications allowing more custumisations and an improved statibiliy of CouchDB (better supervision). With this refactoring A release can be fully relocatable and is statically linked.

- [View changes](wiki/View-Changes) - 

# Hacking docs

- [Replication Algorithm](wiki/Replication-Algorithm)