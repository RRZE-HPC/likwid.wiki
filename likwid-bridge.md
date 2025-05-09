# Introduction

This tool can be used as a proxy application when using LIKWID
inside of containers.

`likwid-bridge` is a command line application that opens a UNIX file socket to wait for
connection attempts from a LIKWID library from within a container. It starts a
`likwid-accessD` instance outside of the container. All accesses of the LIKWID library inside
the container are sent to the bridge, which proxies it to the `likwid-accessD`.

# Usage

```
$ likwid-bridge <container run command>
```