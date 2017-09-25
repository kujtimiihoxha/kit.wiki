## Table of content
 - [Service](#service)
 - [Endpoints](#endpoints)
 - [Transport](#transport)
 - [Middleware](#middleware)
 - [Wiring things together](#wiring-things-together)
 - [Add new methods to your service](#add-new-methods-to-your-service)
 - [Add new middleware](#add-new-middleware)

# Service
To create a new service run: 
```bash
kit n s hello
```
This will generate the service file `hello/pkg/service/service.go`
```go
package service

// HelloService describes the service.
type HelloService interface {
	// Add your methods here
	// e.x: Foo(ctx context.Context,s string)(rs string, err error)
}
``` 
Here you define your service methods
```go

// HelloService describes the service.
type HelloService interface {
	// Add your methods here
	Greeting(ctx context.Context, name string) (greeting string, err error)
}
```
And run : 
```bash
kit g s hello --dmw # creates a service with default middleware
```
Than the generator will modify `hello/pkg/service/service.go` and generate the following files:
 - `hello/pkg/service/middlware.go`
 - `hello/pkg/endpoint/` 
