**Reproducible, Verifiable, Verified Builds**

- A *reproducible build` in one that, when repeated, produces the same result.
- A *verifiable build* is the one that records enough information to be precise about exactly how to repeat it.
- A *verified build* is the one that checks that it is using the expected source code.


**Reproducible Builds**:
- The `go.mod` file alone is enough to uniquely determine which module versions should be used for the build and that decision is stable even as new versions of a module are introduced into the ecosystem.
- Builds are reproducible by default because of minimal version selection. 

**Verifiable Builds**
- Get Go version Go binaries were built with.
```bash
$ go get -u rsc.io/goversion
go: finding rsc.io/goversion v1.2.0
go: downloading rsc.io/goversion v1.2.0
go: extracting rsc.io/goversion v1.2.0

$ ls -lsrt
total 2284
   4 -rw-rw-r-- 1 tan tan     142 Oct  1 08:16 hello.go
2272 -rwxrwxr-x 1 tan tan 2323647 Oct  1 08:23 hello
   4 -rw------- 1 tan tan     514 Oct  4 11:54 go.mod
   4 -rw------- 1 tan tan    2441 Oct  4 11:54 go.sum

$ goversion hello
hello go1.12.9
```

```bash
$ goversion /usr/bin
/usr/bin/containerd go1.10.4
/usr/bin/containerd-shim go1.10.4
/usr/bin/ctr go1.10.4
/usr/bin/docker go1.10.4
/usr/bin/docker-proxy go1.10.4
/usr/bin/dockerd go1.10.4
/usr/bin/dockerd-ce go1.10.4
/usr/bin/snap unknown Go version
/usr/bin/snapctl unknown Go version
```

Getting module version info from build:
```bash
$ goversion -m hello
hello go1.12.9
	path  github.com/you/hello
	mod   github.com/you/hello  (devel)
	dep   golang.org/x/text     v0.0.0-20170915032832-14c0d48ead0c
	dep   rsc.io/quote          v1.5.2
	dep   rsc.io/sampler        v1.3.0
```

The hash(h1) is also included alongside the version information:
```bash
$ goversion -mh hello
hello go1.12.9
	path  github.com/you/hello
	mod   github.com/you/hello  (devel)
	dep   golang.org/x/text     v0.0.0-20170915032832-14c0d48ead0c  h1:qgOY6WgZOaTkIIMiVjBQcw93ERBE4m30iBm00nkL0i8=
	dep   rsc.io/quote          v1.5.2                              h1:w5fcysjrx7yqtD/aO+QwRjYZOKnaM9Uh2b40tElTs3Y=
	dep   rsc.io/sampler        v1.3.0                              h1:7uVkIFmeBqHfdjD+gZwtXXI+RODJ2Wc4O7MPEh/QiW4=
```


**Verified Builds**

An author distributing a program in source form might want to let users verify that they are building it with exactly the expected dependencies. 

The `go.sum` file is a log of the hash of all versions ever countered: lines are only added, never removed.

Go checks that all downloaded modules used in a given build are consistent with entries already in the file(go.sum).
For example edit something in `go.sum` against `rsci.io/quote` hash:

```bash
$ go build
verifying rsc.io/quote@v1.5.2: checksum mismatch
	downloaded: h1:w5fcysjrx7yqtD/aO+QwRjYZOKnaM9Uh2b40tElTs3Y=
	go.sum:     h1:w5fcysjrx7yqtD/aO+QwRjYZOKnaM9Uh2b40tElTs3Y
```

Go compares the hashes in `go.sum` against hashes computed and saved  at module download time.

It is also useful to check that downloaded modules have not changed on the local machine since it was downloaded.

```bash
$ go mod verify
verifying rsc.io/quote@v1.5.2/go.mod: checksum mismatch
	downloaded: h1:LzX7hefJvL54yjefDEDHNONDjII0t9xZLPXsUe+TKr0=
	go.sum:     h1:LzX7hefJvL54yjefDEDHNONDjII0t9xZLPXsUe+TKr0
```

```bash
$ go get -u rsc.io/quote
verifying rsc.io/quote@v1.5.2/go.mod: checksum mismatch
	downloaded: h1:LzX7hefJvL54yjefDEDHNONDjII0t9xZLPXsUe+TKr0=
	go.sum:     h1:LzX7hefJvL54yjefDEDHNONDjII0t9xZLPXsUe+TKr0
```

If a source file changes, we can verify that also:
```bash
# make any changes 
$ sudo vi /home/tan/go/pkg/mod/rsc.io/quote@v1.5.2/quote.go

$ go mod verify
rsc.io/quote v1.5.2: dir has been modified (/home/tan/go/pkg/mod/rsc.io/quote@v1.5.2)
```

If we restore it again:
```bash
$ go mod verify
all modules verified
```

If cached zip files are modified after download, that gets verified too.
