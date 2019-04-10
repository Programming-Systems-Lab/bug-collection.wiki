Number | Program | is CVE | Pass | Fail | Notes
---| --- | --- | --- | --- | ---
1 | wc-bug1 | No |  | * | Successful on command line, fails in Makefile mysteriously
2 | wc-bug2 | No | * |  | Need to merge to master Makefile
3 | yes-bug1 | No | * |  |
4 | shred-bug1 | No | * |  |
5 | ls-bug1 | No | * |  |
6 | cp-bug1 | No | * |  |
7 | mv-bug1 | No | * |  | Race condition so have to run the buggy test multiple times
8 | bf-bug1 | No | * |  |
9 | b2sum-bug1 | No | * |  | Need to merge to master Makefile
10 | curl-bug1 | No |  | * | works on Anthony's machine
11 | curl-bug2 | No |  | * | Patched test works but exits with error
12 | curl-bug3 | No | * |  | curl: (7) Couldn't connect to server (latest curl also fails)
13 | curl-bug4 | Yes |  | * | Not reproducible
14 | curl-bug5 | Yes | * |  |
15 | curl-bug6 | Yes | * |  |
16 | curl-bug7 |  |  |  |
17 | curl-bug8 |  | * |  |
18 | curl-bug9 |  | * |  |
19 | curl-bug10 |  | * |  |
20 | curl-bug11 |  | * |  | nginx has to be up
21 | openssl-bug1 | No |  | * | Lack buggy input
22 | wget-bug1 | No |  | * | Not reproducible bug (condition is never true)
23 | wget-bug2 | Yes | * |  | need to merge to master makefile
24 | nginx-bug1 | No | * |  | Not from repo and does not run nginx
25 | nginx-bug3 | No |  | * | ssl-client certificate
26 | sqlite-bug1 | No |  | * | Not reproducible
27 | redis-bug1 | No | * |  | need to put into makefile
28 | libpng-bug1 |  |  |  |
29 | libpng-bug2 |  |  |  |
30 | firefox-bug1 |  |  |  |
Total |  | 4 | 19 |  | 
