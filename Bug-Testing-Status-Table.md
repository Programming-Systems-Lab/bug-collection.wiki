# | Program | is CVE | Pass | Fail | Notes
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
10 | curl-bug1 |  | * | Patch produce same result as buggy version
11 | curl-bug2 |  | * | Patched test failed
12 | curl-bug3 |  | * | curl: (7) Couldn't connect to server (latest curl also fails)
13 | curl-bug4 | Yes |  | * | both gives: could not resolve host
14 | curl-bug5 | Yes | * |  |
15 | curl-bug6 | Yes |  | * | Same error message from both versions
16 | openssl-bug1 |  | * | Lack buggy input
17 | wget-bug1 |  | * | No clone-wget
18 | wget-bug2 | Yes | * |  | need to merge to master makefile
19 | nginx-bug1 | * |  | Different error messages, buggy one complains parameter being too long. Seems right.
20 | nginx-bug3 |  | * | Building buggy version fails
21 | sqlite-bug1 |  | * | Typo in makefile/ same error message in both versions
22 | redis-bug1 | * |  | need to put into makefile

