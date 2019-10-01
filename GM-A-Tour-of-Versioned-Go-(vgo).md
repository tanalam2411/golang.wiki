**A Tour of Versioned Go (vgo)**

Installing vgo:
```bash
$ go get -u golang.org/x/vgo
```

Create dir outside of `GOPATH/src` tree:
```bash
tanveer/golang/src/golang$ mkdir hello
tanveer/golang/src/golang$ cd hello/
tanveer/golang/src/golang/hello$ vim hello.go

# $ cat hello.go
package main // import "github.com/tanalam2411/golang/hello"

import (
        "fmt"
        "rsc.io/quote"
)

func main() {
    fmt.Println(quote.Hello())
}
```

Creating `go.mod` file to mark the root of this module, and then build and run:
```bash
$ echo > go.mod
$ vgo build
$ ./hello
```


Listing full set of modules required by a build:
```bash
$ vgo list -m
```

Check for updated packages:
```bash
$ vgo list -m -u
```

First time when we do `vgo get $package` it gets the latest one, and then it uses the same pulled package for each build until it is being updated later on.

To update package with latest just do `vgo get $package` again and it will pull the latest one again.

To test all:
```bash
$ vgo test all
```

To test specific package
```bash
$ vgo test $package
```

Upgrade all modules needed by build:
```bash
$ vgo get -u
```

Downgrading:
1) listing available tagged versions:
```bash
$ vgo list -t $package
```

2) Downgrading:
```bash
$ vgo get $package@vX.X.X
```


Remove a dependency:
```bash
$ vgo get $package@none
```


Excluding: A package's specific version
```bash

$ echo 'exclude $package vX.X.X' >>go.mod
$ vgo list -t $package
```
Note: Exclusions only apply to builds of the current module. 


Replacing:
```bash
$ git clone http://github.com/user/package

# make you're changes
```

Then replace the real package by adding a replacement directive to go.mod:
```bash
$ echo 'replace $package vX.X.X => local/package' >>go.mod
```

Or replacing it with other package:
```bash
$ echo 'replace package vX.X.X => github.com/other/package vY.Y.Y >>go.mod
```




_____________________________________________________________________________
Refs:
1) https://research.swtch.com/vgo-tour