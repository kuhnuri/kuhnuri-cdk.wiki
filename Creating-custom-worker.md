A custom worker for Kuhnuri is a Docker image that follows the convention:

* Environment variable `input` defines the source file URL. The worker is expected to download the resource for processing.
* Environment variable `output` defines the result file URL. The worker is expected to upload the results of the process to this resource.

The [go-worker](https://github.com/kuhnuri/go-worker) Go package contains utilities to reduce the amount of custom code that needs to be developed for custom workers. An example Docker image:

```Dockerfile
FROM golang:1.12.7 AS builder
WORKDIR $GOPATH/src/example
RUN go get -v -u github.com/kuhnuri/go-worker
COPY docker/main.go .
RUN go build -a -o main .

FROM ubuntu:18.04
ENV LANG='en_US.UTF-8' LANGUAGE='en_US:en' LC_ALL='en_US.UTF-8'
WORKDIR /opt/app
COPY --from=builder /go/src/example .
ENTRYPOINT ["./example"]
```