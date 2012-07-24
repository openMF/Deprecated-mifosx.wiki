# Understanding Mifos Platform

One of the key concepts of the mifos x project is:

* The split between *platform* responsibilities and *client applications* built on top of the platform.

This page discusses the interesting parts of the *platform responsibilities*.

## Platform Summary

The key topics to talk about are:

* RESTful API
* Multi-tenant support

### RESTful API

The RESTful API is the public contract of the platform with the outside world. Its purpose is to support:
* Ability to develop client application on top of platform (talk with platform)
* Allow of other systems to integrate with the plastform capabilities