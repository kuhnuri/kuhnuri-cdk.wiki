A custom worker for Kuhnuri is a Docker image that follows the convention:

* Environment variable `input` defines the source file URL. The worker is expected to download the resource for processing.
* Environment variable `output` defines the result file URL. The worker is expected to upload the results of the process to this resource.

The [go-worker](https://github.com/kuhnuri/go-worker) Go package contains utilities to reduce the amount of custom code that needs to be developed for custom workers. An example Docker image:

```Dockerfile
FROM golang:1.12.7 AS builder
WORKDIR $GOPATH/src/example
RUN go get -v -u github.com/kuhnuri/go-worker
COPY main.go .
RUN go build -a -o main .

FROM ubuntu:18.04
ENV LANG='en_US.UTF-8' LANGUAGE='en_US:en' LC_ALL='en_US.UTF-8'
WORKDIR /opt/app
COPY --from=builder /go/src/example .
ENTRYPOINT ["./example"]
```

Example `main.go`:

```go
package main

import (
  "fmt"
  kuhnuri "github.com/kuhnuri/go-worker"
  "io/ioutil"
  "log"
  "net/url"
  "os"
  "os/exec"
  "path/filepath"
)

func main() {
  src, err := url.Parse(os.Getenv("input"))
  if err != nil {
    log.Fatalf("Failed to parse input argument: %v", err)
  }
  if _, err := kuhnuri.DownloadFile(src, tmp); err != nil {
    log.Fatalf("Failed to download %s: %v", src, err)
  }

  tmp, err := ioutil.TempDir("", "tmp")
  if err != nil {
    log.Fatalf("Failed to create temporary directory: %v", err)
  }
  out, err := ioutil.TempDir("", "out")
  if err != nil {
    log.Fatalf("Failed to create temporary directory: %v", err)
  }
  if err := convert(tmp, out); err != nil {
    log.Fatalf("Failed to convert %s: %v", tmp, err)
  }

  dst, err := url.Parse(os.Getenv("output"))
  if err != nil {
    log.Fatalf("Failed to parse output argument: %v", err)
  }
  if err := kuhnuri.UploadFile(tmp, dst); err != nil {
    log.Fatalf("Failed to upload %s: %v", dst, err)
  }
}

func convert(dir string, out string) error {
  formats := map[string]string{
    ".png": ".jpg",
  }
  filepath.Walk(dir, func(src string, info os.FileInfo, err error) error {
    if to, ok := formats[filepath.Ext(src)]; ok {
      dst := kuhnuri.WithExt(src, to)
      fmt.Printf("INFO: Convert %s %s\n", src, dst)

      cmd := exec.Command("convert", src, dst)
      cmd.Stdout = os.Stdout
      cmd.Stderr = os.Stderr

      if err := cmd.Run(); err != nil {
        return fmt.Errorf("ERROR: Failed to convert: %v", err)
      }
    }
    return nil
  })
  return nil
}
```