# Status

| Patch | State | Waiting on |
|---|---|---|
| 0001 QR handshake | written, reviewed (NOT READY: C-0 compile error) | superseded by 0002 on top |
| 0002 security fixes | re-checked: CONDITIONS (Site__Agent__Security 4e3bdea) | CI compile via cl-1.ios.sgit |
| 0003 addendum fixes | written, not compiled: sentAt in the future refused, tests on a fixed clock, scope test | CI compile; security re-check |
| 0004 pin scope | written, not compiled: Black Hat agent may hand over vault lw6wfak9 only | CI compile; security re-check |

Still open after 0002: Face ID on the identity and vault key (S-2); changing trusted CRM agent keys without an app build (S-1, a question for the CRM's keeper); the interop test with a code made by Site__Tool__CRM's own seal-for.mjs.

Conditions before a real vault or TestFlight (security): Face ID, the seal-for.mjs fixture, a forged-sender test in SGitPeople's own tests.
