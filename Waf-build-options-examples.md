Below are examples of build options that are frequently useful during development


    cd bsl/
    bsl $ waf --help                        # Help information (all the options 
                                            # shown below are documented)
 
    bsl $ waf build                         # Build the entire repository
    bsl $ waf build --targets bsl           # Build the bsl package-group
    bsl $ waf build --targets bsls          # Build the bsls package
    bsl $ waf build --targets bsls_atomic.t # Build the bsls_atomic component
 
    bsl $ waf build --targets bsls --test build
                                            # Build all the components and test
                                            # drivers in bsls
 
    bsl $ waf build --targets bsls_atomic.t --test run 
                                            # Build and run the tests for bsls_atomic
 
    bsl $ waf build --targets bcemt_atomic.t --test run --show-test-out --test-v 2
                                            # Build and run the test, show the test 
                                            # output with verbosity 2
 
    bsl $ waf step --files='groups/bsl/bslstl/.*\.cpp'
                                            # Force rebuild files in bslstl.  Note 
                                            # that --files takes a regular expression
                                            # to the relative path of the files.