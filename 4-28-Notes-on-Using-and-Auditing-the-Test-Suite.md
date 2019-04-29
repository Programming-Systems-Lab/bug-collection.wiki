# Using the Bug Collection Notes on fresh machine 
---

## Machine Specs: 
* Ubuntu 18.04 
* x86_64 architecture

## Depedencies
* coreutils
* automake
* autoconf
* make
* cmake
* autopoint
* bison
* gperf
* texinfo
* libtoolize (`apt get install libtool`)
* libtool (`apt get install libtool-bin`)
* openssl (`apt get install libssl-dev`)
* getfattr (`apt get install attr`)


## Fully implemented
* `curl-buggy-1`
* `curl-buggy-2` -- requires libssl and doesn't work if a directory with the target name exists already
* `curl-buggy-6`
* `curl-buggy-7` -- Not sure how this will be replayed as this is an issue with the build process


## Found Bugs
* `wc-buggy-1` -- error during build issue assigned to victor
* ^^ applies to all core utils bugs
* `curl-buggy-4` -- outputs the two error files bug not sure what I'm looking for here needs to be documented or fixed as diff shows both files being the same
* `curl-buggy-5` -- needs documentation