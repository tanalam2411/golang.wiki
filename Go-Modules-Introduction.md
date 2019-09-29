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
To do
1) https://golang.org/doc/go1.13#modules
2) https://sum.golang.org/
3) https://golang.org/cmd/go [All module related topics]
4) https://go.googlesource.com/proposal/+/master/design/24301-versioned-go.md


