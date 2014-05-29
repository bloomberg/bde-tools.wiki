# Introduction

This repository contains a collection of useful tools to help with the
development of the [BDE libraries](https://github.com/bloomberg/bde),
including:

* waf-based build tool
* bde_verify

## Waf-Based Build tool

This build tool builds on top of [waf](https://code.google.com/p/waf/) to
support building BDE-style repositories (including the open source BDE
libraries hosted on github).

For more details, please see the [BDE Waf Build Wiki](wiki/Waf-Build)

## bde_verify

This tool performs a variety of checks intended to foster improved adherence to
BDE design rules,
[coding standards](https://github.com/bloomberg/bde/wiki/bdestds.pdf), and
practices and to detect potential errors. It is built within the clang C++
compiler tool system, and therefore has access to proper syntax and type
information about the program it is examining, unlike text-based scanning
tools.
