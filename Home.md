_**Welcome to the anoweb wiki!**_

```
                                    _
                                   | |
 _____  ____    ___   _ _ _  _____ | |__
(____ ||  _ \  / _ \ | | | || ___ ||  _ \ 
/ ___ || | | || |_| || | | || ____|| |_) )
\_____||_| |_| \___/  \___/ |_____)|____/ 

::anoweb:: 

The lightweight and powerful web framework using the new way for Go. Another go the way.

{{ Version @VER }}

{{ Powered by go-the-way }}

{{ https://github.com/go-the-way/anoweb }}

```

[![CircleCI](https://circleci.com/gh/go-the-way/anoweb/tree/main.svg?style=shield)](https://circleci.com/gh/go-the-way/anoweb/tree/main)
[![codecov](https://codecov.io/gh/go-the-way/anoweb/branch/main/graph/badge.svg?token=8MAR3J959H)](https://codecov.io/gh/go-the-way/anoweb)
[![Go Report Card](https://goreportcard.com/badge/github.com/go-the-way/anoweb)](https://goreportcard.com/report/github.com/go-the-way/anoweb)
[![GoDoc](https://pkg.go.dev/badge/github.com/go-the-way/anoweb?status.svg)](https://pkg.go.dev/github.com/go-the-way/anoweb?tab=doc)
[![Release](https://img.shields.io/github/release/go-the-way/anoweb.svg?style=flat-square)](https://github.com/go-the-way/anoweb/releases)

# Overview

- [Install](#Install)
- [Examples](https://github.com/go-the-way/anoweb/wiki/Examples)
- [Quickstart](#Quickstart)
- [Application](https://github.com/go-the-way/anoweb/wiki/Application)
- [Configuration](https://github.com/go-the-way/anoweb/wiki/Configuration)
- [Router](https://github.com/go-the-way/anoweb/wiki/Router)
- [GroupRouter](https://github.com/go-the-way/anoweb/wiki/GroupRouter)
- [Middleware](https://github.com/go-the-way/anoweb/wiki/Middleware)
- [Session](https://github.com/go-the-way/anoweb/wiki/Session)
- [Render](https://github.com/go-the-way/anoweb/wiki/Render)
- [Dependencies](./Dependencies)
- [Thanks](#Thanks)

## Install

```bash

#  enable Go mod
go env -w "GO111MODULE=on"

# set Go mod proxy
go env -w "GOPROXY=https://goproxy.cn,direct"

# require anoweb pkg
go get github.com/go-the-way/anoweb@latest

```

## Quickstart


```bash

# into user's Desktop dir
cd ~/Desktop

# mkdir your app dir
mkdir webapp

# into your app dir
cd webapp

# init go mod
go mod init webapp

# create main.go
cat>main.go<<EOF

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

EOF

# gofmt main.go
gofmt.exe -w main.go

# download pkg
go mod tidy

# run your app
go run .

```

## Dependencies

- Testing

	[testify](https://github.com/stretchr/testify)

- Validation

	[validator](https://github.com/go-the-way/validator)


## Thanks

Thanks [Jetbrains Opensource](https://jb.gg/OpenSource) License.
