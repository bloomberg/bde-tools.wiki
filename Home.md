<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Introduction](#introduction)
- [Waf-Based Build tool](#waf-based-build-tool)
- [bde_verify](#bde_verify)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Introduction

This repository contains a collection of useful tools to help with the
development of the [BDE libraries](https://github.com/bloomberg/bde),
including:

* [Waf-Based Build Tool](http://github.com/bloomberg/bde-tools/wiki/Waf-Build)
* bde_verify

#Waf-Based Build tool

This build tool builds on top of [waf](https://code.google.com/p/waf/) to
support building BDE-style repositories (including the open source BDE
libraries hosted on github).

For detail documentation, please see the [wiki](wiki/Waf-Build).

#bde_verify

This tool performs a variety of checks intended to foster improved adherence to
BDE design rules,
[coding standards](https://github.com/bloomberg/bde/wiki/bdestds.pdf), and
practices and to detect potential errors. It is built within the clang C++
compiler tool system, and therefore has access to proper syntax and type
information about the program it is examining, unlike text-based scanning
tools.
