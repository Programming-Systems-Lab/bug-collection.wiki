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
* libtoolize (`apt install libtool`)
* libtool (`apt install libtool-bin`)
* openssl (`apt install libssl-dev`)
* getfattr (`apt install attr`)
* flex
* pcre (`apt install libpcre3 libpcre3-dev`)
* zlib (`apt install zlib1g zlib1g-dev`)


## Fully implemented
* `curl-buggy-1`
* `curl-buggy-2` -- requires libssl and doesn't work if a directory with the target name exists already
* `curl-buggy-5` -- needs documentation
* `curl-buggy-6`
* `curl-buggy-7` -- Not sure how this will be replayed as this is an issue with the build process
* `curl-buggy-8` -- looks good needs documentation
* `curl-buggy-9` -- looks good needs documentation
* `curl-buggy-10` -- looks good needs documentation
* `curl-buggy-11` -- looks good needs documentation
* `wget-buggy-1` -- Not reproducible bug
* `libpng-buggy-1` -- looks good needs documentation
* `libpng-buggy-2` -- looks good needs documentation

## Found Bugs
* `wc-buggy-1` -- error during build issue assigned to victor
* ^^ applies to all core utils bugs
* `curl-buggy-4` -- outputs the two error files bug not sure what I'm looking for here needs to be documented or fixed as diff shows both files being the same
* `openssl-buggy-1` -- missing clone openssl target and needs buggy input
* `wget-buggy-2` -- fails on bootstrap can't run autoreconf for some reason
* `nginx-buggy-1` -- doesn't seem to work quite right
* `sqlite-buggy-1` -- not sure why this build fails
* `redis-buggy-1` -- not in the make file
* `firefox-buggy-1` -- not in the make file


