# Status

| Patch | State | Waiting on |
|---|---|---|
| 0001 QR handshake | written, reviewed (NOT READY: C-0 compile error) | superseded by 0002 on top |
| 0002 security fixes | written, not compiled | cl-1.ios.sgit to push work/crm.cl2 so CI compiles; cl-2.crm.security gen 3 to re-check |

Still open after 0002: Face ID on the identity and vault key (S-2); changing trusted CRM agent keys without an app build (S-1, a question for the CRM's keeper); the interop test with a code made by Site__Tool__CRM's own seal-for.mjs.
