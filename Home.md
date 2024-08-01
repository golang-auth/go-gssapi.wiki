# What and Why

THIS IS A WORK IN PROGRESS AN RELATED TO AN UNRELESAED DEV VERSION OF THIS PROJECT

This repository is part of the golang-auth Github organization.  The goal of the organization as a whole is to provide high quality standards compliant native authentication libraries for the Go language.  This repository provides [_Generic Security Service Application Program Interface_](https://datatracker.ietf.org/doc/html/rfc2743) (GSSPAI) functionality for Go.  GSSAPI is widely used in an enterprise context, and along with its cousins Kerberos and SASL, are primary targets of this project.

While there have been some attempts at GSSAPI and Kerberos functionality for Go, they have generally been incomplete and are not code-compatible so an application written for one implementation cannot easily switch to another that might be required by local policy.  This project is both a flexible implementation of GSSAPI but also aims to specify a standard Go binding in a similar way that [RFC 2744](https://datatracker.ietf.org/doc/html/rfc2744) has for the C language and [RFC 2853](https://datatracker.ietf.org/doc/html/rfc2853) has for Java.

* [Go GSSAPI bindings spec](Golang-GSSAPI-bindings-specification)