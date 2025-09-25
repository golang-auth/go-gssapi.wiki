# What and Why

Note: This is a work in progress related to an unreleased dev version of this project.


This repository is part of the `golang-auth` GitHub organization. The goal of the organization is to provide high-quality, standards-compliant, native authentication libraries for the Go language. This specific repository (`go-gssapi`) provides [Generic Security Service Application Program Interface (GSSAPI)](https://datatracker.ietf.org/doc/html/rfc2743) functionality for Go.

GSSAPI is widely used in enterprise contexts, along with its cousins Kerberos and SASL, which are primary targets of the organization.

### Why This Project?

Previous attempts at implementing GSSAPI and Kerberos functionality for Go have been incomplete and incompatible, making it difficult for applications to switch implementations based on local policies. This project aims to provide flexible GSSAPI implementations and to specify a standard Go binding, similar to how [RFC 2744](https://datatracker.ietf.org/doc/html/rfc2744) specifies it for C and [RFC 2853](https://datatracker.ietf.org/doc/html/rfc2853) specifies it for Java.



### RFC-like Spec for Go

- [Go GSSAPI bindings spec](Golang-GSSAPI-bindings-specification)


## Getting started

There are two sets of developers involved in using the GSSAPI library:
1. **Service/Client Developers**: Those consuming Go-GSSAPI directly to provide GSSAPI protection.
2. **Binary Compilers**: Developers compiling the final binary that uses the service.

For example, maintainers of an LDAP library might include GSSAPI functionality. Their choice of GSSAPI implementation affects downstream developers who consume that LDAP library and may be subject to local policy or preferences.

By choosing Go-GSSAPI, the LDAP library developer codes against the interface defined here, giving consumers flexibility concerning the exact GSSAPI provider used in their final application.


### Using the interface

Code that makes use of GSSAPI primitives directly should install and import the interface definition:

```bash
 $ go get github.com/golang-auth/go-gssapi/v3
```

Import it in your Go code:


```go
package foo

import (
    gssapi "github.com/golang-auth/go-gssapi/v3"
)


// Foo provides some functionality to the caller
type Foo struct {
	gss gssapi.Provider
}

// Construct a Foo using the supplied GSSAPI provider name
func NewFoo(gssProvider string) Foo {
	return Foo{
		gss: gssapi.MustNewProvider(gssProvider),
	}
}

// Do a thing related to the Foo
func (f *Foo) DoThing() error {
	name, err := f.gss.ImportName("service@some.server", gssapi.GSS_NT_HOSTBASED_SERVICE)
	if err != nil {
		return err
	}
	defer name.Release()

	ctx, err := f.gss.InitSecContext(name)
	if err != nil {
		return err
	}
	defer ctx.Delete()

    <run the context initialization loop and use the context...>

	return nil
}

```


### Instantiating the Provider

It is good practice to allow the developer of the final application to specify the provider to use. In the example above, the provider name is passed to the `Foo` constructor, but there are other ways to achieve the same goal, such as:

- Conditional compilation based on build flags
- Use of compile flags, e.g., `go build -ldflags '-X main.gsslib=MY-PROVIDER'`

Example of provider instantiation:

```go
package main

import (
	"log"
	"mything/foo"
	_ "github.com/golang-auth/go-gssapi-c"
)

// default GSSAPI provider to use (the C bindings)
var gsslib = "github.com/golang-auth/go-gssapi-c"

func main() {
    // make a new Foo
	f := foo.NewFoo(gsslib)

    // do a thing..
	err := f.DoThing()
	if err != nil {
		log.Fatal(err)
	}

    ...
}
```
