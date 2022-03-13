# Introduction

Typically how we coded in the past.

code -> build -> app artifact -> deploy -> libs/packages + runtime/middleware + vm guest os

With container platforms like kubernetes, this paradigma changes.

code -> build -> app artifact + libs/packages + runtime/middleware+container os -> deploy -> kubernetes + host os

why:
Deploy & run software in a repeatable and reliable manner across computers.

how:
packages dependencies with application. Standardize application packaging and runtime environment.

app and all dependencies -> build -> image (deployment artifact) -> run -> container (runtime instance)

Ecosystem:
- dockerfile
- jib
- paketo & cloud native buildpacks
- ...and more

Leep in mind:
- consistency
- speed
- security
- governance

# Dockerfile: Part 1
A dockerfile is simply a script.
- dockerfile commands
- launching the app
- tagging
- building context

Let's create a project directory, 
```
mkdir ./app
cd ./app
```

create a file main.go
```
package main

import (
  "fmt"
  "os"
)


func main(){
        if len(os.Args[1:]) == 0 {
                fmt.Println("USAGE: Provide a string and we'll say hello!")
        } else {
                arg := os.Args[1]
                fmt.Println("Hello, " + arg)
        }
}

```

Run ```go mod init example.com/hello-img```, and create a dockerfile.

```
FROM golang
LABEL maintainer="dcasota@gmail.com"
WORKDIR /workspace
COPY . .
RUN go install
ENTRYPOINT ["hello"]
CMD ["world"]
```

Run now ```docker build . -t hello-img```.

We can list all images with ```docker images```. 

This doesn't work yet:  
```docker run hello-img``` simply shows ```Hello, world!```, and ```docker run hello-img sunshine``` shows ```Hello, sunshine!```.

Instead there is an issue:
```docker run hello-img
docker: Error response from daemon: OCI runtime create failed: container_linux.go:380: starting container process caused: exec: "hello": executable file not found in $PATH: unknown.
ERRO[0028] error waiting for container: context canceled
```

Here some samples about tagging.
```
docker tag hello-img hello-img:1
docker images | grep hello
root@photon-f72a20e6dbfc [ ~/app ]# docker images | grep hello
hello-img               1                                                                  fc2322e40876                                                                                        19 minutes ago      807MB
hello-img               latest                                                             fc2322e40876                                                                                        19 minutes ago      807MB
root@photon-f72a20e6dbfc [ ~/app ]#
```
