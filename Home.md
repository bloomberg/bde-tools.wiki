<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Introduction](#introduction)
- [Waf-Based Build System](#waf-based-build-system)
- [Future Plans](#future-plans)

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
[BDE Style](https://github.com/bloomberg/bde-tools/wiki/BDE-Style-Repository.md).
This is the tool used to build the
[BDE libraries](https://github.com/bloomberg/bde).

For detail documentation, please see the
[Waf Build System Wiki](http://github.com/bloomberg/bde-tools/wiki/Waf-Build)

##Future Plans

The following tools will be made available in the near future:

* bde_verify

  `bde_verify` is a static analysis tool that verifies that source code adheres
  to the
  [BDE coding standards](https://github.com/bloomberg/bde/wiki/Introduction-to-BDE-Coding-Standards).
  It is built within the clang C++ compiler tool system, and therefore has
  access to proper syntax and type information about the program it is
  examining, unlike text-based scanning tools.
