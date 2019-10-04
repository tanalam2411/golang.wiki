**Minimal Version Selection**



The *version selection* problem is to define following four operations on build lists(list of modules and versions):

1) Construct the current build list.
2) Upgrade all modules to their latest versions.
3) Upgrade one module to a specific newer version.
4) Downgrade one module to a specific older version.


Low-Fidelity Builds:

Version selection algorithms:
1) `go get`: If local version use that one, else download the latest version.
2) `go get -u`: Always download the latest one.


*Minimal Version Selection*:

Assumes each module declares its own dependency requirements(list of minimum versions of other modules).
And modules are assumed that they are following Semantic Versioning. 

1) To construct the build list for a given target: start the list with the target itself, and then append each requirement's own build list. If a module appears in the list of multiple times, keep only the newest version.
2) To upgrade all modules to their latest versions: construct the build list, but read each requirement as if it requested the latest modules version.
3) To upgrade one module to a specific newer version: construct the non-upgraded build list and then append the new module's build list. If modules appears in the list multiple times, keep only the newest version.
4) To downgrade one module to a specific older version: rewind the required version of each top-level requirement until that requirement's build list no longer refers to newer versions of the downgraded module.
