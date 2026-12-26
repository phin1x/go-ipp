# go-ipp

[![Version](https://img.shields.io/github/v/release/phin1x/go-ipp?label=Version)](https://github.com/phin1x/go-ipp/releases)
[![Documentation](https://img.shields.io/badge/go.dev-reference-007d9c?logo=go&logoColor=white)](https://pkg.go.dev/github.com/phin1x/go-ipp?tab=doc)
[![Go Report Card](https://goreportcard.com/badge/github.com/phin1x/go-ipp)](https://goreportcard.com/report/github.com/phin1x/go-ipp)
[![Licence](https://img.shields.io/github/license/phin1x/go-ipp.svg)](https://github.com/phin1x/go-ipp/blob/master/LICENSE)

## Go Get

To get the package, execute:
```
go get github.com/phin1x/go-ipp
```

## Features

* only depends on the standard go library (only dependency is for testing)
* basic ipp 2.0 compatible Client
* extended client for cups server
* create custom ipp requests
* parse ipp responses and ipp control files

## Example

### Print a file with the IPP client

```go
package main

import (
    "context"
    "fmt"
    "os"

    ipp "github.com/phin1x/go-ipp"
)

func main() {
    // create a new IPP client
    client := ipp.NewIPPClient("printserver", 631, "user", "password", true)

    // print file
    jobID, err := client.PrintFile("/path/to/file", "my-printer", map[string]any{})
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to print: %v\n", err)
        os.Exit(1)
    }

    fmt.Printf("job submitted with ID %d\n", jobID)
}
```

### Print with context and custom job attributes

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"

    ipp "github.com/phin1x/go-ipp"
)

func main() {
    client := ipp.NewIPPClient("printserver", 631, "user", "password", true)

    // create context with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    // specify job attributes
    jobAttrs := map[string]any{
        ipp.AttributeMediaSizeName:       "IsoA4210x297mm",
        ipp.AttributeSides:               "two-sided-long-edge",
        ipp.AttributePrintQuality:        5, // 5 = highest quality (enum value)
    }

    jobID, err := client.PrintFileContext(ctx, "/path/to/file", "my-printer", jobAttrs)
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to print: %v\n", err)
        os.Exit(1)
    }

    fmt.Printf("job %d submitted\n", jobID)
}
```

### Use the CUPS client for CUPS-specific operations

```go
package main

import (
    "context"
    "fmt"
    "os"
    "time"

    ipp "github.com/phin1x/go-ipp"
)

func main() {
    // create a new CUPS client
    client := ipp.NewCUPSClient("cups-server", 631, "admin", "password", true)

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    // get list of printers
    printers, err := client.GetPrintersContext(ctx, nil)
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to get printers: %v\n", err)
        os.Exit(1)
    }

    for name, attrs := range printers {
        fmt.Printf("printer: %s\n", name)
        if state, ok := attrs[ipp.AttributePrinterState]; ok && len(state) > 0 {
            fmt.Printf("  state: %v\n", state[0].Value)
        }
    }

    // pause and resume a printer
    if err := client.PausePrinter("my-printer"); err != nil {
        fmt.Fprintf(os.Stderr, "failed to pause printer: %v\n", err)
        os.Exit(1)
    }

    if err := client.ResumePrinter("my-printer"); err != nil {
        fmt.Fprintf(os.Stderr, "failed to resume printer: %v\n", err)
        os.Exit(1)
    }

    // print a test page
    jobID, err := client.PrintTestPage("my-printer")
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to print test page: %v\n", err)
        os.Exit(1)
    }

    fmt.Printf("test page submitted with job ID %d\n", jobID)
}
```

### Craft and send a custom request

```go
package main

import (
    "bytes"
    "context"
    "fmt"
    "io"
    "net/http"
    "os"
    "time"

    ipp "github.com/phin1x/go-ipp"
)

func main() {
    // define an IPP request
    req := ipp.NewRequest(ipp.OperationGetJobs, 1)
    req.OperationAttributes[ipp.AttributeWhichJobs] = "completed"
    req.OperationAttributes[ipp.AttributeMyJobs] = true
    req.OperationAttributes[ipp.AttributeFirstJobID] = 42
    req.OperationAttributes[ipp.AttributeRequestingUserName] = "fabian"

    // encode request to bytes
    payload, err := req.Encode()
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to encode request: %v\n", err)
        os.Exit(1)
    }

    // send IPP request to remote server via HTTP
    httpReq, err := http.NewRequestWithContext(
        context.Background(),
        "POST",
        "http://my-print-server:631/printers/my-printer",
        bytes.NewBuffer(payload),
    )
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to create request: %v\n", err)
        os.Exit(1)
    }

    // set IPP headers
    httpReq.Header.Set("Content-Length", fmt.Sprintf("%d", len(payload)))
    httpReq.Header.Set("Content-Type", ipp.ContentTypeIPP)

    httpClient := &http.Client{
        Timeout: 10 * time.Second,
    }
    httpResp, err := httpClient.Do(httpReq)
    if err != nil {
        fmt.Fprintf(os.Stderr, "request failed: %v\n", err)
        os.Exit(1)
    }
    defer httpResp.Body.Close()

    // response must be 200 for a successful operation
    // other possible HTTP codes are:
    // - 500 -> server error
    // - 426 -> server requests an encrypted connection
    // - 401 -> forbidden -> need authorization header or user is not permitted
    if httpResp.StatusCode != http.StatusOK {
        fmt.Fprintf(os.Stderr, "non-200 response from server: %d\n", httpResp.StatusCode)
        os.Exit(1)
    }

    // decode IPP response
    resp, err := ipp.NewResponseDecoder(httpResp.Body).Decode(nil)
    if err != nil {
        fmt.Fprintf(os.Stderr, "failed to decode response: %v\n", err)
        os.Exit(1)
    }

    // check if the response status is "ok"
    if err := resp.CheckForErrors(); err != nil {
        fmt.Fprintf(os.Stderr, "IPP error: %v\n", err)
        os.Exit(1)
    }

    // do something with the returned data
    for _, job := range resp.JobAttributes {
        fmt.Printf("job attributes: %v\n", job)
    }
}
```

## Licence

Apache Licence Version 2.0

