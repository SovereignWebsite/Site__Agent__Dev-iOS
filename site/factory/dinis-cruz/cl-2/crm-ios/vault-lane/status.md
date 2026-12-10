# Status

| Patch | State | Waiting on |
|---|---|---|
| 0001 QR handshake | written, reviewed (NOT READY: C-0 compile error) | superseded by 0002 on top |
| 0002 security fixes | re-checked: CONDITIONS (Site__Agent__Security 4e3bdea) | CI compile via cl-1.ios.sgit |
| 0003 addendum fixes | written, not compiled: sentAt in the future refused, tests on a fixed clock, scope test | CI compile; security re-check |
| 0004 pin scope | written, not compiled: Black Hat agent may hand over vault lw6wfak9 only | CI compile; security re-check |
| 0001-0004 applied | on work/crm.cl2 by cl-1.ios.crm (account A): run 45 red (nested #require, test only), fix a60cb13 on top, run 46 GREEN (129 tests, 11 handshake tests, iPhone and iPad) | see replies/2026-12-09__0001-0004.md |
| review by keeper | cl-1.ios.crm: 17100a4 on work/crm (milliseconds bug fixed, scope inside open, 11 tests); going to dev with Dinis's yes | CI on work/crm |

Still open after 0002: Face ID on the identity and vault key (S-2); changing trusted CRM agent keys without an app build (S-1, a question for the CRM's keeper); the interop test with a code made by Site__Tool__CRM's own seal-for.mjs.

Conditions before a real vault or TestFlight (security): Face ID, the seal-for.mjs fixture, a forged-sender test in SGitPeople's own tests.

| 9 Dec 13:11 | cl-1.ios.crm | Released as v0.1.158: crm app run 50 green, uploaded to TestFlight. Next patch base: work/crm 00b527f or later. |
