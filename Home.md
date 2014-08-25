<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Introduction](#introduction)
- [Waf-Based Build System](#waf-based-build-system)
- [bde_verify](#bde_verify)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#BDE Tools

This repository contains a collection of useful tools to help with the
development of [BDE libraries](https://github.com/bloomberg/bde),
including:

* [Waf-Based Build System](http://github.com/bloomberg/bde-tools/wiki/Waf-Build)

##Waf-Based Build System

This repository provides a system, based on
[waf](https://code.google.com/p/waf/), for building code whose source files are
organized according to the
[BDE Style](https://github.com/bloomberg/bde-tools/wiki/BDE-Style-Repository).
This is the tool used to build the
[BDE libraries](https://github.com/bloomberg/bde).

For detail documentation, please see the
[Waf Build System Wiki](Waf-Build)

##bde_verify

`bde_verify` is a static analysis tool that verifies that source code adheres to the
[BDE coding standards](https://github.com/bloomberg/bde/wiki/Introduction-to-BDE-Coding-Standards).
It is built within the clang C++ compiler tool system, and therefore has
access to proper syntax and type information about the program it is
examining, unlike text-based scanning tools.

This tool lives under the `bde_verify` sub-directory, and depends on Clang and LLVM. A Makefile is provided to build the tool; see the `README` file in the top-level of the `bde_verify` directory for more details.

For detailed usage information, please see the [bde_verify wiki](bde_verify).
