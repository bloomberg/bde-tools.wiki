# Name
`bde_verify` - static C++-compiler-based checking tool

# Building `bde_verify`
See the README file at the top level of the `bde_verify` source tree.

# Synopsis
> `bde_verify` [options...] [additional compiler options...] _file.cpp_...

# Description
The `bde_verify` command performs a variety of checks intended to foster improved adherence to BDE design rules, coding standards, and practices and to detect potential errors. It is built within the **_clang_** C++ compiler tool system, and therefore has access to proper syntax and type information about the program it is examining, unlike text-based scanning tools. The tool was originally developed (as _coolyser_) by Dietmar Kuhl (dkuhl@bloomberg.net) and is now being maintained and enhanced by Hyman Rosen (hrosen4@bloomberg.net). The original project can be found here [https://github.com/dietmarkuehl/coolyser](https://github.com/dietmarkuehl/coolyser) and the original list of implemented checks here [https://github.com/dietmarkuehl/coolyser/wiki/Overview](https://github.com/dietmarkuehl/coolyser/wiki/Overview). (You may need to request permission from Dietmar to visit those pages.)

If the `–rewrite=_dir_` option is specified, `bde_verify` will make some suggested changes by itself and place the modified files in the specified directory with _`--rewritten`_ appended to the file names. (Not much rewriting is being done yet; we plan to increase this over time.)

`Bde_verify` is supported on SunOS and Linux. Running `/home/bdebuild/bde-tools/bin/bde_verify` will launch the appropriate version.

# Options
>        --config=config_file     configuration file
>        --cl=config_line         additional configuration lines
>        --bb=dir                 base directory for BDE header includes
>        --exe=bde_verify         bde_verify executable file
>        --cc=/path/to/g++        compiler used to find system include directories
>        --llvm=dir               clang installation directory
>        --[no]definc             [do not] set up default include paths
>        --[no]defdef             [do not] set up default macro definitions
>        --[no]ovr                [do not] define BSL_OVERRIDES_STD
>        --rewrite=dir            place rewritten files (as name-rewritten) in dir
>        --std=type               specify C++ version
>        --tag=string             make first line of each warning contain [string]
>        --toplevel               display warnings for specified file only
>        --debug                  display internal information as checks are performed
>        --verbose                display command line passed to clang
>        --help                   display this help message
>
>        -I{directory}            add directory to header search path
>        -D{macro}                define macro
>        -W{warning}              enable warning
>        -f{flag}                 specify compiler flag
>        -w                       disable normal compiler warnings

# Configuration
The configuration file allows individual or groups of checks to enabled or disabled, and specifies the enterprise namespace in which components live. By default, that namespace is `BloombergLP`, and almost all checks are enabled. The configuration file consists of a set of options, one per line, processed in order.  Additional configuration lines may be supplied on the command line as described above. In particular, specifying `-cl='load _file_'` will augment the default configuration with the contents of _`file`_.

|Config Entry                 |Description|
|-----------------------------|-----------|
|`#` _text_                   |Comment text.|
|`namespace` _name_           |Enterprise namespace.|
|`all on`                     |Turn all checks on.|
|`all off`                    |Turn all checks off.|
|`group` _groupname_ _name_...|Make _groupname_ a synonym for the list of _name_s (which may themselves be group names).|
|`check` _name_ `on`          |Turn specific check or group on.|
|`check` _name_ `off`         |Turn specific check or group off.|
|`load` _file_                |Read and process configuration lines from the _file_.|
|`set` _parameter_ _value_<br>`append` _parameter_ _value_<br>`prepend` _parameter_ _value_|Set or modify a parameter used by a check.|
|`suppress` _tag_ _files_...  |Messages with the specified _tag_ are suppressed for the specified _files_.<br>Either _tag_ or _files_ (but not both) may be `*`.<br>The _tag_ may be a group _name_, suppressing all members (including subgroups).|

If the configuration file attempts to name a non-existent check, the tool will report a list of all known checks and then exit. Do this deliberately to obtain an accurate list of checks if you suspect this documentation is out of date.

# Local Suppressions
The `bde_verify` command can locally suppress or enable individual message tags within a source file region, using `#pragma bdeverify` constructs or `// BDE_VERIFY pragma:` structured comments.

Note that programs are often compiled with options that generate warnings for unknown pragmas; `bde_verify` defines the macro `BDE_VERIFY` to enable enclosing these pragmas within `#ifdef BDE_VERIFY` blocks.

Local suppressions operate within a single file, and will not have any effect on warnings in files that this file includes or in files that include this one.

Note that this cannot enable a check which was disabled by `check` _name_ `off` in the configuration.

|Pragma|Effect|
|------|------|
|`#pragma bde_verify -`_TAG_<br>`// BDE_VERIFY pragma: -`_TAG_|From this point forward in the file, do not report _TAG_ messages. _TAG_ may be a group _name_.|
|`#pragma bde_verify +`_TAG_<br>`// BDE_VERIFY pragma: +`_TAG_|From this point forward in the file, report _TAG_ messages. _TAG_ may be a group _name_.|
|`#pragma bde_verify push`<br>`// BDE_VERIFY pragma: push`|Save the current suppressions state of the file.|
|`#pragma bde_verify pop`<br>`// BDE_VERIFY pragma: pop`|Restore the current suppressions state of the file as of the most recent un-`pop`ped `push`.|
|`#pragma bde_verify set` _parameter_ _value_<br>`// BDE_VERIFY pragma: set` _parameter_ _value_|Set the configuration _parameter_ to _value_.|

# Checks
These are the checks supported by the tool. A few are of dubious value and may be removed in the future. The tag prefixes (especially the `TR`_nn_ ones) are subject to change as tests are refined or updated. We welcome suggestions for additional checks.

### `allocator-forward`
Checks dealing with allocator forwarding and traits.

* `AT01` Class does not use allocators but has an affirmative allocator trait.
* `AT02` Class uses allocators but has no affirmative or negative allocator trait.
* `AC01` A class which uses allocators has a constructor with no variant that can be called with an allocator.
* `AC02` A class which uses allocators has an implicit copy constructor that cannot be called with an allocator.
* `MA01` A constructor of a class that uses allocators and takes an allocator does not pass the allocator to constructors of base classes that take allocators.
* `MA02` A constructor of a class that uses allocators and takes an allocator does not pass the allocator to constructors of class members that take allocators.
* `AM01` An explicit allocator argument to a constructor expression initializes a non-allocator parameter of that constructor.
* `AR01` An object of a type with an affirmative allocator trait is returned by value.
* `GA01` A variable with global storage must be initialized with a non-default allocator.
* `BT01` A class trait declaration does not mention its class name.
* `RV01` Function should return by value rather than through pointer parameter.

### `allocator-new`
* `ANP01` Calls to placement new with an argument that is a pointer to an allocator.

### `alphabetical-functions`
* `FABC01` Functions in a component section that are not in alphanumeric order.

Note that the ordering resets in certain cases, such as when a pair of functions are not from the same context.

Ordering also resets across single-line comments such as `// CLASS METHODS` and line banners.

### `anon-namespace`
* `ANS01` Anonymous namespace in header.

### `array-initialization`
* `II01` Incomplete array initialization in which the last value is not the default member value.

### `banner`
Malformed banners.

* `BAN02` Banner rule lines do not extend to column 79.
* `BAN03` Banner text is not centered properly within configuration file parameter `banner_slack` spaces left or right (default 5).
* `BAN04` Banner text underlining is not centered properly.
* `FB01` Inline functions in header require `// INLINE DEFINITIONS` banner.

### `base`
* `PR01` `#pragma bde_verify pop` when stack is empty.
* `PR02` `#pragma bde_verify push` is never popped.

### `boolcomparison`
 * `BC01` Comparison of a Boolean expression with literal `true` or `false`.

### `bsl-overrides-std`
Rewrite code which compiles with `BSL_OVERRIDES_STD` defined to not require that.<br>
This is in an early stage. It is known to convert some components successfully.<br>
Use the `-rewrite` option to generate the rewritten file.

* `IS01` Include of header is needed to declare a symbol.
* `IS02` Inserting include of header.
* `SB01` Replacing one header with another.
* `SB02` Replacing one include guard with another.
* `SB03` Removing include guard definition.
* `SB04` Replacing use of macro `std` with `bsl`.
* `SB05` Removing namespace qualification.
* `SB07` Replacing `std` with `bsl` in macro definition.

### `c-cast`
* `CC01` C-style cast expression. (Dispensation is granted to `(void)expr`.)

### `char-vs-string`
* `ADC01` Passing the address of a single character as an argument to a `const char *` parameter.

### `comments`
Comments containing erroneous or deprecated text.

* `FVS01` Deprecate the phrase _fully value semantic_.
* `BADB01` Single-line inheritance bubbles in comments.
* `AD01` Bubble display picture should begin in column 5.
* `BW01` Comment text could fit at end of previous comment line, leaving it less than 80 - parameter `wrap_slack` (default 1) characters long.
* `PRP01` `//@PURPOSE:` line is recognizable but malformed.
* `PP01` Deprecate the phrase _pure procedure_.
* `DC01` `//@DESCRIPTION:` should contain single-quoted class name.
* `CLS01` `//@CLASSES:` should not contain class names on that line.
* `CLS02` `//@CLASSES:` classes should be followed by colon and description.
* `MOR01` Deprecate the phrase _(non-)modifiable reference_.

### `component-header`
* `TR09` Component implementation file does not include its header file ahead of other includes or declarations.

### `component-prefix`
* `CP01` Globally visible name is not prefixed by component name.

Will not warn about packages included in parameter `global_packages` (default `bslmf bslstl`).

### `constant-return`
* `CR01` Single statement function returns a constant value.

### `contiguous-switch`
Switch statements in `main` with case labels that do not match BDE-standard test-driver order
 (0 with no `break;` then contiguous values in descending order each with a `break;`, then `default`).

* `ES01` Empty `switch` statement.
* `SD01` The first case is `default`.
* `SZ01` The first case is not `0`.
* `MD01` The `default` case is not last.
* `LO01` Case labels are out of order.
* `ED01` No `default` case at end of `switch`.
* `CS01` Test case code is not inside braces.
* `CS02` Test case code is not inside single set of braces.
* `MB01` Missing `break` before `case`.
* `ZF02` `case 0` does not just fall through to next case.

### `diagnostic-filter`
Not a check.

### entity-restrictions
* `TR17` Items declared in global scope.

### `enum-value`
* `EV01` Component enumeration tag is `Value`.

### `external-guards`
Incorrect or missing use of external header guards.

* `SEG01` Include guard without include file.
* `SEG02` Include guard does not match include file.
* `SEG03` File included in header without include guard test.

### `files`
Missing or inaccessible component header file or test driver.

* `FI01` Component header file is missing.
* `FI02` Component test driver file is missing.

### `function-contract`
Incorrect or missing function contracts.

* `FD01` Missing contract.
* `FD02` Contract indented incorrectly.
* `FD03` Parameter is not documented.
* `FD04` Parameter name is not single-quoted.
* `FD05` Parameters with default values are not called out with _optionally specify_.
* `FD06` Parameters are not called out with _specified_.
* `FD07` Parameter called out with _specified_ more than once.

### `global-function-only-in-source`
* `TR10` Globally visible function not declared in header.

### `global-type-only-in-source`
* `TR10` Globally visible type not declared in header.

### `groupname`
Component is not properly named or located.

* `GN01` Component does not have a distinguishable correctly formed package group name.
* `GN02` Component is not located within its correct package group directory.

### `hash-pointer`
* `HC01` Warn that use of `std::hash<TYPE*>()(`_ptr_`)` uses only the value and not the contents of _ptr_.

### `headline`
* `HL01` The headline of the file is incorrect.

### `implicit-ctor`
* `IC01` Non-`explicit` constructor which may be invoked implicitly and not marked with `// IMPLICIT`

### `include-guard`
* `TR14` Header file does not set up or use its include guard macro properly.

### `include-order`
Header files are not included in BDE-standard order.

* `SHO01` Headers out of order.
* `SHO02` Header comes too late in order.
* `SHO03` Component does not include its header.
* `SHO04` Component does not include its header first.
* `SHO06` `_...__ident.h` file not included.
* `SHO07` `_..._scm_version.h` file not included.
* `SHO08` Header and source use `bdes_ident.h` inconsistently.
* `SHO09` `bsls` components should not include `_...__ident.h`.

### `indentation`
* `IND01` Line is (possibly) mis-indented.
* `IND02` Function parameters should be all or each on one line.
* `IND03` Function parameters on multiple lines should align vertically.
* `IND04` Declarators on multiple lines should align vertically.

Indentation checking is currently disabled in the default configuration file until more experience is gained, to avoid cascades of warnings.

Code between `//..` display elements is not checked.

### `leaking-macro`
* `SLM01` Component header file macro neither an include guard nor prefixed by component name.

### `local-friendship-only`
Long-distance friendship.

* `TR19` Friendship granted outside of component.

### `long-inline`
* `LI01` Inline function is longer than configuration file parameter `max_inline_lines` (default 10).

### `longlines`
* `LL01` Line exceeds 79 characters.

### `member-definition-in-class-definition`
* `CD01` Method defined directly in class definition.

### `mid-return`
* `MR01` Non-final `return` statement not tagged with `// RETURN`.
* `MR02` `// RETURN` tag does not end in column 79.

### `namespace-tags`
* `NT01` Multi-line namespace blocks must end with `// close `[` enterprise `|` package `|` unnamed `|` description `]` namespace`.

### `nested-declarations`
* `TR04` Declarations not properly nested in package namespace.

Will not warn about main files unless parameter `main_namespace_check` is `on` (default `off`).

Will not warn about packages included in parameter `global_packages` (default `bslmf bslstl`).

### `nonascii`
* `NA01` Source code contains bytes with value greater than 127.

### `operator-void-star`
* `CB01` Class contains conversion operator to `void *` or `bool`.

### `packagename`
Component package name or location does not follow BDE convention.

* `PN01` Only one underscore in standalone component file name.
* `PN02` Component part of filename should be prefixed by package name.
* `PN03` Package part of name should be group name followed by 1-4 characters.
* `PN04` Package and group names must be lower-case and not start with a digit.
* `PN05` Component is not located within its correct package directory.

### `spell-check`
* `SP01` Misspelled word in comment.
* `SP03` Misspelled word in parameter name.

Spell-checking is disabled by default in the config file (`check spell-check off`) to avoid noise.

Words in configuration parameter `dictionary` (default too numerous to mention - see config file) are assumed correct.

Words that appear at least as many times as non-zero configuration parameter `spelled_ok_count` (default 3) are assumed correct.

The spell checker is the library version of [GNU Aspell](http://aspell.net/).

### `string-add`
* `SA01` Addition of integer and string literal.

### `swap-a-b`
* `SWAB01` Parameters of free _swap_ function are not named _a_ and _b_.

### `template-typename`
* `TY01` Use of `typename` instead of `class` in `template` header.
* `TY02` Use of single-letter template parameter names.
* `TY03` Use of non `ALL_CAPS` template parameter names.

### `test-driver`
Checks for test drivers.

* `TP02` TEST PLAN section is missing `//---...—` separator line.
* `TP03` TEST PLAN item is missing a test number.
* `TP04` TEST PLAN item test number is zero.
* `TP05` Test case without comment.
* `TP06` Test case does not list item from TEST PLAN.
* `TP07` TEST PLAN item is empty.
* `TP08` Item is mentioned in test case comment but that number is not in TEST PLAN item.
* `TP09` Item is mentioned in test case comment but not in TEST PLAN.
* `TP10` Test driver `case 0:` has a test comment.
* `TP11` Test driver has no `switch` statement in `main()`.
* `TP12` Test case comment has no `// Testing:` line.
* `TP13` TEST PLAN has no items.
* `TP14` Test driver has no TEST PLAN.
* `TP15` `// Testing:` line in test comment is recognizable but not exactly correct.
* `TP16` Extra characters in TEST PLAN items before `[ ]`.
* `TP17` Test case does not start with `if (verbose) `_print banner...
* `TP18` Test case printed banner is formatted incorrectly.
* `TP19` Test driver has various missing or malformed boilerplate sections.
* `TP20` Within loop in test case, action under `if (verbose)` rather than a very verbose flag.
* `TP21` Within loop in test case, no action under a (very) verbose flag.
* `TP22` Test case title does not match printed banner.
* `TP23` `main()` should end with `return testStatus;`.
* `TP24` `default` case should set `testStatus = -1;`.
* `TP25` Cannot find definition of class mentioned in `//@CLASSES:`.
* `TP26` Test plan does not cover all public functions of a class mentioned in `//@CLASSES:`.
* `TP27` Public function of a class in `//@CLASSES:` is not called from the test driver.

### `throw-non-std-exception`
* `FE01` Throwing exception not derived from `std::exception`.

### `unnamed-temporary`
* `UT01` Unnamed object will be immediately destroyed.

The canonical example of this error is `mutex m; mutex_guard(&m);`.

### `upper-case-names`
* `UC01` Names of variables and types should not be all upper-case.

### `using-declaration-in-header`
* `TR16` Header file contains `using` declaration.

Will not warn about packages included in parameter `global_packages` (default `bslmf bslstl`).

### `using-directive-in-header`
* `TR16` Header file contains `using` directive.

Will not warn about packages included in parameter `global_packages` (default `bslmf bslstl`).

### `verify-same-argument-names`
* `AN01` Function declaration and definition use different parameter names.

### `whitespace`
Whitespace problems.

* `TAB01` File contains tab characters.
* `ESP01` File contains spaces at end of lines.
