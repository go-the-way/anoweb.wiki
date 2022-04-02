_**Welcome to the anoweb Examples wiki!**_

# Overview
- [hello world](#helloworld)













## helloworld

```go
package main

import (
	"fmt"
	"io/ioutil"
	"net/http"
	"time"

	a "github.com/go-the-way/anoweb"
	actx "github.com/go-the-way/anoweb/context"
)

func main() {
	go func() {
		time.AfterFunc(time.Second, func() {
			response, _ := http.Get("http://localhost:9494")
			resp, _ := ioutil.ReadAll(response.Body)
			fmt.Println(string(resp))
		})
	}()
	a.Default.Get("/", func(ctx *actx.Context) { ctx.Text("Hello world") }).Run()
}
```