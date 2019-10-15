**Defining Go Modules**

Commits are tagged in format - `v0.0.0-yyyymmddhhmmss-commitId`

`go.mod` file:
- When vgo is run in a directory, it looks in the current directory and then successive parents to find the go.mod marking the root.

- Each line holds a single directive, which is a single verb (module, require, exclude, or replace, as defined by minimum version selection), followed by arguments:
  ```bash
  module "my/thing"
  require "other/thing" v1.0.2
  require "new/thing" v2.3.4
  exclude "old/thing" v1.2.3
  replace "bad/thing" v1.4.5 => "good/thing" v1.4.5
  ```
