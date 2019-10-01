**Go Modules - Introduction**


[Stable APIs](http://labix.org/gopkg.in):
- Versioning (vMAJOR[.MINOR[.PATCH]]), for easier understanding - (vBREAKER[.FEATURE[.PATCH]])
- No incompatible changes should be done to the package without also changing the MAJOR version, so that packages and applications that import the package can continue to work over time without being affected by broken dependencies.

Scenarios in which its better to consider changing the MAJOR version:
- Removing or renaming any exposed name(function, method, type, etc)
- Adding, removing or renaming methods in an interface.
- Adding a parameter to a function, method, or interface
- Changing the type of a parameter or result in a function, method, or interface.
- Changing the number of results in a function, method, or interface.

Following modifications are Fine without a major version change:
- Adding exposed names(function, method, type, etc)
- Renaming a parameter or result of a function, method, or interface.

**Version Zero (v0)**
Immature packages that doesn't offer any API stability guarantees.

___________________________________________________________________
Proposal -
1) *Import compatibility rule* - Newer versions of a package with a given import path should be backwards-compatible with older versions.
2) *Minimal version selection* - To choose which package versions are used in a given build.
3) *Go module* - A group of packages versioned as a single unit and that declare the minimum requirements that must be satisfied by their dependencies. 
4) Define how to retrofit all this into the existing go command.

___________________________________________________________________
**Go Module**
- Is a collection of packages sharing common import path prefix(module path).
- Module is the unit of versioning, and module versions are written as semantic version strings.
- `go.mod` - contains minimum version requirements of other modules it depends on.
- A build of a module itself will always use the specific versions of required dependencies listed in the `go.mod` file.
  - As a part of larger build, it will only use a newer version if something else in the build requires it.
- It is encouraged to tag releases with `semantic` versions. 
- Go modules also supports referring to specific commit but not recommended.
  - It names untagged commits with format `v0.0.0-yyyymmddhhmmss-commit`.
- Modules are always zip archives served over HTTP. 
- Build commands, like `go build, go install, go run, go test` will resolve new dependencies on demand, all require is to add an import to the Go source code and build the code.
- End of `GOPATH` as a required place to work on Go code.

Note:-
As `go.mod` file includes the full module path and also defines the version of every dependency in use, a directory with `go.mod` file marks the root of a directory tree that serves as a self-contained work space, separate from any other such directories.










___________________________________________________________________
To do
1) https://golang.org/doc/go1.13#modules
2) https://sum.golang.org/
3) https://golang.org/cmd/go [All module related topics]
4) https://go.googlesource.com/proposal/+/master/design/24301-versioned-go.md
5) https://blog.golang.org/using-go-modules


