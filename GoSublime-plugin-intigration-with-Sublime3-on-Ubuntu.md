## GoSublime plugin intigration with Sublime3 on Ubuntu

[GoSublime](https://github.com/DisposaBoy/GoSublime) 

Steps to add GoSublime plugin to Sublime 3:

1. Open Sublime editor
2. Click on Preferences -> Browse Packages...

It will open /home/$HOME/.config/sublime-text-3/Packages directory

3) Open terminal at this location -> /home/$USER/.config/sublime-text-3/Packages
4) ~/.config/sublime-text-3/Packages$ git clone https://margo.sh/GoSublime
5) Close and open Sublime editor
6) Go to Preferences -> Package Settings -> GoSublime -> Settings - Default

```
Add GOPATH entry here in "env": {}, 

Format -> "env": {"GOPATH": "go workplace path"} 

e.g -> "env": {"GOPATH": "/home/$USER/golang/series_one"},
```
Save it and again close and open Sublime editor