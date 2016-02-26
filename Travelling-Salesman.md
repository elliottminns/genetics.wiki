# Travelling Salesman

The Travelling Salesman is a classic NP-Hard problem.

In our example we're going to use a 10 city problem which has a search space of 3,628,800

## Setting up

First create a directory called `TS` and change into it

```
$ mkdir TS

$ cd TS
```

Then create your Package.swift file and add the below code:

```
Package.swift
```

```swift
import PackageDescription

let package = .Package(name: "TS",
    dependencies: [
        .Package(url: "https://github.com/elliottminns/genetics.git", majorVersion: 0)
    ]
)
```