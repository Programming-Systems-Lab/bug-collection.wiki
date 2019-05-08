## Curl: https://github.com/curl/curl.git
1. (curl-buggy-1)
* Link: https://github.com/curl/curl/pull/3365
* General Description: The patch deals with fixing parsing of url and semicolons, and adds a test case
* Buggy version: 4258dc02d86e7e4de9f795a1af3a0bc6732d4ab5
* Patch version: d8607da1a68f2482302ccdbb7cf457210b9ccfc9
* CVE: No
* Input: [0:0:0:0:0:0:0:1]: (simply pings local host)

2. (curl-buggy-2)
* Link: https://github.com/curl/curl/pull/3381
* General Description: This bug corrects behavior where curl -J will append to the output file instead of creating a new file -- Weak example of type 5 in the design section
* Buggy version: f097669248a877dece74fdb525e82bfe1b69df90
* Patch version: 4849267197682e69cfa056c2bd7a44acd123a917
* CVE: No
* Input: -JO --location https://github.com/curl/curl/releases/download/curl-7_63_0/curl-7.63.0.tar.xz.asc SIZE = curl-7.63.0.tar.xz.asc
3. (curl-buggy-6)
* Link: https://github.com/curl/curl/pull/3433
* General Description: Related to CVE-2018-20483, when using --xattr flag, the file system could save the information about user name and password
* Buggy version: afeb8d99022255279ee63125f2fa0f69810ce9c3 
* Patch version: 98e6629154044e4ab1ee7cff8351c7ebcb131e88
* CVE: CVE-2018-20483 
* Input: http://testcurlbug:testcurl123@github.com -o file --xattr; \getfattr file;\getfattr -n user.xdg.origin.url file
4. (curl-buggy-7)
* Link: https://github.com/curl/curl/commit/d353af001420574210605ba132dfd31a0e3876a5
* General Description: configure: add basic test of --with-ssl prefix
* Buggy version: 09d16af
* Patch version: d353af0
* CVE: No
* Input: ./configure --with-ssl=/path/to/libressl
5. (curl-buggy-8)
* Link: https://github.com/curl/curl/commit/e50a2002bd450a4800a165d2874ed79c95b33a07
* General Description: FILE: fix CURLOPT_NOBODY and CURLOPT_HEADER output
* Buggy version: b55e85d
* Patch version: e50a200
* CVE: No
* Input: ./src/curl --head file:///usr/share/dict/words
6. (curl-buggy-9)
* Link: https://github.com/curl/curl/commit/2c5ec339ea67f43ac370ae77636a0f915cc5fbeb
* General Description: Curl_follow: accept non-supported schemes for "fake" redirects
* Buggy version: a4653a7
* Patch version: 2c5ec33
* CVE: No
* Input: ./src/curl -v http://cmake.org
7. (curl-buggy-10)
* Link: https://github.com/curl/curl/pull/3219
* General Description: URL: fix IPv6 numeral address parser
* Buggy version: 6987e37
* Patch version: b280948
* CVE: No
* Input: ./src/curl http://[2600::]
8. (curl-buggy-11)
* Link: https://github.com/curl/curl/issues/3251
* General Description: curl --local-port does not try last port in range
* Buggy version: 27cb384
* Patch version: fcf3f13
* CVE: No
* Input: 
9. (curl-buggy-12)
* Link: https://curl.haxx.se/docs/CVE-2016-8624.html
* General Description: curl doesn't parse the authority component of the URL correctly when the host name part ends with a '#' character, and could instead be tricked into connecting to a different host. This may have security implications if you for example use a URL parser that follows the RFC to check for allowed domains before using curl to request them.
* Buggy version: 164ee10b0
* Patch version: 3bb273db7
* CVE: CVE-2016-8624
* Input: ./src/curl -v http://example.com#@127.0.0.1/x.txt
## libpng: https://github.com/glennrp/libpng.git
10. (libpng-buggy-1)
* Link: https://bugzilla.redhat.com/show_bug.cgi?id=1599943
* General Description: Integer overflow and resultant divide-by-zero in pngrutil.c:png_check_chunk_length() allows for denial of service
* Buggy version: cde1e1fe79974a37d7ef255a44dae3bfd1b34a0f
* Patch version: 8a05766cb74af05c04c53e6c9d60c13fc4d59bf2
* CVE: CVE-2018-13785
* Input: ./libpng-fixed/pngimage crash1.png
11. (libpng-buggy-2)
* Link: https://sourceforge.net/p/libpng/bugs/270/
* General Description: libpng-1.6.32 rejects valid PNG images with "IDAT: chunk data is too large"
* Buggy version: 47aa798
* Patch version: eb2f42a
* CVE: No
* Input: ./libpng-buggy/pngimage idat_too_large.png
## OpenSSL: https://github.com/openssl/openssl.git
12. 
* Link: https://github.com/openssl/openssl/pull/7359
* General Description: Potential Use after free vulnerability
* Buggy version: 23d221b771348e3e3ee316cd1190a4a344d145fc
* Patch version: da84249be6492ccfc5ecad32ac367fd06e9bdbef
* CVE: No?
* Input: 
## Coreutils: git://git.sv.gnu.org/coreutils
13.
* Link: 
* General Description: the visible output of this printf is "how are you".  In either case, wc does not recognize the second space as white space, resulting in an incorrect word count
* Buggy version: 2ab2f7a422652a9ec887e08ca8935b44e9629505
* Patch version: a5202bd58531923ea9f93cc35ddeec5e3a8e0189
* CVE: No
* Input: printf 'how are\xC2\xA0you\n' | LC_ALL=en_US.utf8 coreutils-wc-bug1/src/wc -w
14.
* Link: 
* General Description: wc reports wrong byte counts when using '--from-files0=-'
* Buggy version: f071b04afaeefbf6c37a00986fec02b8df5e9560 
* Patch version: 9944e4763bb178852727812e8b188540772384e2
* CVE: No
* Input: touch wc.small; \seq 10000 > wc.big; \printf '%s\0' wc.big wc.small | src/wc -c --files0-from=-
15.
* Link: 
* General Description: For select programs which accept only --help and --version options (in addition to non-option arguments), process these options before any other options.
* Buggy version: 36b99b611309d8ef9634376d87149724850074a8
* Patch version: 44af84263ed9398418f8366d08a1c20f3aed367e
* CVE: No
* Input: ./src/yes me --help
16.
* Link: 
* General Description: 
* Buggy version: 
* Patch version: 
* CVE: 
* Input: 
17. 
* Link: 
* General Description: 
* Buggy version: 
* Patch version: 
* CVE: 
* Input: 