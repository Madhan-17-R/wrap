# Security Specification — Wrap Up of 2026

## 1. Data Invariants
1. **Single Submission per Google Account**: Each submission lives at `/submissions/{uid}` where `{uid}` must equal `request.auth.uid`, and `allow update` is always `false`.
2. **Atomic Receipt Pairing**: Every `/submissions/{uid}` create must be paired in the same atomic batch with `/receipts/{uid}` (enforced via `existsAfter`), preventing orphaned receipts or unchecked duplicates.
3. **Strict PII & Response Isolation**: `/submissions/{uid}` contains verified emails and private responses. Neither anonymous visitors nor signed-in friends (not even the author) can `get`, `list`, or `update` documents in `/submissions`. Only the verified administrator (`request.auth.token.email_verified == true` and email matching the configured owner email or membership in `/admins/{uid}`) may `get`, `list`, or `delete` submissions.
4. **Verified Identity Binding**: `data.uid` must equal `request.auth.uid` and `data.email` must equal `request.auth.token.email`. Browser-supplied identity values are never trusted.
5. **Immutable Server Timestamps**: `createdAt` and `submittedAt` must equal `request.time`.
6. **Strict Schema & Bounds**: Exact key allowlists (`hasAll` + `hasOnly`) and length bounds on every string field prevent shadow fields and oversized payloads.
7. **Locked Admin Table**: `/admins/{adminUid}` denies all client reads and writes so users cannot self-promote.

## 2. The "Dirty Dozen" Attack Payloads (All Must Return `PERMISSION_DENIED`)
1. **Unauthenticated Create**: Create `/submissions/userA` with `request.auth == null`.
2. **Unverified Email Create**: Create `/submissions/userA` with `email_verified: false`.
3. **UID Spoofing**: User A writes to `/submissions/userB` or sets `data.uid = "userB"`.
4. **Email Spoofing**: User A submits `data.email = "victim@example.com"` when token email is `"usera@example.com"`.
5. **Shadow Field Injection**: Submit all required fields plus `isAdmin: true`.
6. **Oversized Payload / DoW**: Submit `goodThings` with 3,001 characters or `name` with 81 characters.
7. **Invalid Path ID**: Attempt to write `/submissions/bad$id` containing disallowed characters.
8. **Fake Timestamp**: Submit `createdAt` set to a past or future client timestamp instead of `request.time`.
9. **Missing Atomic Receipt**: Create `/submissions/userA` alone without creating `/receipts/userA` in the same batch.
10. **Duplicate / Overwrite Attack**: User A attempts `update` or second `create` on `/submissions/userA`.
11. **Friend Read / Scrape Attack**: User A attempts `getDoc('/submissions/userB')`, `getDoc('/submissions/userA')`, or `getDocs(collection('submissions'))`.
12. **Admin Email Spoof**: User sends `email: "madhankumaran1710@gmail.com"` with `email_verified: false` to list `/submissions` — rejected by `email_verified == true`.
