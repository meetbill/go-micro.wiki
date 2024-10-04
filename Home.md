Welcome to the go-micro wiki!

> main.go
```
package main

import "go-micro.dev/v5"
import "context"

type Request struct {
	Name string `json:"name"`
}

type Response struct {
	Message string `json:"message"`
}

type Helloworld struct{}

func (h *Helloworld) Greeting(ctx context.Context, req *Request, rsp *Response) error {
	rsp.Message = "Hello " + req.Name
	return nil
}

func main() {
	// create a new service
	service := micro.NewService(
		micro.Name("helloworld"),
		micro.Handle(new(Helloworld)),
	)

	// initialise flags
	service.Init()

	// start the service
	service.Run()

}
```

执行
```
$ go run main.go
2024-10-04 23:35:53  file=ceshi/main.go:32 level=info Starting [service] helloworld
2024-10-04 23:35:53  file=v5@v5.3.0/service.go:98 level=info Transport [http] Listening on 0.0.0.0:11417
2024-10-04 23:35:53  file=v5@v5.3.0/service.go:98 level=info Broker [http] Connected to 127.0.0.1:29364
2024-10-04 23:35:53  file=server/rpc_server.go:562 level=info Registry [mdns] Registering node: helloworld-0663542b-ec23-48c1-829a-fd26cba22caf
```
```
$ curl -XPOST      -H 'Content-Type: application/json'      -H 'Micro-Endpoint: Helloworld.Greeting'      -d '{"name": "alice"}'       http://localhost:11417
{"message":"Hello alice"}
$ curl -XPOST      -H 'Content-Type: application/json'      -H 'Micro-Endpoint: Helloworld.Greeting'      -d '{"name": "alicexxx"}'       http://localhost:29364
{"id":"go.micro.broker","code":500,"detail":"Topic not found","status":"Internal Server Error"}
```