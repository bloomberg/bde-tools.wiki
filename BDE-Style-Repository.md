<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Introduction](#introduction)
- [BDE Physical Code Organization](#bde-physical-code-organization)
- [BDE Metadata](#bde-metadata)
  - [Mem File](#mem-file)
  - [Dep File](#dep-file)
  - [Options File Format](#options-file-format)
    - [Rule Commands](#rule-commands)
    - [UPLID](#uplid)
    - [UFID](#ufid)
    - [Variable Expansion](#variable-expansion)
    - [Processing Order](#processing-order)
  - [Opts and Defs Files](#opts-and-defs-files)
  - [Cap File](#cap-file)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

#Introduction

For a repository to be buildable with the [Waf-Based Build System](http://github.com/bloomberg/bde-tools/wiki/Waf-Build), it must have the
following characteristics:

* __Must__ follow the
  [BDE Physical Code Organization Guidelines](https://github.com/bloomberg/bde/wiki/physical-code-organization#physical-code-organization). This
  also briefly summarized in the BDE Physical Code Organization section below.

* __Must__ provide 2 metadata files, `mem` and `dep`, for each package group or
  package to define the members and dependencies respectively of that package
  group or package.

* Can __optionally__ provide 3 metadata files, `opts`, `defs`, and `cap`, to
  define the build options, external build definitions, and build capabilities
  of each package group or package respectively.

#BDE Physical Code Organization

The source code must be organized into 3 hierarchical levels of aggregation (in
order from smallest to largest): components, packages, and package groups.
A package comprises a set of components; a package group comprises a set of
packages.

* A package group is a directory physically located at the path
  `<repo_root>/groups/<package_group_name>`.  The package group directory
  contains packages as sub-directories.

* A package is a directory physically located at the path
  `<repo_root>/groups/<package_group_name>/<package_name>`. The package
  directory contains source files associated with its components.

* A component comprises a header (.h) file, its implementation (.cpp) file, and
  an associated test driver (.t.cpp) file.

For example, suppose that we have a BDE-style repository containing two package
groups, `gr1` and `gr2`.  `gr1` contains 2 packages `gr1p1` and `gr1p2`, and
`gr2` contains 1 package `gr2p1`.  `gr1p1` contains 2 components `gr1p1_a` and
`gr1p1_b`; `gr1p2` contains 1 component `gr1p2_a`; `gr2p1` contains 1 component
`gr2p1_a`.  The repository should have the following files and directory
structures:

```
 |--groups
    |--gr1
    |  |--gr1p1
    |  |  |--gr1p1_a.h
    |  |  |--gr1p1_a.cpp
    |  |  |--gr1p1_a.t.cpp
    |  |  |
    |  |  |--gr1p1_b.h
    |  |  |--gr1p1_b.cpp
    |  |  |--gr1p1_b.t.cpp
    |  |--gr1p2
    |  |  |--gr1p2_a.h
    |  |  |--gr1p2_a.cpp
    |  |  |--gr1p2_a.t.cpp
    |--gr2
       |--gr2p1
          |--gr2p1_a.h
          |--gr2p1_a.cpp
          |--gr2p1_a.t.cpp
```

By convention, the name of a package group should be a mnemonic exactly three
characters long. The name of a package should be prefixed with the name of the
package group and should also be a mnemonic no longer than six characters. The
name of the component should be prefixed by the name of the package followed an
`_`. All of the names should be in lower case.  For example, in the BDE
libraries, `bslma_allocator` is the name of a component in the `bslma` package,
which is part of the `bsl` package group.

For more details on naming conventions and design rules of components,
packages, and package groups, please see
[BDE Physical Code Organization Guidelines](https://github.com/bloomberg/bde/wiki/physical-code-organization#physical-code-organization).

#BDE Metadata

There are 5 types of metadata that can be applied to either package or package
group in a BDE-style repository.  Two types of metadata are required:

* `mem`

    Define the members of a package or package group.

* `dep`

    Define the dependencies of a package or package group.

And three types of metadata are optional:

* `opts`

    Define the build options used internally.

* `defs`

    Define the build options visible externally.

* `caps`

    Define the supported platform and build types.

Each type of metadata should be stored as a file in either the `package`
sub-directory in a package or the `group` sub-directory in a package group.  A
metadata file's name should begin with the package or package group to which it
applies, followed by a `.`, and finally followed by the type of the metadata.
For example, in the BDE libraries, the `mem` file of the package group `bsl` is
named `bsl.mem` and located at the path `<repo_root>/groups/bsl/group/bsl.mem`;
the `dep` file of the package `bslstl` is named `bslstl.dep` and located at the
path `<repo_root>/groups/bsl/group/bslstl.dep`.

##Mem File

A package `mem` file defines the list of member components in the package. A
package group `mem` file defines the list of member packages in the package
group.

The `mem` file format is a line separated text file. Each line contains a
single entry (a component or a package), blank lines are ignored, and portions
of a line can be commented out using the prefix `#`.

For example:
  * the .mem file for the bsl library: [bsl.mem](https://github.com/bloomberg/bde/blob/master/groups/bsl/group/bsl.mem)
  * the .mem file for the bslma library: [bslma.mem](https://github.com/bloomberg/bde/blob/master/groups/bsl/bslma/package/bslma.mem)

##Dep File
A `.dep` file describes the allowed dependencies for either a package or package-group. 
A package-group's `.dep` file describes the other package-groups that components within that
package-group may depend.  Similarly, a package's `.dep` file describes the other packages within the *same*
package-group which components within that package may depend.  Note that a package's .dep file should *not* refer to other package-groups, since the dependencies on other package-groups are inherited from the package-group level .dep file.

The `dep` file format is a line separated text file. Each line contains a
single entry (a package or a package group), blank lines are ignored, and
portions of a line can be commented out using the prefix `#`.

For example:
  * the .dep file for the bdl library: [bdl.dep](https://github.com/bloomberg/bde/blob/master/groups/bdl/group/bdl.dep)
  * the .dep file for the bslma library: [bslma.dep](https://github.com/bloomberg/bde/blob/master/groups/bsl/bslma/package/bslma.dep)

##Options File Format

`opts`, `defs`, and `cap` files are all written in the options file format.

The options file format comprises a set of option rules, processed from top to
bottom. Each rule contains a condition to match based on the platform and
configuration and modifies a variable (representing an option) if that
condition is met.

More accurately, a rule consists of five fields, which together provide the
criteria under which it applies, and the variable name and value it
contributes. In order, the five fields are:

1.  An optional command that describes how to combine the value with the
    accumulated value of the variable produced by the rules that preceded this
    rule.

2.  A wildcard UPLID that defines what range of platforms the option applies
    to. The wildcard UPLID can be as vague or precise as necessary, and may
    wildcard (`*`) any of the six UPLID elements that do not constrain it. An 
    option rule may match all UPLIDS, in which case its wildcard UPLID is just 
    `*`.

3.  A UFID flag combination that defines the build type flags that apply to it.
    An option may apply to all build types, in which case the flag combination
    is `_`.

4. The name of the variable to which the rule contributes.

5. The value contributed by the raw option. This may be empty.

For example, here is a rule that sets the variable `EXC_CXXFLAGS`:

```
!! unix-SunOS-*-*-cc  exc  EXC_CXXFLAGS = -features=except
```

The `!!` command states that the value should completely override any existing
values for the `EXC_CXXFLAGS`, but only if the OS type is `unix`, the platform
is `SunOS`, the compiler is cc, and if an exception-enabled build was requested
with the `exc` ufid.

The first three fields of an option rule are described in more detail in the
three sections below.

Each of `opts`, `defs`, and `cap` files uses a predefined set of variables,
which are are described in their respective sections below.  For example,
`opts` and `defs` uses the value of the variable `BDEBUILD_CFLAGS` as the
options to pass to the C compiler.

###Rule Commands

The first field of an option rule is an _optional_ command that describes how
to combine the value of the current rule with the value accumulated by previous
rules.  The following commands are supported:

| Command | Meaning  | Description                                          |
|---------|----------|------------------------------------------------------|
| ++      | Add      | Add to end of value, with a leading space. (default) |
| --      | Insert   | Add to start of value, with a following space.       |
| <<      | Append   | Add to end of value directly, no leading space.      |
| >>      | Prepend  | Add to start of value directly, no following space.  |
| !!      | Override | Completely replace the prior value.                  |

The default command if none is supplied is to append with a leading space (`++`).

###UPLID

The second field of an option rule is a wildcard UPLID.  UPLID stands for
Universal Platform ID.  It is used to identify the platform and tool-chain used
to build the repo. This identifier comprises the following parts (in order)
joined together with the delimiter `-`:

1. OS Type
2. OS Name
3. CPU type
4. OS Version
5. Compiler Type
6. Compiler Version

For example, `unix-linux-x86_64-2.6.18-gcc-4.3.2` is an UPLID whose OS type is
`unix`, OS Name is `linux`, CPU type is `x86_64`, OS version is `2.6.18`,
compiler type is `gcc`, and compiler version is `4.3.2`.  This UPLID identifies
a platform running Linux (kernel) version 2.6.18, with an X86_64 CPU, using gcc
version 4.3.2.

If you are unsure of the UPLID for a particular platform, a good way to determine
it is to run `waf configure` on that platform.

A wildcard UPLID allows the use of the wildcard symbol, `*`, as one or more
parts of the UPLID.  When `*` is used for a part, any value for that part will
be matched.

###UFID

The third field of an option rule is a UFID.  UFID stands for Unified Flag ID.
It is used to identify the configuration used to build the repo.  It comprises
one or more flags.  The following flags are permissible:

| Flag   | Description                                                  |
|--------|--------------------------------------------------------------|
| dbg    | Build with debugging information.                            |
| opt    | Build optimized                                              |
| exc    | Build with support for exceptions (default no support).      |
| mt     | Build with support for multi-threading (default no support). |
| ndebug | Build with NDEBUG defined.                                   |
| 64     | Build for 64-bit architecture (default is 32-bit).           |
| safe   | Build safe (paranoid) libraries                              |
| safe2  | Build safe2 (paranoid and binary-incompatible) libraries.    |
| shr    | Build dynamic libraries.                                     |
| pic    | Build static PIC libraries.                                  |
| cpp11  | Build with support for C++11 features.                       |

For example, the UFID `dbg_mt_exc_shr` represents a build configuration that
enables debugging symbols, supports multi-threading and exceptions, and builds
libraries as dynamic libraries.

The UFID specified in an option rule will be matched only if the current build
configuration contains all of the UFID of that rule.

For example, suppose that the current build configuration is `dbg_mt_exc`.  A
rule whose UFID is `dbg_mt` will be matched (assuming that the rule's UPLID
also matches), but a rule whose UFID is `opt_mt` will not be matched.

###Variable Expansion

The values of a variable can reference other variables.  After all of the
option files have been read, variables are evaluated by recursive expansion, in
a manner similar to Make variables. Thus, a variable can not refer to itself,
or it will result in an infinite recursion during expansion.

For example:
```
* _ FOO = a
* _ BAR = $(FOO) b
```
After variables are evaluated, BAR will have a value "a b".

###Processing Order

There are three levels at which build options can be defined, depending on
their intended scope of influence:

* Universally. Option rules defined in the default options file are used as the
  basis for deriving all build options for any package or package group. The
  value of variables defined here can be further augmented or overridden by
  group- or package-level rules.  The default options file, default.opts, is
  stored in the 'etc' directory of the open source repo 'bde-tools' hosted on
  github.

* At the package-group level. Option rules defined at this level apply to the
  whole package group. These rules are processed after those in the default
  options file.

* At the package level. Options defined at this level apply only to the package
  in which they reside and not to other packages in the same package
  group.  These rules are processed after those for package groups.

Each level is processed in order, thereby giving lower levels the ability to
augment or override the values established by higher ones: Groups can override
the default value of an option, and packages can override the value established
by their containing group.

##Opts and Defs Files

An `opts` file defines internal build options, while a `defs` file
defines exported (externally visible) build options.  Both of these file
types use the options file format, which allows the specification of the flags
passed to the compilers and linkers depending on the current platform and
configuration used.

The following table shows the variables that contribute to the build flags used
by the build tool:

| Variable Name     | Description                        |
|-------------------|------------------------------------|
| BDEBUILD_CFLAGS   | Options passed to the C compiler   |
| BDEBUILD_CXXFLAGS | Options passed to the C++ compiler |
| BDEBUILD_LDFLAGS  | Options passed to the linker       |

##Cap File

A `cap` file defines the combinations of platform and build configuration
supported by a package or a package group.  This file type also uses the opts
file format.  The capability of a package or package group is determined by the
value of the variable `CAPABILITY`.  If the value of `CAPABILITY` is unset or
is `ALWAYS`, then the package or package group is supported on the matched
platform and build configuration.  If the value of `CAPABILITY` is `NEVER`,
then the package or package group is not supported.
