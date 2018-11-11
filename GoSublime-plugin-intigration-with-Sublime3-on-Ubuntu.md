## GoSublime plugin intigration with Sublime3 on Ubuntu

[GoSublime](https://github.com/DisposaBoy/GoSublime) 

Steps to add GoSublime plugin to Sublime 3:

1. Open Sublime editor
2. Click on `Preferences -> Browse Packages...`

It will open `/home/$USER/.config/sublime-text-3/Packages` directory

3) Open terminal at this location -> `/home/$USER/.config/sublime-text-3/Packages`
4) `~/.config/sublime-text-3/Packages$ git clone https://margo.sh/GoSublime`
5) Close and open Sublime editor
6) Go to Preferences -> `Package Settings -> GoSublime -> Settings - Default`

```
Add GOPATH entry here in "env": {}, 

Format -> "env": {"GOPATH": "go workplace path"} 

e.g -> "env": {"GOPATH": "/home/$USER/golang/series_one"},
```
Save it and again close and open Sublime editor


--------------------------------------------------------------------------------------------

Test it 

1) Create a file name `hello.go` in our workspace(your GOPATH location)

2) Write this code
```
package main

import "fmt"

func main() {

	fmt.Println("Hello world !!!")
	
}
```

3) Make default build system as GoSublime, click on `Tools -> Build System -> GoSublime`
4) Click on `Tools -> Build`
5) If will open a console, run command `go run hello.go` it should print `Hello world !!!`
```
# go run hello.go
[ `go run hello.go` | done ]
	Hello world !!!
```