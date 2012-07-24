# Understanding Mifos Platform

One of the key concepts of the mifos x project is:

* The split between *platform* responsibilities and *client applications* built on top of the platform.

This page discusses the interesting parts of the *platform responsibilities*.

## Platform Summary

The key topics to talk about are:

* RESTful API
* Multi-tenant support

### RESTful API

The RESTful API is the public contract of the platform with the outside world. The goal of this API is to empower developers to quickly get up to speed with the API so they can support:
* Client application development on top of platform
* Integrate other applications/systems with the platform capabilities

This API can be described as:
* *resource-oriented:* There is a set of resources applicable to the application domain (users, roles etc) and the domain of microfinance (clients, loans etc) but it is not an attempt at **pure REST**.

Some might say its: 
* *service-oriented:* You can look on the API as a clear defined set of services but it not an attempt at **pure SOA**.

Simply put:
* The RESTful API is a simple and pragmatic way of exposing the capabilities of the platform that are of use to client application developers and systems integrators. 